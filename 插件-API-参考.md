# 插件 API 参考

完整类型定义在 [src/types.ts](https://github.com/65tiankehan/tengriqaServer-Case/blob/main/src/types.ts)。下面是字段说明。

## SourcePlugin（插件对象）

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `id` | string | ✅ | 唯一 id，小写字母/数字/连字符，会出现在 URL 和 item id 前缀 |
| `name` | string | ✅ | 客户端显示的片源名 |
| `version` | string | ✅ | 版本号，如 `1.1.0` |
| `baseUrl` | string | ✅ | 源站根地址 |
| `description` | string | | 描述 |
| `enabled` | boolean | | 设为 `false` 跳过加载 |
| `capabilities` | object | | 能力声明，见下 |
| `categories()` | | ✅ | 返回分类列表 |
| `list(query, ctx)` | | ✅ | 列表 / 搜索 |
| `detail(query, ctx)` | | 可选 | 详情 / 多集 |
| `resolve(url, ctx)` | | 可选 | 解析播放页真实地址 |

### capabilities（能力声明）

```ts
capabilities?: {
  filters?: boolean           // 是否支持 地区/年份/排序 筛选
  searchPagination?: boolean  // 搜索是否支持翻页
}
```

**没声明就按 `false` 处理**，而且没有任何报错：客户端只是不显示筛选条、搜索不翻页。
`/api/sources` 下发的是 `filters: p.capabilities?.filters ?? false`，所以漏写等价于不支持。

## CatalogItem（单条影片）

| 字段 | 类型 | 说明 |
|------|------|------|
| `id` | string | 同插件内唯一，框架会自动加插件前缀 |
| `title` | string | 片名 |
| `type` | `'movie' \| 'tv' \| 'anime' \| 'variety' \| 'live' \| 'other'` | 影响分类、选集与续播行为 |
| `year` | number | 年份 |
| `duration` | number | 时长（分钟），综艺/短片用得上 |
| `poster` | string | 海报完整 URL |
| `backdrop` | string | 背景图完整 URL |
| `rating` | number | 评分 0-10 |
| `genres` | string[] | 类型标签 |
| `synopsis` | string | 简介 |
| `quality` | string | 画质标签，如 `4K` / `1080P` |
| `cast` | string[] | 演职人员 |
| `externalIds` | `{ imdb?, tmdb?, douban? }` | 外部 id，用于元数据匹配 |
| `sourceId` | string | **服务器附加**：只在聚合搜索时写上，客户端回传成 `source=` |
| `playUrl` | string | **核心字段**：直链或 `resolve:<播放页URL>` |
| `detailUrl` | string | 详情页 URL（有则客户端会调 detail 补全） |
| `playLines` | PlayLine[] | 多线路 / 分集 |
| `subtitles` | Array | 外挂字幕 `{url,label,language?}` |

`type` 决定客户端怎么处理：`tv`/`anime`/`variety` 会走剧集逻辑（分集、续播、下一集），
`movie` 走单片逻辑。动漫和综艺**不要**偷懒写成 `tv`。

### PlayLine / EpisodeItem

```ts
interface PlayLine {
  label: string          // 线路名，如 "高清"
  episodes: EpisodeItem[]
}
interface EpisodeItem {
  no: number             // 集号，从 1 开始
  title: string          // "第01集"
  playUrl: string        // 直链或 resolve: 地址
}
```

## query 参数

### ListQuery

```ts
{
  page: number          // 页码，从 1 开始
  category?: string     // 分类 id，空串/"home" 表示首页
  keyword?: string      // 有值即搜索模式
  region?: string       // 地区筛选（需 capabilities.filters）
  year?: string         // 年份筛选
  sort?: 'default' | 'latest' | 'score'   // 排序
}
```

### DetailQuery

```ts
{ url: string }         // 详情页完整 URL
```

## ResolveResult

```ts
{
  url: string           // 真实 m3u8/mp4 地址
  type?: 'm3u8' | 'mp4' | 'other'
  headers?: Record<string, string>   // 需要带的防盗链头
}
```

## 返回值

`list` 返回 `CatalogResponse`：

```ts
{ items: CatalogItem[], hasMore?: boolean, nextCursor?: string | number }
```

`detail` 返回 `CatalogItem | null`。
`resolve` 返回 `ResolveResult | null`（`null` = 解析不了，客户端提示失败）。

## 服务端 HTTP API

这些是服务器对外暴露的接口（桌面客户端调用），写插件时一般不用关心：

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/` | 服务信息 + 插件列表 |
| GET | `/api/health` | 健康检查 |
| GET | `/api/sources` | 所有插件（含 `capabilities` 与分类） |
| GET | `/api/catalog?source=&category=&page=&region=&year=&sort=` | 列表，筛选参数原样透传给插件 |
| GET | `/api/search?q=&page=&source=` | 搜索；**不传 `source` 时并发搜所有启用插件，每条带 `sourceId`** |
| GET | `/api/detail?source=&url=` | 详情 |
| GET | `/api/resolve?url=&source=&format=` | 解析播放页（默认 302，`format=json` 返回 JSON） |
| GET | `/api/stream?url=&source=` | 媒体流代理（注入防盗链头、改写 m3u8） |
| GET | `/api/img?url=` | 图片代理 |
| GET | `/api/tmdb/*` | TMDB 元数据代理（需配置 `TMDB_API_KEY`） |
| POST | `/api/log` | 客户端上报日志 |

### 超时

服务器对每段链路都设了上限，插件里自己再设 `timeout` 只会更短，不会更长：

| 环节 | 上限 |
|------|------|
| 列表 / 搜索 | 12 000 ms |
| 详情 | 15 000 ms |
| 解析播放地址 | 15 000 ms |

超时后该请求返回错误，客户端提示「该线路暂时不可用」，不会拖死整个接口。

## 聚合搜索的 `source` 回传

不传 `source` 调 `/api/search` 时：

```jsonc
{ "items": [ { "…": "…", "sourceId": "example" }, { "…": "…", "sourceId": "mysite" } ] }
```

客户端拿 `sourceId` 当 `source` 去请求 detail / resolve。所以插件里**不要**自己造 `sourceId`，
也不要假设列表项里有它——只有聚合搜索这一条路径会加上。
