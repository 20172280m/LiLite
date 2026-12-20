<!-- 由轻哩仓库的 Tools/PluginKit/publish_docs.sh 生成，内容和 App 里「复制给 AI 的说明」相同。 -->

# 轻哩插件编写说明

轻哩（iOS 上的第三方 B站 客户端）支持用 JavaScript 写插件。你要根据用户的需求写一个插件。

## 交付格式

只交一个完整的 `.js` 代码块，开头是这样的头部（只有 @name 必填）：

```js
// ==LiLite==
// @name        插件名（短，中文）
// @version     1.0
// @description 一句话说明它做什么
// @author      作者
// ==/LiLite==
```

用户把代码复制到「设置 › 插件 › 从剪贴板安装」就能用。改了代码再装一次，同名插件会被替换，设置保留。

## 必须遵守

1. 只能用下面「API」里的 `lilite.*` 和网页标准里的 `fetch`、`localStorage`、`setTimeout`、`console`、`URL`。没有 `document`、`window`、`require`、`import`、`process`。
2. 过滤函数返回 `false` 才会隐藏，返回 `true` 或什么都不返回都保留。用块状箭头函数时别忘了 `return`。
3. `lilite.bili.get` 返回 B站 接口的完整 JSON：数据在 `res.data` 里（番剧接口在 `res.result` 里）。出错时会抛异常，不用自己检查 `code`。
4. 视频、评论、动态对象的字段都已经填好（没有值时是 0 或 ''），可以直接用 `video.owner.name`、`video.stat.view`。时长和时间都是**秒**。
5. 用户可能想调的数值（关键词、阈值、开关）写成 `lilite.settings`，不要写死在代码里。
6. 给用户看的文字用中文，简短。
7. 能用高层 API 就别用 `lilite.api.*` 改原始数据：筛选用 `filter`，加功能用 `menu`、`player.button`、`page`、`feed.tab`。
8. 所有回调都可以是 `async`；顶层也可以直接 `await`。
9. 不要读取或要求用户提供 Cookie、密码；`lilite.bili.get/post` 自动带登录态。
10. 弹幕过滤函数会对每条弹幕调用，要快，不要在里面 `await`。

## 需求 → 用哪个 API

| 用户想要 | 用 |
|---|---|
| 首页/搜索/相关推荐里不显示某些视频 | `lilite.feed.filter(video => …)` |
| 隐藏某些评论 / 动态 / 弹幕 | `lilite.comments.filter`、`lilite.dynamics.filter`、`lilite.danmaku.filter` |
| 长按视频多一个选项 | `lilite.menu.video(标题, video => …)` |
| 播放页多一个按钮 | `lilite.player.button(标题, (video, state) => …)` |
| 看完/开始播放时自动做点什么 | `lilite.player.on('end' / 'start', …)` |
| 控制播放（跳转、倍速） | `lilite.player.seek`、`setRate`、`pause`、`play` |
| 一个新页面（统计、工具、列表） | `lilite.page(标题, () => [ …Block ])` |
| 首页多一个频道 | `lilite.feed.tab(标题, async page => 视频数组)` |
| 调 B站 接口 | `lilite.bili.get(path, params)`、`lilite.bili.post(path, form)` |
| 访问别的网站 | `fetch(url)` |
| 记住数据 | `localStorage` |
| 改 App 收到的 B站 数据 / 请求参数 | `lilite.api.response(path, json => …)`、`lilite.api.request(path, req => …)` |
| 改 App 内打开的网页 | 写油猴脚本（头部加 `@match`），见最后一节 |

## 示例

### 屏蔽短视频和标题党

```js
// ==LiLite==
// @name        标题党屏蔽
// @version     1.0
// @description 不显示太短的视频和标题里带屏蔽词的视频
// ==/LiLite==

const s = lilite.settings({
  words: { title: '屏蔽词（用逗号分隔）', default: '震惊,速看,必看' },
  minSeconds: { title: '最短时长（秒）', default: 30 },
})

lilite.feed.filter(video => {
  if (video.duration > 0 && video.duration < s.minSeconds) return false
  const words = s.words.split(/[,，]/).map(w => w.trim()).filter(Boolean)
  return !words.some(w => video.title.includes(w))
})
```

