# 插件 API 参考

完整类型定义在 [src/types.ts](https://github.com/65tiankehan/tengriqaServer-Case/blob/main/src/types.ts)。下面是字段说明。

## SourcePlugin（插件对象）

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `id` | string | ✅ | 唯一 id，小写字母/数字/连字符，会出现在 URL 和 item id 前缀 |
| `name` | string | ✅ | 客户端显示的片源名 |
| `version` | string | ✅ | 版本号，如 `1.0.0` |
| `baseUrl` | string | ✅ | 源站根地址 |
| `description` | string | | 描述 |
| `enabled` | boolean | | 设为 `false` 跳过加载 |
| `categories()` | | ✅ | 返回分类列表 |
| `list(query, ctx)` | | ✅ | 列表 / 搜索 |
| `detail(query, ctx)` | | 可选 | 详情 / 多集 |
| `resolve(url, ctx)` | | 可选 | 解析播放页真实地址 |

## CatalogItem（单条影片）

| 字段 | 类型 | 说明 |
|------|------|------|
| `id` | string | 同插件内唯一，框架会自动加插件前缀 |
| `title` | string | 片名 |
| `type` | `'movie' \| 'tv' \| 'live' \| 'other'` | 影响分类和详情页展示 |
| `year` | number | 年份 |
| `poster` | string | 海报完整 URL |
| `backdrop` | string | 背景图完整 URL |
| `rating` | number | 评分 0-10 |
| `genres` | string[] | 类型标签 |
| `synopsis` | string | 简介 |
| `quality` | string | 画质标签，如 `4K` / `1080P` |
| `cast` | string[] | 演职人员 |
| `playUrl` | string | **核心字段**：直链或 `resolve:<播放页URL>` |
| `detailUrl` | string | 详情页 URL（有则客户端会调 detail 补全） |
| `playLines` | PlayLine[] | 多线路 / 分集 |
| `subtitles` | Array | 外挂字幕 `{url,label,language?}` |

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
`resolve` 返回 `ResolveResult | null`。

## 服务端 HTTP API

这些是服务器对外暴露的接口（桌面客户端调用），写插件时一般不用关心：

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/` | 服务信息 + 插件列表 |
| GET | `/api/health` | 健康检查 |
| GET | `/api/sources` | 所有插件 |
| GET | `/api/catalog?source=&category=&page=` | 列表 |
| GET | `/api/search?source=&q=&page=` | 搜索 |
| GET | `/api/detail?source=&url=` | 详情 |
| GET | `/api/resolve?url=&source=&format=` | 解析播放页（默认 302，`format=json` 返回 JSON） |
| GET | `/api/stream?url=&source=` | 媒体流代理（注入防盗链头、改写 m3u8） |
| GET | `/api/img?url=` | 图片代理 |
| GET | `/api/tmdb/*` | TMDB 元数据代理（需配置 TMDB_API_KEY） |