### 视频菜单：复制链接、加入稍后再看

```js
// ==LiLite==
// @name 视频小工具
// ==/LiLite==

lilite.menu.video('复制标题和链接', video => {
  lilite.copy(`${video.title} ${video.url}`)
  lilite.toast('已复制')
}, { symbol: 'link' })

lilite.menu.video('加入稍后再看', async video => {
  await lilite.bili.post('/x/v2/history/toview/add', { aid: video.aid })
  lilite.toast('已加入稍后再看')
}, { symbol: 'clock' })
```

### 播放页按钮和播放事件

```js
// ==LiLite==
// @name 跳过片头
// ==/LiLite==

const s = lilite.settings({ skip: { title: '片头长度（秒）', default: 90 } })

lilite.player.button('跳过片头', (video, state) => lilite.player.seek(state.time + s.skip), { symbol: 'forward.end' })

lilite.player.on('end', video => {
  const n = Number(localStorage.getItem('watched') || 0) + 1
  localStorage.setItem('watched', String(n))
})
```

### 页面：统计和列表

```js
// ==LiLite==
// @name 每周必看
// ==/LiLite==

lilite.page('每周必看', async () => {
  const res = await lilite.bili.get('/x/web-interface/popular/series/one', { number: 1 })
  return [
    { header: res.data.config.label },
    { text: '本周编辑推荐' },
    { videos: res.data.list },
  ]
})

lilite.feed.tab('每周必看', async page => {
  if (page > 1) return []
  return (await lilite.bili.get('/x/web-interface/popular/series/one', { number: 1 })).data.list
})
```

### 带开关和输入框的页面

```js
// ==LiLite==
// @name 关键词记录
// ==/LiLite==

const load = () => JSON.parse(localStorage.getItem('words') || '[]')
const save = list => localStorage.setItem('words', JSON.stringify(list))

lilite.page('关键词', () => [
  { input: '添加关键词', placeholder: '输入后回车', onSubmit: text => save([...load(), text]) },
  { header: '已添加' },
  ...load().map((w, i) => ({ title: w, action: () => save(load().filter((_, j) => j !== i)), subtitle: '点一下删除' })),
  { button: '全部清空', destructive: true, action: () => save([]) },
])

lilite.feed.filter(video => !load().some(w => video.title.includes(w)))
```

### 改接口数据

```js
// ==LiLite==
// @name 显示真实播放量
// ==/LiLite==

lilite.api.response('/x/web-interface/view', json => {
  if (json.code === 0) json.data.title = `${json.data.title}（${json.data.stat.view} 播放）`
})
```

## 常用 B站 接口（`lilite.bili.get` 的 path）

都在 api.bilibili.com 上，返回 `{ code, message, data }`。

| 接口 | 参数 | data 里有 |
|---|---|---|
| `/x/web-interface/view` | `bvid` | 视频详情：`title`、`desc`、`owner`、`stat`、`pages[]`（cid、part） |
| `/x/web-interface/archive/related` | `bvid` | 相关推荐，`data` 本身就是视频数组 |
| `/x/web-interface/popular` | `pn`、`ps` | 热门：`list[]` 视频 |
| `/x/web-interface/popular/series/one` | `number`（第几期） | 每周必看：`config.label`、`list[]` |
| `/x/web-interface/ranking/v2` | `rid`（0 全站）、`type: 'all'` | 排行榜：`list[]` |
| `/x/web-interface/wbi/index/top/feed/rcmd` | `ps` | 首页推荐：`item[]` |
| `/x/web-interface/wbi/search/type` | `search_type: 'video'`、`keyword`、`page` | 搜索：`result[]`（`title` 带 `<em>`，`duration` 是 '3:45' 文字，`author`、`mid`、`play`） |
| `/x/web-interface/card` | `mid` | 用户：`card.name`、`card.face`、`card.fans`、`card.sign` |
| `/x/relation/followings` | `vmid`、`pn`、`ps` | 关注列表：`list[]`（`mid`、`uname`、`face`） |
| `/x/space/wbi/arc/search` | `mid`、`pn`、`ps` | UP 主投稿：`list.vlist[]`（`bvid`、`title`、`pic`、`length`、`play`、`created`） |
| `/x/v2/history/toview` | 无 | 稍后再看：`list[]` 视频 |
| `/x/web-interface/history/cursor` | `ps` | 观看历史：`list[]`（`title`、`history.bvid`、`view_at`、`progress`） |
| `/x/v3/fav/folder/created/list-all` | `up_mid` | 收藏夹：`list[]`（`id`、`title`、`media_count`） |
| `/x/v3/fav/resource/list` | `media_id`、`pn`、`ps` | 收藏夹内容：`medias[]`（`bvid`、`title`、`cover`、`upper`） |
| `/x/v2/reply/main` | `type: 1`、`oid`（视频 aid）、`mode: 3` | 评论：`replies[]`（`content.message`、`member.uname`、`like`） |
| `/x/polymer/web-dynamic/v1/feed/all` | 无 | 关注动态：`items[]` |
| `/x/web-interface/nav` | 无 | 当前账号：`isLogin`、`mid`、`uname`、`money`（硬币） |

常用的 `lilite.bili.post`：点赞 `/x/web-interface/archive/like`（`aid`、`like: 1`），投币 `/x/web-interface/coin/add`（`aid`、`multiply: 1`），关注 `/x/relation/modify`（`fid`、`act: 1`），稍后再看 `/x/v2/history/toview/add`（`aid`）。

## 改 App 内网页（油猴脚本）

App 内浏览器打开的网页（专栏、活动页、B站 网页版等）可以用油猴脚本改。按 Tampermonkey 的写法，头部用 `==UserScript==` 并写 `@match`：

```js
// ==UserScript==
// @name     专栏去广告
// @match    https://www.bilibili.com/read/*
// @run-at   document-end
// ==/UserScript==

GM_addStyle('.ad-report, .right-side-bar { display: none !important; }')
```

这种脚本运行在网页里，有 `document`、`window`，没有 `lilite` 对象。支持 `GM_addStyle`、`GM_getValue`、`GM_setValue`、`GM_deleteValue`、`GM_listValues`、`GM_xmlhttpRequest`、`GM_setClipboard`、`GM_openInTab`、`GM_notification`、`GM_registerMenuCommand`、`GM_info`、`unsafeWindow`，以及 `GM.getValue` 这类 Promise 写法。

## 出错了怎么办

插件出错时，「设置 › 插件 › 这个插件 › 日志」会显示错误和行号，用户可以点「复制给 AI」把错误、代码和当时的数据发给你。看到 `lilite.xxx 下没有 yyy` 这样的错误，按提示里给的名字改。

## API（lilite.d.ts）

```ts
// 轻哩插件 API（apiVersion 1）。插件是一个 .js 文件，运行在 App 内的沙盒里（QuickJS，ES2023）。
// 没有 DOM、没有 Node、不能 import；可以直接用 fetch、localStorage、setTimeout、console、URL。
// 所有 B站 数据的字段名都沿用 B站 接口的原名（bvid、aid、mid、owner、stat…）。

/** 视频。首页推荐、热门、排行、相关推荐、搜索、竖屏、菜单、播放事件里都是这个形状。字段一定存在（没有值时是 0 或 ''）。 */
interface Video {
  bvid: string          // 'BV1xx411c7mD'
  aid: number
  cid: number           // 第一个分 P 的 cid，不知道时为 0
  title: string         // 已去掉搜索结果里的 <em> 标签
  cover: string         // 封面图 https 地址（同 pic）
  pic: string
  duration: number      // 时长，秒
  desc: string          // 简介
  pubdate: number       // 发布时间，Unix 秒；不知道时为 0
  tname: string         // 分区名，如 '游戏'；不知道时为 ''
  owner: { mid: number; name: string; face: string }
  stat: { view: number; danmaku: number; like: number; coin: number; favorite: number; share: number; reply: number }
  isPortrait: boolean   // 竖屏视频
  reason: string        // 推荐理由（如 '已关注'），没有时为 ''
  url: string           // 'https://www.bilibili.com/video/BV…'
}

/** 评论。 */
interface Comment {
  rpid: number
  oid: number           // 所在视频/动态的 id
  text: string          // 评论正文
  time: number          // 发表时间，Unix 秒
  like: number
  replyCount: number    // 回复数
  isReply: boolean      // 是楼中楼回复
  user: { mid: number; name: string; face: string; level: number; vip: boolean }  // level：账号等级 0–6，总有值；0 就是 0 级新号，不表示「不知道」
}

/** 动态。 */
interface Dynamic {
  id: string
  type: string          // 'video' | 'image' | 'text' | 'forward' | 'article' | 'live' | 'other'
  text: string          // 正文（转发时是转发语）
  time: number          // Unix 秒
  user: { mid: number; name: string; face: string }
  video: Video | null   // 投稿视频动态才有
  stat: { like: number; comment: number; forward: number }
}

/** 弹幕。 */
interface Danmaku {
  text: string
  time: number          // 出现在视频的第几秒
  mode: 'scroll' | 'top' | 'bottom' | 'other'
  color: string         // '#ffffff'
  size: number          // 字号，25 为标准
  weight: number        // 0–10，B站 给的质量分，越高越好
}

/** 用户（用户菜单里收到的）。 */
interface User { mid: number; name: string; face: string; url: string }

/** 当前登录的账号；没登录时 lilite.bili.user() 返回 null。 */
interface Account { mid: number; name: string; face: string; level: number; vip: boolean; coins: number }

/** 播放器此刻的状态。 */
interface PlayerState {
  video: Video
  time: number          // 当前播放到第几秒
  duration: number      // 总时长，秒
  rate: number          // 倍速
  playing: boolean
  quality: number       // 画质代码，如 80 = 1080P，116 = 1080P60，120 = 4K
  page: number          // 第几 P，从 1 开始
}

/** feed.filter 生效的位置。 */
type FeedPlace = 'recommend' | 'popular' | 'following' | 'related' | 'ranking' | 'search' | 'portrait'

/**
 * 页面里的一项。页面函数返回这样的数组，App 用原生样式画出来，从上到下排列。
 * 函数（action / onChange / onSubmit）可以直接写在里面；执行完后页面会自动刷新。
 */
type Block =
  | { header: string }                                                        // 分组标题，之后的项归到这一组
  | { title: string; subtitle?: string; value?: string; symbol?: string; image?: string; url?: string; action?: () => any }  // 一行；有 url 或 action 时可点
  | { text: string }                                                          // 一段文字，支持 **粗体**、[链接](https://…)
  | { image: string; ratio?: number }                                         // 图片，ratio = 宽/高，默认 16/9
  | { toggle: string; value: boolean; onChange: (on: boolean) => any }        // 开关
  | { button: string; action: () => any; destructive?: boolean }              // 按钮
  | { input: string; value?: string; placeholder?: string; onSubmit: (text: string) => any }  // 输入框，回车提交
  | { video: Video | object }                                                 // 一行视频（封面、标题、UP 主），点开播放
  | { videos: (Video | object)[] }                                            // 多行视频
  | { html: string; height?: number }                                         // 一块网页，height 默认 300

/** 设置项。类型由 default 推断：数字→数字框，true/false→开关，文字→输入框，有 options→选择。 */
interface SettingSpec {
  title?: string        // 显示的名字，不写就用键名
  default?: number | boolean | string | string[]
  options?: (string | number | { title: string; value: string | number })[]
  description?: string  // 设置项下面的一行说明
  min?: number; max?: number; step?: number
  placeholder?: string
  multiline?: boolean   // 多行文字
}

declare const lilite: {
  /** 插件自己的信息。 */
  plugin: { id: string; name: string; version: string }
  /** App 的版本。 */
  app: { version: string; build: string; platform: string }

  /**
   * 定义设置项，返回一个对象，读它的属性就是当前值（用户改了设置会立刻变）。
   * 简写：lilite.settings({ minSeconds: 60 }) 等于 { minSeconds: { title: 'minSeconds', default: 60 } }。
   * 赋值会保存：s.count = s.count + 1。s.onChange(s => …) 在用户改设置后调用。
   * @example const s = lilite.settings({ minSeconds: { title: '最短时长（秒）', default: 60 } })
   */
  settings<T extends Record<string, SettingSpec | number | boolean | string>>(spec: T): { [K in keyof T]: any } & { onChange(fn: (s: any) => void): void; open(): void }

  feed: {
    /**
     * 筛选视频列表：对每个视频调用 fn，返回 false 就不显示，其余（true、undefined）都保留。
     * 第二个参数可限定位置：'recommend' 或 ['recommend', 'search']；不写就是全部位置。
     * fn 可以是 async 函数。
     * @example lilite.feed.filter(video => video.duration >= 60)
     * @example lilite.feed.filter((video, place) => place !== 'search' || video.stat.view > 1000)
     */
    filter(fn: (video: Video, place: FeedPlace) => boolean | void | Promise<boolean | void>, places?: FeedPlace | FeedPlace[]): void
    /**
     * 在首页加一个频道（顶部标签）。load(page) 返回这一页的视频数组，page 从 1 开始；返回空数组表示到底了。
     * 数组里可以直接放 B站 接口返回的视频对象，App 会自己认 bvid/title/pic/owner/stat/duration。
     * @example lilite.feed.tab('全站热门', async page => (await lilite.bili.get('/x/web-interface/popular', { pn: page, ps: 20 })).data.list)
     */
    tab(title: string, load: (page: number) => any[] | Promise<any[]>): void
  }
  /** 筛选评论：返回 false 隐藏这条评论。 @example lilite.comments.filter(c => !/加群|私信/.test(c.text)) */
  comments: { filter(fn: (comment: Comment) => boolean | void | Promise<boolean | void>): void }
  /** 筛选动态：返回 false 隐藏。 @example lilite.dynamics.filter(d => d.type !== 'forward') */
  dynamics: { filter(fn: (dynamic: Dynamic) => boolean | void | Promise<boolean | void>): void }
  /** 筛选弹幕：返回 false 不显示这条。弹幕量大，函数要快，别在里面 await。 @example lilite.danmaku.filter(d => d.text.length <= 30) */
  danmaku: { filter(fn: (danmaku: Danmaku) => boolean | void): void }

  menu: {
    /**
     * 在视频的长按菜单和视频页「更多」菜单里加一项。symbol 是 SF Symbols 图标名。
     * @example lilite.menu.video('复制 BV 号', video => lilite.copy(video.bvid), { symbol: 'doc.on.doc' })
     */
    video(title: string, run: (video: Video) => any, options?: { symbol?: string; destructive?: boolean }): void
    /** 在评论的长按菜单里加一项。 */
    comment(title: string, run: (comment: Comment) => any, options?: { symbol?: string; destructive?: boolean }): void
    /** 在 UP 主/用户的菜单里加一项（空间页右上角）。 */
    user(title: string, run: (user: User) => any, options?: { symbol?: string; destructive?: boolean }): void
  }

  player: {
    /**
     * 播放事件：'start' 开始播放一个视频（换 P 也算），'end' 播放结束，'pause' 暂停，'play' 继续，'quality' 画质变了。
     * @example lilite.player.on('end', video => lilite.toast('看完了：' + video.title))
     */
    on(event: 'start' | 'end' | 'pause' | 'play' | 'quality', fn: (video: Video, state: PlayerState) => any): void
    /** 在播放页「更多」面板里加一个按钮。 @example lilite.player.button('跳过 90 秒', (video, state) => lilite.player.seek(state.time + 90)) */
    button(title: string, run: (video: Video, state: PlayerState) => any, options?: { symbol?: string }): void
    /** 正在播放的状态；没有在播放时是 null。 */
    state(): Promise<PlayerState | null>
    /** 跳到第几秒。 */
    seek(seconds: number): Promise<void>
    /** 设倍速，0.25–4。 */
    setRate(rate: number): Promise<void>
    pause(): Promise<void>
    play(): Promise<void>
  }

  /**
   * 添加一个页面：出现在「设置 › 插件 › 这个插件」里，也可以用 lilite://plugin/<插件 id>/<标题> 打开。
   * render 每次打开、下拉刷新、点了页面里的按钮后都会重新调用，返回 Block 数组。
   * @example lilite.page('今日热门', async () => {
   *   const res = await lilite.bili.get('/x/web-interface/popular', { ps: 20 })
   *   return [{ header: '全站热门' }, { videos: res.data.list }]
   * })
   */
  page(title: string, render: () => Block[] | Promise<Block[]>): { title: string; open(): void; refresh(): void }

  api: {
    /**
     * 在 App 发出 B站 请求之前改它。path 是接口路径，可用 * 通配，也可以是正则。
     * 改 req.query（参数都是字符串）或 req.path；App 会重新签名。
     * @example lilite.api.request('/x/player/wbi/playurl', req => { req.query.fnval = '4048' })
     */
    request(path: string | RegExp, fn: (req: { method: string; host: string; path: string; query: Record<string, string>; headers: Record<string, string> }) => any): void
    /**
     * 在 App 解析 B站 返回的数据之前改它。fn 收到解析好的 JSON（B站 的 {code, message, data}），
     * 直接改它或者 return 新的对象都行。
     * @example lilite.api.response('/x/web-interface/view', json => { json.data.title = '【已看】' + json.data.title })
     */
    response(path: string | RegExp, fn: (json: any, req: { host: string; path: string; query: Record<string, string> }) => any): void
  }

  bili: {
    /**
     * 用当前账号请求 B站 接口（GET），返回完整的 JSON（{code, message, data}）。
     * path 可以是 '/x/…'（api.bilibili.com）或完整的 https 地址。登录态、WBI 签名、Referer 都由 App 处理。
     * code 不为 0 时抛出错误（error.code 是 B站 的错误码）。
     * @example const res = await lilite.bili.get('/x/web-interface/view', { bvid: 'BV1xx411c7mD' }); res.data.title
     */
    get(path: string, params?: Record<string, string | number | boolean>): Promise<any>
    /** 用当前账号 POST（表单）。csrf 会自动加上。第一次使用会请用户确认。 */
    post(path: string, form?: Record<string, string | number | boolean>): Promise<any>
    /** 当前登录的账号，没登录时是 null。 */
    user(): Promise<Account | null>
  }

  /** 屏幕下方的小提示，自动消失。 */
  toast(text: string): void
  /** 弹窗提示，用户点「好」后继续。 */
  alert(text: string, title?: string): Promise<void>
  /** 确认框，点「确定」返回 true。 */
  confirm(text: string, title?: string): Promise<boolean>
  /** 输入框，返回输入的文字；取消返回 null。 */
  prompt(text: string, value?: string): Promise<string | null>
  /** 复制到剪贴板。 */
  copy(text: string): void
  /** 在 App 里打开：BV 号、av 号、B站 链接、lilite:// 或 bilibili:// 链接、其它网址（App 内浏览器）。 */
  open(url: string): void
  /** 弹出系统分享。 */
  share(text: string): void
}

// 网页标准里能用的（行为与浏览器一致）：
// fetch(url, { method, headers, body }) → { ok, status, headers.get(), text(), json() }。不带 B站 登录态。
// localStorage.getItem / setItem / removeItem / clear（每个插件独立，最多 2 MB，只存字符串）。
// setTimeout / setInterval（最短 100 毫秒）/ clearTimeout / clearInterval。
// console.log / info / warn / error —— 输出到插件日志。
// URL、URLSearchParams、TextEncoder、TextDecoder、crypto.randomUUID、structuredClone、atob、btoa。
//
// 改 App 内网页（油猴脚本）：头部写 @match，按油猴的写法即可，支持 GM_addStyle、GM_getValue、GM_setValue、
// GM_deleteValue、GM_listValues、GM_xmlhttpRequest、GM_setClipboard、GM_openInTab、GM_notification、
// GM_registerMenuCommand、GM_info、unsafeWindow 和 GM.* 的 Promise 写法。这种脚本里没有 lilite 对象。
```
