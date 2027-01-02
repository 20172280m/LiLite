<!-- 由轻哩仓库的 Tools/PluginKit/publish_docs.sh 生成，内容和 App 里「复制给 AI 的说明」相同。 -->

# 轻哩插件编写说明

轻哩插件是一个 JavaScript 文件。第一次写插件，可以先安装下面的「复制 BV 号」，再按需求查找 API 和示例。

## 快速上手

复制下面的完整代码，打开轻哩「设置 › 插件」（116 以后「我的」里也有「插件」），点右上角「＋ › 从剪贴板安装」，确认安装。长按首页的视频卡片，点「复制 BV 号」，再到备忘录里粘贴，应该能看到以 `BV` 开头的视频编号。

```js
// ==LiLite==
// @id          com.example.copy-bvid
// @name        复制 BV 号
// @versionCode 1
// @version     1.0
// @description 长按视频卡片复制 BV 号
// @icon        doc.on.doc orange
// @permission  clipboard
// ==/LiLite==

lilite.menu.video('复制 BV 号', video => {
  if (!video.bvid) return lilite.toast('这个视频没有 BV 号')
  lilite.copy(video.bvid)
  lilite.toast('已复制 BV 号')
}, { symbol: 'doc.on.doc' })
```

## 交付和更新

- 给用户写插件时，只交付一个完整的 `.js` 代码块，包含头部和实现。用简短的中文写 `@name`，可选填 `@author` 和 `@icon`（SF Symbols 名称，后面可加颜色）。
- 新插件请换成自己的 `@id`。用 3 到 80 个英文字母、数字、点、短横线或下划线，首尾不能是点。App 会把字母转成小写。
- 更新时保留原来的 `@id`，把 `@versionCode` 加大，再安装即可沿用设置。原来没写 `@id` 的插件，看它详情页里源代码的头部，App 保存或发布时会补上。
- 右上角「＋」里也能选「从文件安装」或「从网址安装」。

## 头部：插件信息和权限

头部和安卓的清单一样，写明插件是谁、第几版、要用什么。插件接口现在是 2.0：`@versionCode` 和 `@permission` 必须写，缺一个就装不上。

| 字段 | 作用 |
|---|---|
| `@id` | 插件 ID，定下来就不能改。改了会被当成另一个插件 |
| `@name` | 名称，随时可以改 |
| `@versionCode` | 版本号，正整数。每次更新都要变大，App 只看它判断有没有新版 |
| `@version` | 版本名称，给人看的，例如 `1.2` |
| `@minApi` | 需要的最低接口版本，现在是 `2.0`，一般不用写 |
| `@permission` | 要用的权限，逗号隔开，可以写多行。什么都不需要就写 `none` |
| `@connect` | 要连的网站，只写域名，空格隔开。写 `example.com` 也包含它的子域名；不写就是任何网站 |
| `@changelog` | 这一版改了什么，一行一条，可以写多行 |
| `@description`、`@author`、`@icon` | 介绍、作者、图标 |

权限没声明就用不了：调用会抛异常，注册不生效，日志里会写缺哪一个。用户装的时候能看到全部权限，以后可以逐个关掉，所以只写真正用到的，并且让插件在被关掉一项时还能正常工作。

| `@permission` | 要用到这些时声明 |
|---|---|
| `feed`、`comments`、`dynamics` | `lilite.feed.*`、`lilite.comments.*`、`lilite.dynamics.*` |
| `danmaku` | `lilite.danmaku.*` |
| `player` | `lilite.player.*`、`lilite.listen.*` |
| `network` | `fetch`、`WebSocket`、`lilite.download`、`GM_xmlhttpRequest`，以及显示别的网站的图片和网页 |
| `biliRead` | `lilite.bili.get`、`user`、`request`、`run` |
| `biliWrite` | `lilite.bili.post`、`lilite.live.send`，还有 `request`、`run` 里会改动账号的操作 |
| `cookie` | `lilite.bili.cookie()`，连 B站 的登录服务，或者把登录 Cookie 发给别的网站。**高危** |
| `rewrite` | `lilite.api.*` |
| `actions` | `lilite.actions.*` |
| `app` | 改 App 的设置、布局、主题、图标 |
| `ai` | `lilite.ai` |
| `ui` | `lilite.ui.*` |
| `clipboard` | `lilite.copy`、`lilite.photos.copy` |
| `files`、`photos`、`download` | `lilite.files.*`；`lilite.photos.*` 和 `lilite.download` 存进相册（`to: 'photos'`）；`lilite.cache.*` |
| `device` | `lilite.device.*`、`lilite.notify.*` |
| `live`、`agent`、`plugins`、`toy` | 同名的 `lilite.*` |

设置、`localStorage`、菜单、页面、面板和提示不需要权限。

- `cookie` 等于用户的登录状态。声明了也不会直接给，第一次用到时用户要再点一次「允许」；发到别的网站时，会写明发给谁。能用 `lilite.bili.get`、`post`、`request` 就不要用它。
- 发布到市场：打开插件详情页点「发布到插件市场」，先验证 B站 账号，几分钟内自动审核。市场里显示昵称和 UID，116 以后可以关掉「在市场里显示发布者」；偷登录信息、偷偷操作账号的插件会被下架，并永久禁止投稿。

## 必须遵守

1. 只能用下面「API」里的 `lilite.*` 和网页标准里的 `fetch`、`WebSocket`、`localStorage`、`setTimeout`、`console`、`URL`、`Blob`、`FormData`。没有 `document`、`window`、`require`、`import`、`process`。
2. 过滤函数返回 `false` 才会隐藏，返回 `true` 或什么都不返回都保留。用块状箭头函数时别忘了 `return`。
3. `lilite.bili.get` 返回 B站 接口的完整 JSON：数据在 `res.data` 里（番剧接口在 `res.result` 里）。出错时会抛异常，不用自己检查 `code`。
4. 视频、评论、动态对象的字段都已经填好（没有值时是 0 或 ''），可以直接用 `video.owner.name`、`video.stat.view`。时长和时间都是**秒**。
5. 用户可能想调的数值（关键词、阈值、开关）写成 `lilite.settings`，不要写死在代码里。
6. 给用户看的文字用中文，简短。
7. 能用高层 API 就别用 `lilite.api.*` 改原始数据（换播放地址用 `player.redirect`，改页面布局用 `lilite.ui`）：筛选用 `filter`，改卡片用 `feed.map`，加功能用 `menu`、`player.button`、`page`、`sheet`、`video.section`、`feed.tab`。
8. 所有回调都可以是 `async`；顶层也可以直接 `await`。
9. 不要让用户粘贴 Cookie、密码、API Key；`lilite.bili.get/post` 自动带登录态，`lilite.ai` 自动用用户填好的模型。
10. 弹幕的 `filter` / `map` 和 `feed.map` 会对每一项调用，要快，不要在里面 `await`。要查接口的（成分、粉丝数）用 `comments.badge`，它在后台慢慢算。评论的 `filter` 和 `map` 每页一共只等 2 秒，超时就按原样显示。
11. 只想读内容（比如记下评论里的图片）就不要返回 `false`：`c => c.pictures.length > 0 && 记下(c)` 会把没有图的评论全部隐藏。写成 `c => { if (c.pictures.length) 记下(c); return true }`。
12. 页面函数（render）每次打开、刷新都会调用。打开就该看到的内容（排行、列表、详情）直接在 render 里 `await` 取，用户一打开就有；只有很慢的事（问 AI、几十次请求）才放进按钮或后台，结果存进 render 外面的变量，再 `refresh()`，不要在 render 里每次都做。
13. 同一个用户、视频会反复出现：查接口的结果用 `Map` 缓存，要留到下次用 `lilite.store.set(名字, 值, '1d')`（116 以后，之前用 `localStorage`）。
14. 实时变化的内容（聊天、人数、进度）不要反复 `refresh()`：给块写 `id`，用 `page.update(id, …)`、`page.append(id, […])` 只改那一块。播放器、网页、滚动位置都不会断（116 以后）。
15. 不要在 `{ html }` 里用 `<video>`、hls.js、flv.js 自己做播放器，也不要在网页里画弹幕：用 `{ player }` 块和 `player.danmaku`，FLV、后台播放、画中画、横屏全屏、手势都是现成的（116 以后）。
16. 页面打开后才需要的计时、连接写在 `onOpen(view)` 里，用 `view.every`、`view.socket`、`view.fetch`：离开页面会自己停，不用写清理（116 以后）。
17. 标着「116 以后」的接口，115 和更早的版本没有：用到它们的插件开头写 `if (!lilite.has?.('kit')) lilite.toast('请先更新轻哩')`，只是锦上添花的就判断一下再用。`lilite.has` 也是 116 才有，所以问号不能省。

## 需求 → 用哪个 API

| 用户想要 | 用 |
|---|---|
| 首页/搜索/相关推荐里不显示某些视频 | `lilite.feed.filter(video => …)` |
| 隐藏某些评论 / 动态 / 弹幕 | `lilite.comments.filter`、`lilite.dynamics.filter`、`lilite.danmaku.filter` |
| 长按视频多一个选项 | `lilite.menu.video(标题, video => …)` |
| 长按视频标题多一个选项；选中评论文字后多一个选项 | `lilite.menu.title(标题, video => …)`；`lilite.menu.text(标题, ({ text }) => …)` |
| 播放页多一个按钮 | `lilite.player.button(标题, (video, state) => …, { place: 'inlineBottom' })`，`place` 决定它直接出现在画面上的哪里 |
| 按钮亮起、换字、加角标、先藏起来 | `const b = lilite.player.button(…)`，之后 `b.update({ active: true, badge: '3' })` |
| 画面上一直显示点什么（剩余时间、比分、歌词） | `lilite.player.overlay((video, state) => [ …Block ], { place: 'topRight' })` |
| 缩成应用内小窗、小窗里显示弹幕或文字 | `lilite.player.mini()`、`lilite.app.settings.set('play.miniBullets', true)`、`lilite.player.overlay(…, { mini: true })` |
| 立刻飞一条自己看的弹幕 | `lilite.danmaku.show('前方高能', { color: 'yellow' })` |
| 换掉点赞、收藏、分享、关注、发弹幕这些按钮的行为 | `lilite.actions.on('favorite', async video => { …; return true })` |
| 替用户按下 App 的按钮 | `lilite.actions.run('like')` |
| 隐藏、换掉 App 页面里的某一块，或在旁边加内容 | `lilite.ui.hide('video.tags')`、`lilite.ui.replace(位置, …)`、`lilite.ui.insert(位置, …)` |
| 换掉 App 的整个页面（历史、收藏夹、排行…） | `lilite.ui.page('history', () => [ …Block ], { title: '历史' })` |
| 换掉首页、动态、我的、搜索、视频页、直播间、刷视频、空间，做成自己的客户端 | `lilite.ui.page('video', lilite.kit.videoPage({ … }))`，见「做一个自己的客户端」（116 以后） |
| App 里的视频卡片、评论、动态换成自己画的样子 | `lilite.ui.cell('video', v => lilite.kit.video(v))`（116 以后） |
| 播放器的控制栏全部自己画 | `{ player: { controls: (s, player) => [ …Block ] } }`，App 自己的视频页用 `lilite.player.overlay(render, { place: 'controls' })`（116 以后） |
| 播放 B站 视频、番剧，放在自己的页面里 | `{ player: { bvid } }`、`{ player: { epId } }`（116 以后） |
| 自己的播放器返回后缩成 App 的迷你条、小窗，或进画中画 | `{ player: { mini: 'bar' } }`、`player.enterMini('window')`、`player.enterPiP()`（116 以后） |
| 跟手拖动、翻页、滚动联动、转场动画、画图 | `lilite.value()`、`onPan`、`{ pager }`、`scrollY`、`transition`、`{ canvas }`、`{ path }`，见「手势和动画」（116 以后） |
| 推荐、热门、搜索、评论、点赞投币这些数据，不想自己拼接口 | `lilite.data.recommend()`、`search`、`comments`、`like`…（116 以后） |
| 在 App 的页面右上角、视频点赞那一排加按钮 | `lilite.ui.button('favorites', 标题, fn, { symbol })`、`lilite.ui.button('video.actions', …)` |
| 去掉、重排点赞投币收藏那一排 | `lilite.ui.actionBar({ hide: ['dislike'], order: ['favorite', 'like'] })` |
| 双击、长按、单击画面做别的事，键盘快捷键 | `lilite.actions.on('doubleTap' / 'longPress', …)`（单击 `'tap'`、刷视频 `'storyTap'`、直播间 `'liveTap'` 这些是 116 以后）、`lilite.app.shortcut('cmd+k', 标题, fn)` |
| 画面上的提示、卡片、控制栏、按钮变透明、变小、挪位置、不显示 | `lilite.player.look({ cards: 0.5, holdSpeed: { background: 0.2 }, story: { storyRail: 0.6 } })`，能改的全部名字见 `PlayerPart`（116 以后） |
| 改长按、左右滑、上下滑做什么，长按多久算长按 | `lilite.player.gestures({ story: { hold: 'seek' }, left: 'volume' })`（116 以后） |
| 滑动画面做 App 没有的事 | `lilite.player.gestures({ fullscreen: { middle: 'none' } })` 加 `lilite.player.on('slide', (video, state) => state.slide …)`（116 以后） |
| 控制栏显示、收起、停多久 | `lilite.player.controls({ show: true, hideAfter: 10 })`、`lilite.player.on('controls', …)`（116 以后） |
| 弹幕、字幕的字号、颜色、速度 | 是 App 的设置：`lilite.app.settings.list('弹幕')` 查名字，再 `lilite.app.settings.set` |
| 给某个 toy（B 站网页小游戏）加功能、画标注、做修改器 | `lilite.toy.mod(toy 链接或 slug, mod => { … })`，见「给 toy 写模块」 |
| 拿到视频的播放地址、下载视频 | `await lilite.player.resolve(bvid, { mp4: true })`，再 `lilite.download` |
| 换 CDN、用自己的代理或别的播放源 | `lilite.player.redirect((video, source) => { source.video.forEach(v => v.url = …) })`（离线缓存也走这里，地址要是 https） |
| 播放别的网站的视频、直播（FLV、m3u8、mp4…），自己控制 | `lilite.player.open({ url, headers, type: 'live', lines, qualities })`，放在页面里用 `{ player: { … } }` 块，见「直播网站」（116 以后） |
| 做别的网站的直播间，要和 App 自己的直播间一样（弹幕气泡、输入栏、表情、点赞、全屏、画中画） | `lilite.live.room({ title, user, player, onSend, tabs … })`，见「直播网站：App 的直播间」（116 以后） |
| 整个页面自己排版：叠层、渐变、玻璃、圆角、自己画的顶栏 | `{ box }`、`{ layers }` 和页面选项 `{ bar: false, scroll: false, safeArea: false }`，见「自己排版」（116 以后） |
| 播放器顶上那排返回、画中画、更多单独占一条，或一直显示 | `lilite.player.header({ place: 'above', always: true })`（116 以后） |
| 在自己的播放器上发弹幕、装整部视频的弹幕 | `player.danmaku.send(文字)`、`sendBatch`、`load`、`configure`（116 以后） |
| 加自己的字幕、换画质音质、截图、全屏、画中画 | `lilite.player.addSubtitle`、`setQuality`、`capture`、`fullscreen`、`pip` |
| 看完/开始播放时自动做点什么 | `lilite.player.on('end' / 'start', …)` |
| 控制播放（跳转、倍速） | `lilite.player.seek`、`setRate`、`pause`、`play` |
| 改视频卡片的标题、封面，加「已看过」这类小标签 | `lilite.feed.map(video => { video.badge = '…' })` |
| 在首页、搜索、相关推荐里混进自己挑的视频（AI 推荐）（116 以后） | `lilite.feed.insert('recommend', async videos => […], { at: 2, every: 4 })` |
| 给视频卡片加跑马灯边框和角标（116 以后） | `lilite.feed.mark(['BV…'], { border: ['#ff5c9d', '#3fa9ff'], label: 'AI 推荐' }, 'search')` |
| 评论者名字后面加标签（成分、等级、粉丝） | `lilite.comments.badge(async c => '标签')` |
| 改弹幕颜色/文字，或给视频加自己的弹幕 | `lilite.danmaku.map(d => …)`、`lilite.danmaku.add(video => [弹幕])` |
| 自动跳过片头片尾/广告，或在进度条上标出片段 | `lilite.player.segments(video => [{ start, end, title, action }])` |
| 播放时每秒做点什么（字幕、提醒、记录） | `lilite.player.on('time', (video, state) => …)` |
| 一个新页面（统计、工具、仪表盘、列表、小游戏） | `lilite.page(标题, render, { entry: 'mine' })` |
| 弹出结果、选项（点菜单/按钮后） | `await lilite.sheet(标题, () => [ …Block ])` |
| 视频页里多一块信息（数据、分析、AI 总结） | `lilite.video.section(标题, video => [ …Block ])` |
| 让 AI 总结、分类、翻译、打分 | `await lilite.ai(问题)`、`await lilite.ai({ prompt, json: true })` |
| 首页多一个频道 | `lilite.feed.tab(标题, async page => 视频数组)` |
| 首页右上角多一个按钮、底栏多一个栏目 | `lilite.page(标题, render, { entry: 'home' })`、`{ entry: 'tab' }` |
| 打开 App 自己的页面（历史、稍后再看、插件、设置里的某一类…） | `lilite.app.open('plugins')`，全部名字用 `await lilite.app.pages()` 查 |
| 「我的」页或首页右上角加一个按了就做事的入口 | `lilite.ui.entry(标题, () => …, { place: 'mine', symbol })` |
| 听视频（只听声音）、播放列表 | `lilite.listen.play(视频或数组)`、`add`、`next`、`lilite.listen.on('track', state => …)` |
| 改评论、动态的正文 | `lilite.comments.map`、`lilite.dynamics.map` |
| 不看置顶的购物广告评论 | `lilite.comments.filter(c => !(c.pinned && c.goods))` |
| 动态、大图、专栏、私信、直播弹幕、弹幕列表的菜单 | `lilite.menu.dynamic / image / article / message / live / danmaku / season / favorite` |
| 直播间弹幕（记录、筛选、提醒、自动回复） | `lilite.live.on('message', (m, room) => …)`、`lilite.live.filter`、`lilite.live.send` |
| 把图片、视频存进相册，自己起文件名 | `lilite.photos.save(网址, { name, album })` |
| 把图片拷贝到剪贴板（`lilite.copy` 只能复制文字） | `lilite.photos.copy(网址)` |
| 改 App 自带「保存图片」的相簿和文件名 | `lilite.actions.on('saveImage', p => ({ album: 'B站图片', name: … }))` |
| 下载文件、存大数据 | `lilite.download(网址, { name })`、`lilite.files.write / read` |
| 离线缓存视频 | `lilite.cache.add(bvid, { quality })` |
| 改 App 的设置、底栏、首页频道、主题、图标 | `lilite.app.settings.set`、`lilite.app.layout.set`、`lilite.app.themes.apply`、`lilite.app.icons.set` |
| 回到前台、断网、切换深色时做点什么 | `lilite.app.on('foreground' / 'network' / 'appearance', …)` |
| 被快捷指令、别的 App 用链接打开 | `lilite.app.on('url', ({ query }) => …)`，链接是 `lilite://plugin/<插件 id>/run?键=值` |
| 定时提醒 | `lilite.notify.show(标题, { daily: '08:30' })` |
| 振动、朗读、扫码、剪贴板 | `lilite.device.haptic / speak / scan / paste` |
| 关掉或换掉轻哩自己的振动（长按倍速、双击快进、点赞…） | `lilite.device.haptics({ hold: false, like: 'soft' })` |
| 让 AI 助手多会一样东西 | `lilite.agent.tool(英文名, 说明, { 参数: '说明' }, async args => …)` |
| 和别的插件配合 | `lilite.plugins.expose(名字, fn)`、`lilite.plugins.call(插件, 名字, …)` |
| 调 B站 接口 | `lilite.bili.get(path, params)`、`lilite.bili.post(path, form)`，其它形式用 `lilite.bili.request(url, { method, json, sign })` |
| 点赞、收藏、关注、发动态等常用操作 | `lilite.bili.run('like', { bvid })`，全部名字用 `await lilite.bili.commands()` 查 |
| 访问别的网站（可带自己的请求头、收字节、流式） | `fetch(url, { headers, onChunk })`、`WebSocket` |
| 长连接：自动重连、发心跳 | 页面里 `view.socket(url, { json, heartbeat, onMessage })`，不跟着页面的用 `lilite.socket`（116 以后） |
| 失败重试、限制同时请求几个、缓存几分钟 | `fetch(url, { retry: 3, ttl: '1m' })`、`lilite.queue({ concurrency: 4 })`、`lilite.store.remember(名字, '5m', async () => …)`（116 以后） |
| 拆包拼包、解压（弹幕协议） | `lilite.bytes.reader(buffer)`、`writer()`、`lilite.crypto.decompress(data, 'zlib' / 'brotli' / 'gzip')`（116 以后） |
| 看图片大小和主色、缩放、做二维码 | `lilite.image.info / resize / qrcode`（116 以后） |
| 打开 App 自己的视频页、直播间、空间、搜索、评论 | `lilite.open({ bvid } / { room } / { mid } / { search } / { comments: 'BV…' })`（116 以后；之前写链接，`lilite.open('BV…')`） |
| 记住数据 | `lilite.store`（任何值，可带有效期，116 以后）、`localStorage`（文字）、`lilite.files`（大文件） |
| 改 App 收到的 B站 数据 / 请求参数 | `lilite.api.response(path, json => …)`、`lilite.api.request(path, req => …)` |
| 改 App 内打开的网页 | 写油猴脚本（头部加 `@match`），见最后一节 |

## 把界面做好看

App 会用自己的卡片样式画 Block，你负责把内容组织好：

- 用 `{ header: '…' }` 分组，每组几行，别把几十行堆在一组里。挨着的行会自动合成一张卡片。
- 仪表盘先放 `{ stats: [...] }`（2–4 个大数字），再放 `{ chart }`，最后放明细列表。
- 页面要搜索就写 `lilite.page(标题, render, { search: '占位文字' })`：顶部出现系统样式的搜索框，用户一打字 render 就收到 `{ query }` 重新画。不要自己放一个 `input` 块当搜索框。
- 页面里的分类/时间范围切换用 `{ segments }`，状态存在外面的变量里；下拉选项多用 `{ select }`。
- 列表里一行点开详情：`{ title, avatar, value, action: () => lilite.sheet(…) }`；`{ users }` 只能点开空间。
- 封面列表用 `{ grid, aspectRatio, onTap }`（列数自动跟着屏幕宽度），分类用 `{ chips, sticky: true }`，几块并列的内容用 `{ tabs: [{ title, content }] }`，长列表用 `onLoad` / `onLoadMore` 自动翻页（都是 116 以后）。
- 要占满剩下的高度就写 `height: 'fill'`（116 以后），不要自己算屏幕高度；旋转、分屏、展开折叠屏会自动重排。
- 每行配一个 `symbol` 图标、有数值就写在 `value`；人用 `avatar`，视频直接用 `{ videos }`（`style: 'cards'` 是双列大卡片）。
- 一个页面只放一个 `primary: true` 的主按钮；删除、清空用 `destructive: true`。
- 没有数据时返回 `{ empty: '…', symbol: '…' }`，加载中的长任务给 `{ progress }` 或在按钮里 `lilite.toast`。
- 卡片样式不够用，就用 `{ box }`、`{ layers }` 自己排（116 以后，见「自己排版」）：还是原生的，深浅色和字号都跟着用户，优先于 `{ html }`。
- 要动画、canvas、小游戏，就用 `{ html }`：只有一个 html 块的页面会铺满整屏，颜色用主题变量 `var(--lilite-accent)`、`--lilite-text`、`--lilite-secondary`、`--lilite-card`（深浅色自动切换，别写死颜色），能点的东西至少 44×44，用 `window.lilite.post()` 和插件通信。

## 示例

### 屏蔽短视频和标题党

```js
// ==LiLite==
// @id          com.example.title-filter
// @name        标题党屏蔽
// @versionCode 1
// @version     1.0
// @description 不显示太短的视频和标题里带屏蔽词的视频
// @permission  feed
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
// @id          com.example.link-copy
// @name        视频小工具
// @versionCode 1
// @version     1.0
// @permission  biliWrite, clipboard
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
// @id          com.example.player-tools
// @name        跳过片头
// @versionCode 1
// @version     1.0
// @permission  player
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
// @id          com.example.stats-page
// @name        每周必看
// @versionCode 1
// @version     1.0
// @permission  biliRead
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
// @id          com.example.switch-page
// @name        关键词记录
// @versionCode 1
// @version     1.0
// @permission  feed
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

### 卡片标签和评论成分

```js
// ==LiLite==
// @id          com.example.card-labels
// @name        看过标记与成分
// @versionCode 1
// @version     1.0
// @permission  feed, comments, player, biliRead
// ==/LiLite==

const seen = new Set(JSON.parse(localStorage.getItem('seen') || '[]'))
lilite.player.on('start', video => {
  seen.add(video.bvid)
  localStorage.setItem('seen', JSON.stringify([...seen].slice(-2000)))
})
lilite.feed.map(video => {
  if (seen.has(video.bvid)) video.badge = '已看过'
  video.title = video.title.replace(/【[^】]{0,8}】/g, '').trim()
})

const cache = new Map()
lilite.comments.badge(async c => {
  if (!cache.has(c.user.mid)) {
    cache.set(c.user.mid, lilite.bili.get('/x/web-interface/card', { mid: c.user.mid }).then(r => r.data.card.fans).catch(() => 0))
  }
  const fans = await cache.get(c.user.mid)
  return fans >= 10000 ? { text: `${Math.round(fans / 1000) / 10} 万粉`, color: 'orange' } : null
})
```

### 片段跳过、自定义弹幕

```js
// ==LiLite==
// @id          com.example.segment-skip
// @name        片头片尾
// @versionCode 1
// @version     1.0
// @permission  danmaku, player
// ==/LiLite==

const s = lilite.settings({ intro: { title: '片头（秒）', default: 90 }, outro: { title: '片尾（秒）', default: 60 } })

lilite.player.segments(video => {
  if (video.duration < 600) return []
  return [
    { start: 0, end: s.intro, title: '片头' },
    { start: video.duration - s.outro, end: video.duration, title: '片尾', action: 'ask' },
  ]
})

lilite.danmaku.add(video => [{ text: '欢迎来到 ' + video.owner.name + ' 的视频', time: 3, color: 'pink', mode: 'top' }])
lilite.danmaku.map(d => { if (/^(哈|h){4,}$/i.test(d.text)) d.text = '哈哈哈' })
```

### 面板和 AI

```js
// ==LiLite==
// @id          com.example.ai-panel
// @name        评论 AI 分析
// @versionCode 1
// @version     1.0
// @permission  biliRead, ai
// ==/LiLite==

lilite.menu.video('AI 分析评论', async video => {
  lilite.toast('正在读评论…')
  const res = await lilite.bili.get('/x/v2/reply/main', { type: 1, oid: video.aid, mode: 3 })
  const texts = (res.data.replies || []).map(r => r.content.message).slice(0, 40)
  const r = await lilite.ai({
    system: '你是 B站 评论分析助手，回答用中文。',
    prompt: '分析下面的评论，返回 {"positive":0-100,"summary":"一句话","topics":["话题"]}：\n' + texts.join('\n'),
    json: true,
  })
  await lilite.sheet('评论分析', () => [
    { stats: [{ title: '好评', value: r.positive + '%', symbol: 'hand.thumbsup.fill', color: 'green' },
              { title: '评论', value: texts.length, symbol: 'text.bubble.fill' }] },
    { chart: 'pie', data: [{ label: '正面', value: r.positive }, { label: '其它', value: 100 - r.positive }] },
    { header: '总结' },
    { text: r.summary },
    { tags: r.topics },
  ])
}, { symbol: 'sparkles' })
```

### 视频页区块

```js
// ==LiLite==
// @id          com.example.video-section
// @name        视频数据
// @versionCode 1
// @version     1.0
// @permission  biliRead
// ==/LiLite==

lilite.video.section('数据', async video => {
  const v = (await lilite.bili.get('/x/web-interface/view', { bvid: video.bvid })).data
  const rate = n => (n / Math.max(v.stat.view, 1) * 100).toFixed(2) + '%'
  return [
    { stats: [
      { title: '点赞率', value: rate(v.stat.like), symbol: 'hand.thumbsup.fill', color: 'pink' },
      { title: '投币率', value: rate(v.stat.coin), symbol: 'bitcoinsign.circle.fill', color: 'orange' },
      { title: '收藏率', value: rate(v.stat.favorite), symbol: 'star.fill', color: 'yellow' },
    ] },
  ]
})
```

### 复杂插件：带仪表盘、搜索、筛选和网页的多功能工具

```js
// ==LiLite==
// @id          com.example.multi-tool
// @name        追更助手
// @versionCode 1
// @version     1.0
// @description 关注 UP 主更新统计、卡片标记、看过记录、我的页入口
// @permission  feed, biliRead
// ==/LiLite==

const store = {
  get: (k, d) => { try { return JSON.parse(localStorage.getItem(k)) ?? d } catch { return d } },
  set: (k, v) => localStorage.setItem(k, JSON.stringify(v)),
}
let range = 'week'            // 页面状态放在外面
let loading = false
let report = store.get('report', null)

async function refresh() {
  loading = true
  dashboard.refresh()
  try {
    const me = await lilite.bili.user()
    if (!me) throw new Error('先登录')
    const ups = (await lilite.bili.get('/x/relation/followings', { vmid: me.mid, ps: 20 })).data.list
    const rows = []
    for (const up of ups.slice(0, 10)) {
      const res = await lilite.bili.get('/x/space/wbi/arc/search', { mid: up.mid, ps: 5 })
      rows.push({ mid: up.mid, name: up.uname, face: up.face, videos: res.data.list.vlist })
    }
    report = { at: Date.now(), rows }
    store.set('report', report)
  } catch (e) {
    lilite.toast('刷新失败：' + e.message)
  } finally {
    loading = false
    dashboard.refresh()
  }
}

const dashboard = lilite.page('追更', ({ query }) => {
  if (!report) return [
    { empty: '还没有数据', symbol: 'person.2.wave.2' },
    { button: loading ? '读取中…' : '读取关注的 UP 主', primary: true, action: refresh },
  ]
  const days = range === 'week' ? 7 : 30
  const since = Date.now() / 1000 - days * 86400
  const rows = report.rows.filter(r => !query || r.name.includes(query))
  const fresh = rows.map(r => ({ ...r, count: r.videos.filter(v => v.created >= since).length }))
  return [
    { segments: [{ title: '近 7 天', value: 'week' }, { title: '近 30 天', value: 'month' }], value: range, onChange: v => { range = v } },
    { stats: [
      { title: 'UP 主', value: rows.length, symbol: 'person.2.fill' },
      { title: '新视频', value: fresh.reduce((a, r) => a + r.count, 0), symbol: 'play.rectangle.fill', color: 'pink' },
    ] },
    { chart: 'bar', title: '更新数', data: fresh.map(r => ({ label: r.name.slice(0, 4), value: r.count })) },
    { header: 'UP 主', note: '更新于 ' + new Date(report.at).toLocaleString() },
    ...fresh.map(r => ({ title: r.name, avatar: r.face, value: r.count + ' 个', url: 'https://space.bilibili.com/' + r.mid })),
    { button: loading ? '刷新中…' : '重新读取', action: refresh, symbol: 'arrow.clockwise' },
  ]
}, { entry: 'mine', symbol: 'person.2.wave.2.fill', color: 'teal', search: '筛选 UP 主' })

lilite.feed.map(video => {
  const up = report?.rows.find(r => r.mid === video.owner.mid)
  if (up) video.badge = '追更'
})
```

### 播放器：摆在画面上的按钮、浮层和自己的收藏

```js
// ==LiLite==
// @id          com.example.player-buttons
// @name        播放器增强
// @versionCode 1
// @version     1.0
// @description 画面上的计时、下载按钮、点收藏先选收藏夹
// @permission  player, network, biliRead, biliWrite, actions
// ==/LiLite==

lilite.player.overlay((video, state) => {
  const left = Math.max(0, state.duration - state.time) / state.rate
  return [{ text: `还剩 ${Math.floor(left / 60)}:${String(Math.floor(left % 60)).padStart(2, '0')}` }]
}, { place: 'topRight' })

const save = lilite.player.button('下载', async video => {
  save.update({ active: true })
  try {
    const source = await lilite.player.resolve(video, { mp4: true })
    await lilite.download(source.files[0], {
      name: video.title + '.mp4', headers: source.headers, to: 'photos',
      onProgress: p => save.update({ badge: Math.round(p.progress * 100) + '%' }),
    })
    lilite.toast('已存进相册')
  } finally { save.update({ active: false, badge: '' }) }
}, { symbol: 'arrow.down.circle', place: ['inlineBottom', 'wideLeft'] })

lilite.actions.on('favorite', async video => {
  const me = await lilite.bili.user()
  if (!me) return
  const folders = (await lilite.bili.get('/x/v3/fav/folder/created/list-all', { up_mid: me.mid, type: 2, rid: video.aid })).data.list || []
  await lilite.sheet('收藏到', () => folders.map(f => ({
    title: f.title, value: f.media_count + ' 个', symbol: f.fav_state ? 'star.fill' : 'star', color: 'yellow',
    action: async () => {
      await lilite.bili.post('/x/v3/fav/resource/deal', { rid: video.aid, type: 2, [f.fav_state ? 'del_media_ids' : 'add_media_ids']: f.id })
      f.fav_state = f.fav_state ? 0 : 1
    },
  })))
  return true   // 已经处理，App 不再执行原来的收藏
})
```

### 改 App 的页面，放进底栏，接快捷指令

```js
// ==LiLite==
// @id          com.example.app-pages
// @name        清爽布局
// @versionCode 1
// @version     1.0
// @permission  biliRead, ui, actions
// ==/LiLite==

const s = lilite.settings({ tags: { title: '隐藏视频标签', default: true }, hot: { title: '隐藏热搜', default: true } })
if (s.tags) lilite.ui.hide('video.tags')
if (s.hot) lilite.ui.hide('search.hot')

lilite.ui.insert('mine.top', async () => {
  const list = (await lilite.bili.get('/x/web-interface/history/cursor', { ps: 30 })).data.list
  const today = new Date().setHours(0, 0, 0, 0) / 1000
  return [{ stats: [{ title: '今天看了', value: list.filter(v => v.view_at >= today).length + ' 个', symbol: 'play.rectangle.fill' }] }]
})

lilite.page('稍后看', async () => [{ videos: (await lilite.bili.get('/x/v2/history/toview')).data.list || [] }], { entry: 'tab', symbol: 'clock' })

// 快捷指令打开 lilite://plugin/<插件 id>/run?word=猫
lilite.app.on('url', ({ query }) => lilite.actions.run('search', query.word))
```

### 加按钮、换掉整页、重排操作栏

```js
// ==LiLite==
// @id          com.example.action-row
// @name        我的历史
// @versionCode 1
// @version     1.0
// @permission  player, network, biliRead, ui, photos
// ==/LiLite==

lilite.ui.actionBar({ hide: ['dislike'], order: ['favorite', '下载', 'like'] })
lilite.ui.button('video.actions', '下载', async video => {
  const source = await lilite.player.resolve(video, { mp4: true })
  await lilite.download(source.files[0], { name: video.title + '.mp4', headers: source.headers, to: 'photos' })
}, { symbol: 'arrow.down.circle' })

lilite.ui.page('history', async ({ query }) => {
  const list = (await lilite.bili.get('/x/web-interface/history/cursor', { ps: 30 })).data.list
  const shown = list.filter(v => v.history.bvid && (!query || v.title.includes(query)))
  return [{ videos: shown.map(v => ({ bvid: v.history.bvid, title: v.title, cover: v.cover, owner: { mid: v.author_mid, name: v.author_name }, duration: v.duration })) }]
}, { title: '历史', search: '搜索历史' })
```

### 给 toy 写模块

模块函数会原样送进 toy 的网页里运行：只能用参数 `mod` 和网页自己的东西，函数外面的 `lilite`、变量、辅助函数（比如格式化时间的）都拿不到，要用就写在模块函数里面。先让用户说出 toy 的链接；不确定游戏里的对象叫什么，就让 App 里的 AI 助手打开这个 toy 查看，或写成能适应的形式。

```js
// ==LiLite==
// @id          com.example.toy-mod
// @name        星夜信使助手
// @versionCode 1
// @version     1.0
// @permission  toy
// ==/LiLite==

const helper = lilite.toy.mod('the-starry-flight', mod => {
  mod.slider('速度', { min: 0.5, max: 4, step: 0.1, value: 1 }, v => mod.speed(v))
  const show = mod.toggle('显示帧率', { value: true })
  let frames = 0, fps = 0, since = performance.now()
  mod.frame(() => {
    frames++
    const now = performance.now()
    if (now - since > 1000) { fps = frames; frames = 0; since = now; if (fps < 30) mod.send({ slow: fps }) }
  })
  mod.draw((ctx, width) => {
    if (!show.value) return
    ctx.font = '600 14px system-ui'
    ctx.fillStyle = '#fff'
    ctx.fillText(fps + ' 帧', width - 70, 28)
  })
  mod.expose('fps', () => fps)
}, { title: '速度和帧率' })

lilite.toy.on('message', data => { if (data.slow) lilite.toast('有点卡：' + data.slow + ' 帧') })
```

`mod` 的全部写法在下面的 LiLiteMods 声明里。

### 直播间

```js
// ==LiLite==
// @id          com.example.live-room
// @name        直播助手
// @versionCode 1
// @version     1.0
// @permission  files, device, live
// ==/LiLite==

const s = lilite.settings({ words: { title: '提醒词（逗号分隔）', default: '抽奖,上车' } })
const has = text => s.words.split(/[,，]/).some(w => w.trim() && text.includes(w.trim()))
lilite.live.filter(m => !/^(1|666+|哈+)$/.test(m.text))
lilite.live.on('message', (m, room) => {
  if (!has(m.text)) return
  lilite.device.haptic('success')
  lilite.toast(m.user.name + '：' + m.text)
})
lilite.live.on('superchat', (c, room) => lilite.files.append('醒目留言.txt', `${room.title}\t${c.user.name}\t¥${c.price}\t${c.text}\n`))
```

### 改接口数据

```js
// ==LiLite==
// @id          com.example.api-rewrite
// @name        显示真实播放量
// @versionCode 1
// @version     1.0
// @permission  rewrite
// ==/LiLite==

lilite.api.response('/x/web-interface/view', json => {
  if (json.code === 0) json.data.title = `${json.data.title}（${json.data.stat.view} 播放）`
})
```

### 直播网站：封面网格、翻页、原生播放器、弹幕聊天（116 以后）

```js
// ==LiLite==
// @id com.example.live
// @name 示例直播
// @description 看示例站的直播，带弹幕
// @version 1.0
// @versionCode 1
// @icon dot.radiowaves.left.and.right red
// @permission network, player
// @connect api.example.com live.example.com chat.example.com
// ==/LiLite==

const API = 'https://api.example.com'
const headers = { Referer: 'https://live.example.com/' }
const areas = [{ title: '全部', value: 0 }, { title: '游戏', value: 1 }, { title: '户外', value: 2 }]
let area = 0

const get = async (path, ttl) => (await fetch(API + path, { headers, retry: 3, ttl })).json()
const rooms = async page => (await get(`/rooms?area=${area}&page=${page}`, '20s')).list.map(r => ({
  id: r.id, title: r.title, subtitle: r.host, image: r.cover, value: r.online, badge: '直播中',
}))
// 地址会过期，每次都现取，不要缓存；有几条线路就给几条，放不了时 App 自己换下一条。
const lines = async id => (await get(`/play?room=${id}`)).urls.map((url, i) => ({ id: i, title: '线路 ' + (i + 1), url, headers }))

const room = lilite.page('直播间', async ({ params }) => {
  const list = await lines(params.id)
  return [
    { player: {
      id: 'live', type: 'live', title: params.title, cover: params.image, sticky: true, lines: list,
      onRefreshSource: async ({ line }) => (await lines(params.id))[line ?? 0],
    } },
    { id: 'head', title: params.title, subtitle: params.subtitle },
    { id: 'chat', list: [], height: 'fill', max: 300 },
  ]
}, {
  onOpen(view) {
    const player = lilite.player.get('live')
    view.socket('wss://chat.example.com/' + view.params.id, {
      json: true, heartbeat: { every: 30000, data: 'ping' },
      onMessage(m) {
        view.append('chat', [{ name: m.user, text: m.text }])
        player.danmaku.send({ text: m.text, color: m.color })
      },
    })
    view.every(5000, async () => {
      const info = await player.getInfo()
      view.update('head', { subtitle: `${info.height}P · ${Math.round(info.bitrate / 1000)} kbps` })
    })
  },
})

lilite.page('示例直播', {
  entry: 'mine', symbol: 'dot.radiowaves.left.and.right', color: 'red', into: 'rooms',
  onLoad: async (state, view) => [
    { chips: areas, value: area, sticky: true, onChange: v => { area = v; view.refresh() } },
    { id: 'rooms', grid: await rooms(1), aspectRatio: '16:9', onTap: r => room.open(r) },
  ],
  onLoadMore: ({ page }) => rooms(page),
})
```

点播同理：去掉 `type: 'live'`，字幕用 `player.setSubtitle`，整部视频的弹幕用 `player.danmaku.load([{ time, text }])`。m3u8 里有几档清晰度时，App 自己列进画质菜单。

### 直播网站：App 的直播间（116 以后）

画面、弹幕、输入栏、表情、点赞、分页、全屏、画中画都是 App 自己直播间的那一套，横过来、iPad、折叠屏也一样，插件只给数据。接上例，把 `room.open(r)` 换成 `watch(r)`：

```js
async function watch(r) {
  const info = await get('/room?id=' + r.id)
  const room = lilite.live.room({
    id: String(r.id), title: r.title, cover: r.image, area: info.area, startedAt: info.startedAt, url: 'https://live.example.com/' + r.id,
    user: { id: info.hostId, name: r.subtitle, avatar: info.avatar, note: info.fans + ' 粉丝', followed: info.followed },
    online: r.value, fans: info.top.slice(0, 3),
    player: { lines: await lines(r.id), onRefreshSource: async ({ line }) => (await lines(r.id))[line ?? 0] },
    emotes: () => get('/emotes'),                     // 点开表情时才取，可以返回 { '[笑哭]': 图片地址 }
    canSend: info.signedIn, placeholder: info.signedIn ? '发个弹幕呗～' : '登录后发弹幕',
    onInput: () => lilite.toast('先在设置里填登录信息'),   // canSend 是 false 时点输入框
    onSend: async text => { const e = await post('/say', { room: r.id, text }); if (e.error) throw new Error(e.error) },
    onFollow: on => post('/follow', { id: info.hostId, on }),
    onLike: ({ count }) => post('/like', { room: r.id, count }),   // 连点合并成一次
    tabs: [{ title: '主播', render: () => [{ text: info.about }] }, { title: '榜单', render: async () => [{ users: await get('/rank?id=' + r.id) }] }],
    menu: [{ title: '举报', symbol: 'flag', action: () => lilite.open('https://live.example.com/report/' + r.id) }],
  })
  const chat = lilite.socket('wss://chat.example.com/' + r.id, {
    json: true, heartbeat: { every: 30000, data: 'ping' },
    onMessage(m) {
      if (m.type === 'online') return room.update({ online: m.count })
      room.chat.push({ name: m.user, text: m.text, avatar: m.face, badges: m.isAdmin ? [{ text: '房管', color: 'blue' }] : [], paid: m.price && { price: m.price, currency: '$' } })
    },
  })
  room.closed.then(() => chat.close())
}
```

- `room.chat.push` 的弹幕同时从画面上飘过；进房前的记录用 `push(list, { history: true })`，不飘。一次推很多条没关系，App 会合并着画。
- 之后变了什么就 `room.update({ 只写变了的 })`；公告 `room.notice(…)`，弹幕上面放宝箱、抽奖这类小卡片用 `room.banner([…])`，播放器在 `room.player`。

### 自己排版：整页自己画（116 以后）

`{ box }` 就是 CSS 的 flex，`{ layers }` 是叠层；里面的字、图片没有卡片底色，写什么样就是什么样。下面是自己画的直播页：

```js
const page = lilite.page('直播', ({ params }, view) => [
  { box: [
    { icon: 'chevron.left', size: 18, weight: 'semibold', width: 36, height: 44, onTap: () => page.close() },
    { image: params.face, square: 34, radius: 'full' },
    { box: [{ text: params.name, size: 14, bold: true, lines: 1 }, { text: params.online + ' 人在看', size: 10, color: 'rgba(255,255,255,0.7)' }], gap: 2, flex: 1 },
    { text: '关注', size: 13, bold: true, padding: [6, 14], radius: 'full', background: { gradient: ['#ff6699', '#ff9966'], angle: 90 }, onTap: follow },
  ], direction: 'row', gap: 8, padding: [4, 12], safeArea: ['top'] },
  { player: { id: 'live', type: 'live', url: params.url } },
  { layers: [
    { chat: 'room', player: 'live', composer: { placeholder: '说点什么', onSend: send } },
    { box: [{ icon: 'gift.fill', size: 20, color: '#ffcc66' }, { text: '宝箱', size: 10 }], gap: 2, align: 'center', place: 'bottomRight', margin: { right: 12, bottom: 64 }, padding: 10, radius: 16, glass: true, onTap: openBox },
  ], flex: 1, safeArea: ['bottom'] },
], { bar: false, scroll: false, safeArea: false, dark: true, background: { gradient: ['#1b1f3b', '#0b0d1a'] } })
```

- 默认从上到下、左右拉满；`direction: 'row'` 从左到右、上下居中。`flex: 1` 占满剩下的，`{ spacer: true }` 把两边推开。图片要给 `width` / `height` / `square` 或 `ratio`。
- `scroll: false` 的页面就是一个占满屏幕的竖排盒子，要滚的那块写 `scroll: true` 和 `flex: 1`；普通页面里也能直接放 `{ box }`。
- App 自己的块也能放进盒子里，外观写在 `style` 里：`{ grid: list, style: { flex: 1 } }`。
- `bar: false` 要自己画返回键；`safeArea: false` 时给最上面那块写 `safeArea: ['top']`、最下面那块写 `safeArea: ['bottom']`，别被状态栏和横条挡住。能点的东西至少 44×44。
- 点赞数、在线人数这种常变的，给块写 `id`，用 `view.update(id, { text })` 改，不用整页重画；计时用 `{ since: 开始的时间戳 }`，自己会走。

### 做一个自己的客户端：换掉首页、视频页和任何页面（116 以后）

`lilite.ui.page(页面名, render, 选项)` 能整页换掉首页、动态、我的、搜索、视频页、番剧、直播间、刷视频、空间。数据用 `lilite.data`，现成的零件用 `lilite.kit`，返回的都是普通的块，想改哪里就改哪里：

```js
const { kit, data } = lilite, COLOR = '#00c2a8'
let feed = [], page = 1, tab = 0
const y = lilite.value('home-y', 0)                     // 跟着滚动走的数

lilite.ui.page('home', async (s, view) => {
  if (!feed.length || s.reason === 'refresh') feed = await data.popular({ page: page = 1 })
  return [
    { box: [{ text: '小站', size: 30, bold: true, color: COLOR }, { spacer: true }, { icon: 'magnifyingglass', size: 20, width: 44, height: 44, onTap: () => lilite.open({ search: '' }) }],
      direction: 'row', padding: [0, 16], safeArea: ['top'], height: y.map([0, 60], [44, 0]), opacity: y.map([0, 50], [1, 0]) },   // 往下滚就收起
    kit.tabs(['热门', '刷视频'], tab, i => { tab = i; view.refresh() }, { color: COLOR }),
    tab === 0
      ? { id: 'feed', cells: feed.map(v => kit.video(v)), columns: 2, gap: 8, waterfall: true, scroll: true, scrollY: y, flex: 1, padding: [4, 10],
          onRefresh: () => { feed = [] }, more: async () => { const next = await data.popular({ page: ++page }); feed.push(...next); return next.map(v => kit.video(v)) } }
      : { id: 'reel', pager: feed.map(v => ({ id: v.bvid, layers: [
          { player: { id: 'r-' + v.bvid, bvid: v.bvid, controls: false, mini: 'none', cover: v.cover }, width: '100%', height: '100%' },
          { box: [{ text: '@' + v.owner.name, bold: true }, { text: v.title, lines: 2 }, { seekbar: 'r-' + v.bvid, color: COLOR }], gap: 6, place: 'bottom', width: '100%', padding: 16, color: 'white' },
        ] })), direction: 'vertical', flex: 1, background: 'black' },
  ]
}, { bar: false, scroll: false })

lilite.ui.page('video', kit.videoPage({ color: COLOR, controls: kit.controls({ color: COLOR }) }), { bar: false, scroll: false, safeArea: false })
```

- 只想改一部分：`{ app: 'original' }` 是原来那页，放进盒子里，上下左右加自己的东西。App 的其它页面也能当零件：`{ app: 'comments', bvid }`、`{ app: 'space', mid }`。
- 只想改卡片的样子：`lilite.ui.cell('video', v => kit.video(v, { radius: 16 }))`，App 里所有视频列表都跟着变；`'comment'`、`'dynamic'` 同理。
- 换掉的页面出错或空着时，App 显示原来的页面；用户摇一摇手机能选「显示原来的页面」。

### 播放器控制栏全部自己画（116 以后）

`controls` 写成函数，状态一变就重画；进度条和时间用 `seekbar`、`clock`，自己会走，不用每秒重画：

```js
{ player: { id: 'p', bvid: 'BV1xx411c7mD', aspectRatio: '16:9', controls: (s, player) => !s.controls ? [] : [
  { icon: s.playing ? 'pause.fill' : 'play.fill', size: 30, color: 'white', width: 64, height: 64, place: 'center', enter: 'scale', exit: 'fade', onTap: () => player.toggle() },
  { box: [{ clock: '', show: 'both', size: 12, color: 'white' }, { seekbar: '', color: '#00c2a8', flex: 1 }, { text: s.speed + 'x', size: 13, color: 'white', padding: 8, onTap: () => player.setSpeed(s.speed >= 2 ? 1 : 2) }],
    direction: 'row', gap: 10, place: 'bottom', width: '100%', padding: [8, 12], enter: 'up', exit: 'fade' },
] } }
```

- 写 `bvid`（或 `epId`）就是 App 自己的播放内核；写 `url` 放别的网站的。App 视频页的控制栏用 `lilite.player.overlay(render, { place: 'controls' })` 换。
- 单击显示隐藏、双击、长按倍速、滑动调节还是 App 的手势；不要就写 `gestures: false`，再用 `onTap`、`onPan` 自己做。
- `mini: 'bar'`（或 `'window'`）：返回时接着在 App 的迷你条、小窗里放，点它回到这一页。也可以自己叫 `player.enterMini('window')`、`player.enterPiP()`。直播间页面 `lilite.live.room({ mini: 'bar', … })` 一样。

### 手势和动画（116 以后）

`lilite.value()` 是 App 自己在动的数，写进样式就跟着手指走，不经过插件，所以不卡：

```js
const x = lilite.value(0)
{ text: '拖我', width: 110, height: 110, radius: 28, background: 'accent', offset: { x }, rotate: x.map([-200, 200], [-20, 20]), onPan: { x, min: -160, max: 160, snap: [-160, 0, 160], onEnd: e => lilite.device.haptic('light') } }
```

- 点一下就动：`x.to(160, 'spring')`。两次重画之间的变化写 `transition: 'spring'`；出现、消失写 `enter: 'up'`、`exit: 'fade'`；一直转写 `loop: { rotate: 360, duration: 8 }`。
- 滚动联动：`cells` 和页面都能写 `scrollY: y`，再用 `y.map(…)` 让标题变小、背景变淡。
- 画图：`{ canvas: pen => {…}, width: 300, height: 160 }` 写法同网页的 canvas；图标用 `{ path: 'M12 2…', viewBox: '0 0 24 24', fill: 'accent' }`。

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
| `/x/web-interface/wbi/search/type` | `search_type: 'video'`、`keyword`、`page` | 搜索视频：`result[]`（`title` 带 `<em>`，`duration` 是 '3:45' 文字，`author`、`mid`、`play`） |
| `/x/web-interface/wbi/search/type` | `search_type: 'bili_user'`（不是 `bi_user`）、`keyword`、`page` | 搜索用户：`result[]`（`mid`、`uname`、`upic` 头像、`fans`、`videos` 投稿数、`usign`） |
| `/x/web-interface/card` | `mid` | 用户：`card.name`、`card.face`、`card.fans`、`card.sign`、`card.level_info.current_level`，`archive_count` 投稿数、`like_num` 获赞 |
| `/x/relation/stat` | `vmid` | 关注数 `following`、粉丝数 `follower` |
| `/x/relation/followings` | `vmid`、`pn`、`ps` | 关注列表：`list[]`（`mid`、`uname`、`face`） |
| `/x/space/wbi/arc/search` | `mid`、`pn`、`ps` | UP 主投稿：`list.vlist[]`（`bvid`、`title`、`pic`、`length` 是 '3:45' 文字、`play`、`created`），可直接放进 `{ videos }` |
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

插件出错时，「设置 › 插件 › 这个插件 › 日志」会显示错误和行号，用户可以点「让 AI 助手修好」直接交给 App 里的助手，或点「复制给 AI」把错误、代码和当时的数据发给你。看到 `lilite.xxx 下没有 yyy` 这样的错误，按提示里给的名字改。

- `lilite.xxx 下没有 yyy` 出现在标着「116 以后」的接口上，是轻哩版本旧，让用户先更新。
- 提示「启动时出过问题，插件先停用了」：连着两次打开 App 不到 20 秒就闪退，所有插件会先停用。在「设置 › 插件」点「重新启用插件」，再检查插件一启动就做的事。
- 换掉的页面不对劲：摇一摇手机，选「显示原来的页面」。


## API（lilite.d.ts）

```ts
// 轻哩插件 API（接口 2.0）。插件是一个 .js 文件，运行在 App 内的沙盒里（QuickJS，ES2023）。
// 没有 DOM、没有 Node、不能 import；可以直接用 fetch、WebSocket、localStorage、setTimeout、console、URL、Blob、FormData。
// 每个「注册」类函数（filter、map、button、page、menu…）都返回一个 Handle：handle.remove() 撤掉它，handle.update({ … }) 改它的标题、图标等。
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
  pinned: boolean       // 置顶评论
  goods: boolean        // 带购物/带货链接（置顶广告评论就是 pinned && goods）
  location: string      // IP 属地，不知道时为 ''
  likedByUp: boolean    // UP 主觉得很赞
  links: string[]       // 正文里的链接
  pictures: string[]    // 配图地址
  user: { mid: number; name: string; face: string; level: number; vip: boolean }  // level：账号等级 0–6，总有值；0 就是 0 级新号，不表示「不知道」
}

/** 动态。 */
interface Dynamic {
  id: string
  type: string          // 'video' | 'image' | 'text' | 'forward' | 'article' | 'live' | 'other'
  text: string          // 正文（转发时是转发语）
  pictures: string[]    // 配图地址
  liked: boolean        // 我点过赞
  url: string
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
  bvid: string
  aid: number
  cid: number
  epId: number          // 番剧、影视的单集 id（ep 号），普通视频为 0
  seasonId: number      // 番剧的季 id，普通视频为 0
  fullscreen: boolean
  mini: boolean         // 缩成了应用内小窗
  danmaku: boolean      // 弹幕开着
  muted: boolean
  ready: boolean        // 画面已经出来
  width: number; height: number   // 画面像素
  error: string         // 播放失败的原因，没有时为 ''
  controls: boolean     // 画面上的控制栏正显示着（竖屏刷视频里是没有清屏）
  holding: boolean      // 正按住画面长按倍速
  rateLocked: boolean   // 长按倍速锁定着
  heldRate: number      // 长按或锁定的倍速，没有时为 0
}

/** 注册类函数的返回值。 */
interface Handle {
  remove(): void                                   // 撤掉（按钮、菜单、过滤器…立刻消失）
  update(patch: { title?: string; symbol?: string; active?: boolean; hidden?: boolean; badge?: string }): void  // 改样子
}

/** 视频的一种写法：'BV…'、'av…'、'ep…'，或带 bvid / aid / epId（可再带 cid）的对象。 */
type VideoRef = string | { bvid?: string; aid?: number; cid?: number; epId?: number }

/** 图片、文件的来源：网址、lilite.files 里的路径，或内容本身（ArrayBuffer / Uint8Array / Blob / File）。 */
type Source = string | ArrayBuffer | Uint8Array | Blob | { url: string }

/** 一路画面或声音。url 要带 PlaySource.headers 才能下载。 */
interface Track { id: number; name: string; url: string; backup: string[]; codecs: string; bandwidth: number; width?: number; height?: number; frameRate?: string }

/** 播放地址。B站 的画面和声音是分开的两个地址；mp4 这类单文件放在 files 里。地址约两小时后失效。 */
interface PlaySource {
  bvid: string; aid: number; cid: number; epId: number
  quality: number; qualityName: string
  video: Track | null; audio: Track | null   // 正在用（或最合适）的画面和声音
  videos?: Track[]; audios?: Track[]         // 全部可选的（只有 resolve 有）
  files: string[]                            // 画面声音在一起的文件地址
  preview: boolean                           // 只有试看片段
  headers: Record<string, string>            // 请求这些地址要带的请求头
}

/** 离线缓存里的一个视频。 */
interface Cached { id: string; bvid: string; aid: number; cid: number; title: string; part: string; cover: string
  state: 'queued' | 'downloading' | 'paused' | 'done' | 'failed'; progress: number; size: number; quality: number; audioOnly: boolean; error: string; added: number }

/** 插件文件夹里的一个文件。path 可以传给 lilite.files / photos.save / player.playURL。 */
interface FileInfo { path: string; name: string; size: number; folder: boolean; modified: number; mime: string; url: string }

/** 直播间。 */
interface LiveRoom { id: number; title: string; cover: string; user: { mid: number; name: string }; online: number; watched: number; url: string }
/** 直播弹幕。 */
interface LiveMessage { text: string; time: number; user: { mid: number; name: string; medal: string }; paid: boolean; reply: string }

/** App 当前的页面。tab 是底栏栏目，depth 是往里进了几层。 */
/** 听视频里的一条。id 用来移除，current 是正在听的。 */
interface ListenTrack { id: string; bvid: string; cid: number; title: string; artist: string; cover: string; duration: number; current: boolean }
interface ListenState { track: ListenTrack; time: number; duration: number; rate: number; playing: boolean; loading: boolean; repeat: 'pause' | 'list' | 'one' | 'all' | 'shuffle' }

interface AppPage { tab: string; title: string; depth: number; sheet: boolean; fullscreen: boolean; video: Video | null }

/** App 的一个设置项。locked 的只有用户自己能改。 */
interface AppSetting { key: string; title: string; group: string; value: string; shown: string; default: string; accepts: string; locked: boolean }

/** lilite.feed.map 的返回值：改这几项（不写的不变）。也可以直接改收到的 video 对象（title/cover/badge），不用 return。 */
interface VideoPatch {
  title?: string        // 新标题
  cover?: string        // 新封面 https 地址
  badge?: string        // 卡片上的小标签（最多 12 个字），显示在推荐理由的位置，如 '已看过'、'4K'
  mark?: VideoMark      // 116 以后：卡片外面的一圈边框和角上的字
}
/** 116 以后：视频卡片的标注。true 是彩色跑马灯边框，字符串再加一个角标；要细调就写对象。 */
type VideoMark = true | string | {
  border?: boolean | Color | Color[]   // 边框颜色，几个颜色就是渐变；false 不要边框
  width?: number                       // 边框粗细，默认 2
  run?: boolean                        // 灯光沿着边框跑，默认 true；用户开了「减弱动态效果」时不动
  duration?: number                    // 跑一圈几秒，默认 3
  radius?: number                      // 圆角
  label?: string                       // 左上角的字，最多 12 个字
  labelColor?: Color                   // 角标底色，默认用边框的第一个颜色
}

/** 评论旁边的小标签：一个字符串、{ text, color }，或它们的数组（最多 4 个）。返回 null/undefined/false 就没有标签。 */
type CommentTag = string | { text: string; color?: Color }

/** 颜色：名字、'#rrggbb'、'#rrggbbaa' 或 'rgba(0,0,0,0.4)'。text、secondary、card、page、accent 跟着用户的主题和深浅色走。 */
type Color = 'blue' | 'pink' | 'red' | 'orange' | 'yellow' | 'green' | 'teal' | 'purple' | 'indigo' | 'gray' | 'white' | 'black' | 'clear' | 'text' | 'secondary' | 'accent' | 'card' | 'page' | string

/** 自己加的弹幕。time 是秒数或 '1:30' 这样的文字。 */
interface NewDanmaku {
  text: string          // 最多 100 字
  time: number | string
  color?: Color         // 默认白色；名字可以是 white/red/orange/yellow/green/cyan/blue/purple/pink/gray
  mode?: 'scroll' | 'top' | 'bottom'  // 默认滚动
  size?: number         // 12–64，标准 25
}

/** 播放时的一个片段（片头、片尾、广告、名场面…）。 */
interface Segment {
  start: number | string   // 秒数或 '1:30'
  end: number | string     // 要大于 start
  title?: string           // 显示的名字，最多 20 字，默认 '片段'
  /** 'skip' 播到这里自动跳过（默认，会提示「已跳过」并可回看）；'ask' 显示「跳过」按钮让用户点；'mark' 只在进度条上标出来。 */
  action?: 'skip' | 'ask' | 'mark'
}

/** 播放器按钮的位置。 */
type ButtonPlace = 'inlineTop' | 'inlineBottom' | 'tallTop' | 'tallLeft' | 'wideTop' | 'wideLeft' | 'story'

/** 页面的入口。 */
type Entry = 'mine' | 'settings' | 'home' | 'tab'

/** App 页面里能隐藏、替换、插入的位置。 */
type SlotName =
  | 'home.search' | 'home.channels' | 'home.top'                                 // 首页：搜索栏、频道标签、推荐列表上方
  | 'dynamics.top' | 'dynamics.creators'                                         // 动态：列表上方、最近更新的 UP 主
  | 'mine.top' | 'mine.header' | 'mine.agent' | 'mine.shelves' | 'mine.links' | 'mine.bottom'  // 我的：顶部、账号卡片、AI 助手、历史收藏栏目、功能入口、底部
  | 'video.top' | 'video.creator' | 'video.title' | 'video.description' | 'video.tags' | 'video.actions'  // 视频页：简介顶部、UP 主、标题、简介、标签、点赞投币收藏
  | 'video.season' | 'video.parts' | 'video.related' | 'video.comments.top' | 'video.danmakuBar'  // 视频页：合集、分P、相关推荐、评论上方、弹幕输入栏
  | 'player.end'                                                                 // 播完页
  | 'live.header' | 'live.chat.top' | 'live.footer'                              // 直播间：主播栏、弹幕上方、底部输入栏
  | 'space.header' | 'space.top'                                                 // 空间：资料卡、内容上方
  | 'search.top' | 'search.history' | 'search.hot'                               // 搜索：顶部、搜索历史、热搜
  | `${PageName}.top` | `${PageName}.bottom`                                      // 下面每个页面的标题栏下面、底部（固定住，不随列表滚动）

/**
 * 能加按钮（ui.button）、能整页换掉（ui.page）的 App 页面，和函数收到的东西：history 历史记录、favorites 我的收藏、favorite 一个收藏夹（{ id, title }）、later 稍后再看、
 * downloads 离线缓存、subscriptions 我的订阅、bangumi 追番追剧、ranking 排行榜、liveHome 直播首页、inbox 消息、chat 私信对话（{ mid, name, face }）、
 * season 番剧详情（{ seasonId, title }）、article 专栏（{ id, opus }）、dynamic 动态详情（{ id }）、topic 话题（{ id, name }）、searchResults 搜索（{ query }）、listen 听视频、
 * myReplies 我的评论、toyHome Toy、settings 设置。
 */
/** 116 以后能整页换掉的主要页面：home 首页、dynamics 动态、mine 我的、search 搜索（{ query }）、video 视频页（{ bvid, aid, cid }）、episode 番剧播放页（{ epId, seasonId }）、live 直播间（{ roomId }）、
 * story 竖屏刷视频（{ bvid }）、space 空间（{ mid, name }）、relations 关注和粉丝（{ mid }）。摇一摇手机、或长按底栏，能选「显示原来的页面」。 */
type WholePage = 'home' | 'dynamics' | 'mine' | 'search' | 'video' | 'episode' | 'live' | 'story' | 'space' | 'relations'
type PageName = 'history' | 'favorites' | 'favorite' | 'later' | 'downloads' | 'subscriptions' | 'bangumi' | 'ranking' | 'liveHome' | 'inbox' | 'chat' | 'season'
  | 'article' | 'dynamic' | 'topic' | 'searchResults' | 'listen' | 'myReplies' | 'toyHome' | 'settings'

/** 正在运行的 toy（B 站网页小游戏）。modded：这一局改过，成绩不会上传。 */
interface ToyState { slug: string; title: string; url: string; ready: boolean; speed: number; modded: boolean }
interface ToyItem { slug: string; title: string; cover: string; author: string; mid: number; plays: number; url: string }
interface ToyHits { total: number; items: { id: number; name: string; value: number; locked: boolean; rule: string }[] }

/** 振动的种类，和轻哩自己振动的场合（见 device.haptics）。 */
type Haptic = 'light' | 'medium' | 'heavy' | 'soft' | 'rigid' | 'selection' | 'success' | 'warning' | 'error'
type HapticPlace = 'hold' | 'holdRate' | 'jump' | 'chapter' | 'level' | 'fullscreen' | 'like' | 'tab'

/** 播放画面在哪里：inline 页面里的播放器，fullscreen 全屏，story 竖屏刷视频，live 直播间，mini 应用内小窗。 */
type PlayerScene = 'inline' | 'fullscreen' | 'story' | 'live' | 'mini'
/**
 * 画面上的每一样东西（见 player.look）。
 * 提示：cards 互动卡片（投票、关注、预约…），holdSpeed 长按倍速的提示，lockedSpeed 倍速已锁定的提示和底部「拖到此处锁定」，seek 滑动进度的时间提示，
 * level 亮度、音量，preview 拖进度时的预览图，skip 空降助手的提示和跳过按钮，offer 接着看、选集这类提示，buffering 缓冲转圈，paused 竖屏的暂停图标，gif 录 GIF 的条。
 * 视频自己的文字：danmaku 弹幕，captions 字幕，superChat 直播醒目留言。
 * 控制栏：topBar 顶栏（statusRow 时间电量、title 标题单独管），bottomBar 底栏（progress 进度条单独管），centerKeys 画面中间的播放键，
 * progressLine 控制栏收起后底边的细进度条，lockKey 锁屏键，zoomKey 还原缩放键，rotateKey 转屏键，shade 控制栏后面的暗影。
 * 竖屏刷视频：storyTop 顶栏，storyAuthor 头像和昵称，storyTitle 标题，storySearch 猜你想搜，storyRail 右侧点赞评论那一列，storyBar 进度条，storyKeys 底部的键。
 * 直播间：liveTop 顶栏和主播，liveChat 聊天，liveBar 底部输入栏。小窗：miniKeys 小窗的键。
 */
type PlayerPart = 'cards' | 'holdSpeed' | 'lockedSpeed' | 'seek' | 'level' | 'preview' | 'skip' | 'offer' | 'buffering' | 'paused' | 'gif'
  | 'danmaku' | 'captions' | 'superChat' | 'topBar' | 'statusRow' | 'title' | 'bottomBar' | 'progress' | 'centerKeys' | 'progressLine'
  | 'lockKey' | 'zoomKey' | 'rotateKey' | 'shade' | 'storyTop' | 'storyAuthor' | 'storyTitle' | 'storySearch' | 'storyRail' | 'storyBar' | 'storyKeys'
  | 'liveTop' | 'liveChat' | 'liveBar' | 'miniKeys'
/**
 * 一样东西的样子：数字是不透明度（0–1），false 不显示，true 照旧，或写成对象。
 * background 是底板自己的不透明度（字还是清楚的），只对有底板的有用：cards、holdSpeed、lockedSpeed、seek、level、skip、lockKey、zoomKey。
 * x、y 是挪多少点（右、下为正），scale 是大小；danmaku、shade 只认不透明度。
 */
type PartLook = number | boolean | { opacity?: number; background?: number; scale?: number; x?: number; y?: number; hidden?: boolean }
/** 画面上的手势（见 player.gestures）。没写的照旧，跟着 App 的设置走。 */
interface TouchRules {
  hold?: 'speed' | 'seek' | 'none'       // 按住不放：倍速（默认）、直接左右滑调进度（不加速）、什么都不做
  holdDelay?: number                     // 按多久算长按，0.1–2 秒，默认 0.25
  holdSeekAfter?: number | false         // 长按倍速时横着滑过多少点改成调进度，默认 50；false 不改
  seekSpan?: 'video' | number            // 滑过整个画面宽走多远：整个视频，或多少秒
  slide?: 'seek' | 'none'                // 左右滑：调进度，或什么都不做（竖屏刷视频里 'seek' 是整个画面都能滑，'none' 是只能拖进度条）
  left?: 'brightness' | 'volume' | 'fullscreen' | 'none'     // 在画面左、中、右上下滑；只对 inline、fullscreen、live 有用
  middle?: 'brightness' | 'volume' | 'fullscreen' | 'none'
  right?: 'brightness' | 'volume' | 'fullscreen' | 'none'
  pinch?: boolean                        // false：双指缩放不起作用
  clear?: boolean                        // false：直播间右滑不清屏
  rooms?: boolean                        // false：直播间上下滑不换房间
}

/** feed.filter 生效的位置。 */
type FeedPlace = 'recommend' | 'popular' | 'following' | 'related' | 'ranking' | 'search' | 'portrait'

/**
 * 页面、面板、视频页区块里的一项。函数返回这样的数组，App 用自己的卡片样式画出来，从上到下排列：
 * 挨着的「行」类（title 行、toggle、select、slider、input）自动合进一张圆角卡片，用分隔线隔开；其余各占一块。
 * 函数（action / onChange / onSubmit / onMessage）可以直接写在里面；执行完后页面会自动重新调用 render 刷新。
 * 数组里的 null / false / 嵌套数组会被忽略或展开，所以可以写 cond && {...}、...list.map(...)。
 * symbol 是 SF Symbols 图标名（如 'star.fill'、'chart.bar.fill'、'flame.fill'）。
 */
type Block =
  | { header: string; note?: string }                                         // 分组标题（卡片上方的小字），note 是这组下面的说明
  | { title: string; subtitle?: string; value?: string; symbol?: string; color?: Color; image?: string; avatar?: string
      badge?: string; url?: string; action?: () => any
      menu?: { title: string; action: () => any; symbol?: string; color?: Color; destructive?: boolean }[] }  // 一行。image 方形缩略图，avatar 圆头像；badge 右侧小胶囊，跟 color 走，默认红；有 url/action 可点；menu 是长按菜单
  | { text: string }                                                          // 一段文字（独立卡片），支持 **粗体**、[链接](https://…)
  | { markdown: string }                                                      // 完整 Markdown：标题、列表、表格、代码块、引用
  | { image: string; ratio?: number | string; action?: () => any }            // 大图，ratio = 宽/高（也可写 '16:9'），默认 16/9
  | { toggle: string; value: boolean; subtitle?: string; onChange: (on: boolean) => any }        // 开关
  | { button: string; action: () => any; primary?: boolean; destructive?: boolean; symbol?: string }  // 胶囊按钮；primary 是主色实心
  | { buttons: { title: string; action: () => any; primary?: boolean; destructive?: boolean; symbol?: string }[] }  // 一排按钮（最多 4 个）
  | { input: string; value?: string; placeholder?: string; multiline?: boolean; onSubmit: (text: string) => any }  // 输入框，input 是右边按钮的字
  | { select: string; options: (string | number | { title: string; value: string | number })[]; value?: string | number; onChange: (value: any) => any; symbol?: string }  // 下拉选择
  | { segments: (string | { title: string; value: string | number })[]; value?: string | number; onChange: (value: any) => any }  // 一排可选的胶囊（像分段控件）
  | { slider: string; min: number; max: number; step?: number; value: number; unit?: string; onChange: (value: number) => any }  // 滑块，松手时调用
  | { progress: number; title?: string; note?: string }                       // 进度条，0–1（或 0–100）
  | { stats: { title: string; value: string | number; symbol?: string; color?: Color; note?: string }[] }  // 数据卡片网格（大数字），适合仪表盘
  | { chart: 'bar' | 'line' | 'area' | 'pie' | 'donut'; data: ({ label: string; value: number; series?: string } | number)[]; title?: string; unit?: string; color?: Color }  // 图表；series 不同的点画成多条线/多组柱
  | { tags: string[]; onTap?: (tag: string) => any }                          // 一组标签胶囊，可点
  | { video: Video | object }                                                 // 一行视频（封面、标题、UP 主），点开播放
  | { videos: (Video | object)[]; style?: 'rows' | 'cards' }                  // 多个视频；'cards' 是首页那样的双列大卡片
  | { users: { mid: number; name: string; face?: string; subtitle?: string }[] }  // 用户列表（圆头像），点开空间
  | { html: string; id?: string; height?: Height; aspectRatio?: number | string; minHeight?: number; maxHeight?: number; onMessage?: (data: any) => any }  // 一块网页（见下）
  | { web: string; id?: string; headers?: Record<string, string>; userAgent?: string; height?: Height; aspectRatio?: number | string; minHeight?: number; maxHeight?: number; onMessage?: (data: any) => any }  // 直接打开一个网址，域名要写在 @connect
  | { code: string }                                                          // 等宽代码块，带复制按钮
  | { empty: string; symbol?: string }                                        // 空状态：大图标 + 一句话
  // 以下 116 以后才有，用 lilite.has('player.open') 判断。
  | { player: PlayerOptions & { aspectRatio?: number | string; height?: Height } }  // 原生播放器，放在页面里（见 PlayerOptions）
  | { grid: GridItem[]; columns?: number; aspectRatio?: number | string; round?: boolean; lines?: number; onTap?: (item: any) => any }  // 封面网格。不写 columns 按屏幕宽度自动排；round 圆形图；onTap 收到你写的那一项
  | { chips: (string | { title: string; value: string | number })[]; value?: any; multiple?: boolean; wrap?: boolean; sticky?: boolean; onChange: (value: any) => any }  // 一排可横滑的筛选标签；multiple 多选，value 是数组；wrap 换行排
  | { tabs: (string | { title: string; value?: string | number; content?: Block[] })[]; value?: string | number; sticky?: boolean; scrollable?: boolean; onChange?: (value: any) => any }  // 标签页。写了 content 就直接在本机切换，不重画页面
  | { list: (string | ChatLine | Block)[]; id?: string; height?: Height; follow?: boolean; max?: number; spacing?: number }  // 自己滚动的列表，适合聊天、日志：新的在底下自动跟随，往回翻时不打扰；max 最多留几条
  | { columns: Block[][]; minWidth?: number }                                 // 左右分栏；放不下（每栏不足 minWidth，默认 300）就上下排
  | { comments: string | number | { oid: number; type: number }; height?: Height }  // App 自己的评论区：BV 号、av 号，或别的评论区
  | { toolbar: { title: string; symbol?: string; action: () => any }[] }      // 页面右上角的按钮
  | { loading: string | true }                                                // 转圈，可带一句话
  | { space: number }                                                         // 空出多少点
  | { more: () => Promise<Block[] | { items: any[]; more: boolean }>; into?: string; text?: string }  // 滚到这里时自动取下一页；into 是要接到哪个块后面（grid、list 的 id）
  // 以下 116 以后才有，用 lilite.has('live.room') 判断。自己排版：盒子里的东西没有卡片底色，长什么样全由你写。
  | BoxBlock
  | (Style & Touch & { layers: (Block | string)[] })                          // 叠在一起的几层，先写的在下面；每层默认铺满，写 place 就按自己的大小放在那个角落
  | (Style & Touch & { spans: (string | (TextStyle & { text?: string; symbol?: string; url?: string }))[]; selectable?: boolean })  // 一段文字里混着不同的颜色、字号、图标、链接
  | (Style & Touch & ({ since: number } | { until: number }))                 // 自己走的计时：从那一刻起多久，或还剩多久（毫秒时间戳）
  | (Style & Touch & { icon: string })                                        // 一个 SF Symbols 图标，size、color 随你
  | (Style & Touch & { live: LiveValue; format?: 'clock' | 'percent' | 'count'; digits?: number; prefix?: string; suffix?: string })  // 跟着 lilite.value 走的数字
  | (Style & Touch & { path: string; viewBox?: string; fill?: Ground; stroke?: Color; strokeWidth?: number; trim?: number | LiveValue | [number, number]; dash?: number[]; lineCap?: 'round' | 'butt' })  // 矢量图，path 是 SVG 的 d；trim 只画到哪，可以动
  | (Style & Touch & { canvas: (pen: Pen, size: { width: number; height: number }) => void; drawWidth?: number; drawHeight?: number })  // 画布，写法同网页的 canvas
  | (Style & { cells: (Block | string)[]; columns?: number; minColumnWidth?: number; gap?: number; lineGap?: number; waterfall?: boolean; direction?: 'horizontal'; scroll?: boolean; follow?: boolean
      scrollY?: LiveValue; onScroll?: (y: number) => any; onRefresh?: () => any; more?: () => Promise<any[] | null> })  // 长列表、网格、瀑布流，每格自己画，几千条也不卡；格子写 sticky: true 就停在顶上；more 返回后面几格，空的就是到底
  | (Style & { pager: (Block | string)[]; direction?: 'horizontal' | 'vertical'; index?: number; gap?: number; scroll?: boolean; position?: LiveValue; onChange?: (index: number) => any; more?: () => Promise<any[] | null> })  // 一次翻一整页；vertical 就是竖着刷的视频，只有当前这页的播放器在放
  | (Style & { seekbar: string; trackColor?: Color; bufferColor?: Color; thickness?: number; knob?: number | false; onStart?: (t: number) => any; onChange?: (t: number) => any; onEnd?: (t: number) => any })  // 进度条，值是播放器的 id；写在 controls 里时用 ''
  | (Style & { clock: string; show?: 'position' | 'duration' | 'remaining' | 'both' })  // 播放器的时间，自己会走
  | (Style & { app: AppPart; bar?: boolean; [option: string]: any })          // App 自己的页面当零件，例如 { app: 'comments', bvid }；整页被换掉时 { app: 'original' } 是原来那页
  | (Style & { field: string; value?: string; secure?: boolean; multiline?: boolean; focus?: boolean; clearOnSubmit?: boolean
      keyboard?: 'number' | 'decimal' | 'url' | 'email'; returnKey?: 'search' | 'send' | 'go' | 'next' | 'done'; onChange?: (text: string) => any; onSubmit?: (text: string) => any })  // 裸输入框，field 是占位的字
  | (Style & { spacer: true | number })                                       // 把两边的东西推开
  | (Style & { chat: string; empty?: string; bubbles?: boolean; height?: Height; player?: string; composer?: Composer; onTap?: (message: any, part: 'text' | 'user' | 'reply') => any })  // App 直播间那样的弹幕列表，chat 是它的 id，用 lilite.live.chat(id) 往里加；player 是同时飘过弹幕的播放器 id
  | { composer: Composer }                                                    // 直播间底下的输入栏，单独用
  | { page: PageLook }                                                        // 这个页面本身长什么样，和 lilite.page 的选项一样，可以随时换

/**
 * 一个盒子，里面的东西怎么排和 CSS 的 flex 一样。默认从上到下、左右拉满；direction: 'row' 从左到右、上下居中。
 * @example { box: [{ image: face, square: 36, radius: 'full' }, { box: [{ text: name, size: 15, bold: true }, { text: '1.2 万人在看', size: 11, color: 'secondary' }], flex: 1 }, { text: '关注', padding: [6, 14], background: 'accent', color: 'white', radius: 'full', onTap: follow }], direction: 'row', gap: 10, padding: 12 }
 */
type BoxBlock = Style & Touch & { box: (Block | string)[]; direction?: 'column' | 'row' | 'wrap' | 'layers'; gap?: number; lineGap?: number
  align?: 'start' | 'center' | 'end' | 'stretch' | 'baseline'; justify?: 'start' | 'center' | 'end' | 'between' | 'around' | 'evenly'
  scroll?: boolean | 'horizontal' | 'vertical' | 'both'; paging?: boolean; follow?: boolean }  // follow：有新内容时停在最后
/** App 的页面，后面是它要的字段：video(bvid)、story(bvid)、episode(epId)、season(seasonId)、space(mid)、live(roomId)、dynamic(id)、article(id)、topic(id)、favorite(id)、fans(mid)、follows(mid)、search(keyword)、comments(bvid 或 oid、type)、music(id)、toy(slug)、url(url)。 */
type AppPart = 'original' | 'video' | 'story' | 'episode' | 'season' | 'space' | 'live' | 'dynamic' | 'article' | 'topic' | 'favorite' | 'fans' | 'follows' | 'search' | 'comments' | 'music' | 'toy' | 'url'
/** 画布的笔，名字和网页的 CanvasRenderingContext2D 一样；另有 path(d) 画 SVG 路径、blur(n)、shadow(半径, x, y, 颜色)。颜色也能写 'text'、'accent'。 */
type Pen = any
type Size = number | string   // 点数，或 '50%'
type Sides = number | [number, number] | [number, number, number, number] | { top?: number; left?: number; bottom?: number; right?: number }  // 数组的顺序和 CSS 一样：上下、左右；上、右、下、左
type Ground = Color | { gradient: Color[]; angle?: number } | { image: string; blur?: number; dim?: number } | Ground[]  // 纯色、渐变（180 是从上到下）、图片，或几样叠着
/** 文字的样子。写在盒子上时，里面的字都跟着它。 */
interface TextStyle { color?: Color; size?: number; weight?: 'light' | 'regular' | 'medium' | 'semibold' | 'bold' | 'heavy' | number; bold?: boolean; italic?: boolean; underline?: boolean; strike?: boolean
  font?: 'rounded' | 'mono' | 'serif'; digits?: boolean; textAlign?: 'left' | 'center' | 'right'; lines?: number; lineSpacing?: number; letterSpacing?: number; minScale?: number; textShadow?: boolean }
/** 样子和位置。盒子、文字、图片、图标上直接写；App 自己的块（title 行、grid、player…）写在 style 里，例如 { title: '设置', style: { background: '#222' } }，给了 style 就没有卡片底色。 */
interface Style extends TextStyle { style?: Style
  width?: Size; height?: any; square?: number; minWidth?: Size; maxWidth?: Size; minHeight?: Size; maxHeight?: Size; ratio?: number | string   // ratio = 宽/高
  flex?: number; grow?: number; shrink?: number; alignSelf?: 'start' | 'center' | 'end' | 'stretch'   // flex: 1 占满剩下的
  padding?: Sides; paddingHorizontal?: number; paddingVertical?: number; margin?: Sides
  place?: 'topLeft' | 'top' | 'topRight' | 'left' | 'center' | 'right' | 'bottomLeft' | 'bottom' | 'bottomRight'   // 在 layers 里放哪
  position?: 'absolute'; top?: Size; left?: Size; bottom?: Size; right?: Size; zIndex?: number   // 不占位置，离边多远
  background?: Ground; glass?: boolean | Color; radius?: number | 'full' | [number, number, number, number]
  border?: Color | { color?: Color; width?: number }; shadow?: boolean | { color?: Color; radius?: number; x?: number; y?: number }
  opacity?: number; rotate?: number; scale?: number; blur?: number; offset?: [number, number]; clip?: boolean; hidden?: boolean; touch?: boolean   // touch: false 点不到
  fit?: 'cover' | 'contain'   // 图片：裁满，还是整张放进去
  safeArea?: boolean | ('top' | 'bottom' | 'left' | 'right')[]   // 页面写了 safeArea: false 时，让开状态栏、底部横条
  // 动画。opacity、scale、scaleX、scaleY、rotate、rotateX、rotateY、blur、offset 的 x 和 y、width、height、top、left、bottom、right 都能写 LiveValue，跟着手指、滚动走，不重画页面。
  transition?: Motion; enter?: Passage | Passage[]; exit?: Passage | Passage[]   // transition：重画后从旧样子过渡到新样子；enter、exit：出现和消失
  loop?: { rotate?: number; scale?: number; opacity?: number; x?: number; y?: number; duration?: number; reverse?: boolean; on?: boolean } }   // 一直重复，on: false 停在原处
type Passage = 'fade' | 'scale' | 'pop' | 'up' | 'down' | 'left' | 'right' | 'rise' | 'blur' | 'none'
type Motion = 'spring' | 'bouncy' | 'ease' | 'easeIn' | 'easeOut' | 'linear' | 'none' | number | { type?: string; duration?: number; bounce?: number; delay?: number; repeat?: number | true; reverse?: boolean }
interface Touch { onTap?: () => any; onDoubleTap?: (at: { x: number; y: number }) => any; onLongPress?: () => any; url?: string
  onSwipe?: (way: 'left' | 'right' | 'up' | 'down') => any
  /** 拖动：x、y 是跟着手指走的 LiveValue；min、max 是范围，过了会有阻力；snap 是松手后停在哪几处。 */
  onPan?: { x?: LiveValue; y?: LiveValue; min?: number; max?: number; minX?: number; maxX?: number; minY?: number; maxY?: number; snap?: number[]; snapX?: number[]; snapY?: number[]; rubber?: boolean
    onStart?: (at: any) => any; onMove?: (at: any) => any; onEnd?: (at: { x: number; y: number; velocityX: number; velocityY: number; direction: string; valueX?: number; valueY?: number }) => any } | ((at: any) => any)
  onPinch?: { value?: LiveValue; min?: number; max?: number; back?: boolean; onMove?: (at: any) => any; onEnd?: (at: { scale: number }) => any } | ((at: { scale: number }) => any)
  onRotate?: { value?: LiveValue; back?: boolean; onMove?: (at: any) => any; onEnd?: (at: { angle: number }) => any } | ((at: { angle: number }) => any) }
/** lilite.value(0)：App 自己在动的数。直接写进样式里，手指、滚动、动画改它时画面跟着变，不用重画页面。 */
interface LiveValue { readonly value: number
  set(next: number): LiveValue
  to(next: number, motion?: Motion): LiveValue
  /** 按一段算成另一段。 @example opacity: y.map([0, 200], [1, 0]) */
  map(from: number[], to: number[], options?: { extend?: boolean }): LiveValue
  onChange(fn: (now: number) => any): Handle
  remove(): void }

/** 直播间的输入栏。没写 onSend 时只显示 placeholder，点一下叫 onTap（例如去登录）。写了 onLike、onDanmaku 才有点赞、弹幕开关。 */
interface Composer { placeholder?: string; onSend?: (text: string, detail: { emote?: { id: string; text: string; url: string } }) => any; onLike?: (count: number) => any; onDanmaku?: (on: boolean) => any; onTap?: () => any
  danmaku?: boolean; emotes?: Emotes | (() => Promise<Emotes>); menu?: MenuKey[] }
interface MenuKey { title: string; action: () => any; symbol?: string; destructive?: boolean }
/** 表情：{ '[笑哭]': 图片地址 }，或几组。sticker 组里的点一下就发出去，别的插进正在写的字里。 */
type Emotes = Record<string, string> | { title: string; sticker?: boolean; cover?: string; items: { text: string; url: string; id?: string; width?: number; height?: number; locked?: boolean }[] }[]

/** 整个页面的样子。bar: false 没有导航栏（自己画返回键，点了 page.close()）；scroll: false 整页不滚，像一个占满屏幕的竖排盒子；safeArea: false 画到状态栏底下。 */
interface PageLook { scrollY?: LiveValue; bar?: boolean; scroll?: boolean; safeArea?: boolean; statusBar?: 'light' | 'hidden'; dark?: boolean; background?: Ground; padding?: Sides; spacing?: number }

/** 直播间里的一条。name、color 写在最前面；paid 是付费留言（醒目留言的样子）。danmaku: false 不从画面上飘过。 */
interface LiveLine { text?: string; name?: string; id?: string | number; avatar?: string; nameColor?: Color; textColor?: Color; background?: Color; highlight?: boolean; mine?: boolean; reply?: string
  badges?: (string | { text: string; color?: Color } | { image: string; ratio?: number | string })[]; medal?: string | { name: string; level?: number }
  emotes?: Record<string, string>; sticker?: string | { url: string; ratio?: number | string }; paid?: number | { price: number; currency?: string; label?: string; color?: Color }
  danmaku?: boolean | { text?: string; color?: Color; mode?: 'scroll' | 'top' | 'bottom' } }
/** 一个弹幕列表。同一个 id 在哪都是同一个。 */
interface LiveChat { readonly id: string
  /** 加在最后；history: true 是进来之前的，不从画面上飘过。 @example chat.push({ name: '小明', text: '来了[笑哭]', badges: ['房管'] }) */
  push(messages: string | LiveLine | (string | LiveLine)[], options?: { history?: boolean }): void
  set(messages: (string | LiveLine)[]): void
  remove(ids: string | number | (string | number)[]): void
  clear(): void
  /** 文字里的 [笑哭] 换成图片。 */
  emotes(map: Record<string, string | { url: string; ratio?: number | string }>): void }

interface LiveRoomOptions {
  id?: string                       // 同一个 id 再开一次就是更新它
  title?: string; cover?: string; area?: string; facts?: string[]; startedAt?: number | Date   // facts 是标题下面的小胶囊
  user?: { id?: string | number; name: string; avatar?: string; note?: string; followed?: boolean }
  online?: string | number; fans?: (string | { name?: string; avatar: string })[]   // 右上角的人数和前三名
  player?: PlayerOptions            // 画面。竖着的直播自动铺满屏幕
  mini?: boolean | 'bar' | 'window' | 'none'   // 返回时接着在迷你条或小窗里放，同 PlayerOptions
  messages?: (string | LiveLine)[]; empty?: string; showChat?: boolean; notice?: string; banner?: Block[]   // notice 是弹幕上面的公告，banner 是那里的几个块
  tabs?: ({ title: string; render?: (state: PageState, view: PageView) => Block[] | Promise<Block[]>; content?: Block[] } & PageOptions)[]   // 互动旁边的分页
  menu?: MenuKey[]; url?: string    // 「更多」里的几项；url 是分享用的链接
  placeholder?: string; canSend?: boolean; canLike?: boolean; emotes?: Emotes | (() => Promise<Emotes>); likeImages?: string[]; danmaku?: boolean   // canSend: false 时点输入框叫 onInput
  /** 发一条。返回 false 或抛错就是没发出去，抛的那句话给用户看。 */
  onSend?(text: string, detail: { emote?: { id: string; text: string; url: string } }): any
  onFollow?(follow: boolean): any   // 返回 false 就不变
  onLike?(detail: { count: number }): any
  onUser?(): any; onFans?(): any; onInput?(): any
  onMessage?(detail: { message: LiveLine; part: 'text' | 'user' | 'reply' }): any
  onTab?(detail: { index: number; title: string }): any
  onDanmaku?(detail: { on: boolean }): any
  onClose?(): any
}
interface LiveRoomHandle { readonly id: string; readonly player: OwnPlayer; readonly chat: LiveChat; readonly closed: Promise<void>
  update(change: LiveRoomOptions): void
  notice(text: string | null): void
  banner(blocks: Block[] | null): void
  mini(way?: 'window' | 'bar'): void   // 现在就缩成小窗或迷你条
  focus(): void                     // 弹出键盘
  selectTab(index: number): void
  on(event: 'like' | 'user' | 'fans' | 'message' | 'danmaku' | 'input' | 'tab' | 'close', fn: (detail: any) => any): Handle
  close(): void }

/** 每个块都可以加：id（之后用 page.update(id, …) 改它）、sticky: true（固定在页面顶上，不随页面滚动；适合播放器、chips、tabs）。 */
type Height = number | 'auto' | 'fill'  // 'fill' 占满页面剩下的高度，旋转、分屏、转全屏都会跟着变
interface GridItem { id?: string | number; title?: string; subtitle?: string; image?: string; avatar?: string; badge?: string; value?: string; note?: string; color?: Color; url?: string; action?: () => any; [key: string]: any }
interface ChatLine { text: string; name?: string; color?: Color; badge?: string; avatar?: string; action?: () => any }

/** 改已经画在屏幕上的块，不重画整页：视频不断、网页不重载、滚动位置不变。id 是你在块里写的 id。 */
interface BlockEditor {
  /** 改一个块的几个字段。 @example page.update('head', { subtitle: '在线 1.2 万' }) */
  update(id: string, change: Record<string, any>): void
  /** 接在后面：给 grid、list、videos 等写它的 id 和新的几项；不写 id 就是接在页面最后。 @example page.append('chat', [{ name: '小明', text: '你好' }]) */
  append(id: string, items: any): void
  append(blocks: Block | Block[]): void
  prepend(id: string, items: any): void
  prepend(blocks: Block | Block[]): void
  replace(id: string, blocks: Block | Block[]): void
  insertBefore(id: string, blocks: Block | Block[]): void
  insertAfter(id: string, blocks: Block | Block[]): void
  remove(id: string): void
  scrollTo(id: string): void
}

/** 页面现在的大小，单位是点。 */
interface Layout { width: number; height: number; availableWidth: number; availableHeight: number; safeAreaTop: number; safeAreaBottom: number
  safeArea: { top: number; bottom: number; left: number; right: number }; orientation: 'portrait' | 'landscape'; landscape: boolean; compact: boolean }

/** 屏幕上的一个页面。每打开一次就有一个，关掉后它名下的计时器、请求、连接自动停掉。 */
interface PageView extends BlockEditor {
  readonly id: string
  readonly layout: Layout
  /** page.open(params) 传进来的东西。 */
  readonly params: any
  readonly visible: boolean
  readonly closed: boolean
  /** 页面关掉时会中止，可以交给 fetch。 */
  readonly signal: AbortSignal
  /** 每隔多少毫秒做一次，等上一次做完才算下一次；页面看不见时暂停（always: true 不暂停），关掉就停。 */
  every(ms: number, run: (view: PageView) => any, options?: { immediate?: boolean; always?: boolean }): Handle
  after(ms: number, run: (view: PageView) => any): Handle
  /** 页面关掉就取消的请求和连接。 */
  fetch: typeof fetch
  socket: typeof lilite.socket
  /** 交给页面管的东西（播放器、Handle、函数…）：页面关掉时替你 destroy / close / remove。 */
  own<T>(thing: T): T
  refresh(): void
  close(): void
}

/** 页面、面板通用的选项。回调都收到 (view, layout)。 */
interface PageOptions extends PageLook {
  /** 打开时一次，适合开始连接、计时。 */
  onOpen?(view: PageView, layout: Layout): any
  /** 每次看得见、看不见（推进下一页、切栏目、退到后台也算）。 */
  onAppear?(view: PageView, layout: Layout): any
  onDisappear?(view: PageView, layout: Layout): any
  /** 旋转、分屏、展开折叠后大小变了。 */
  onResize?(view: PageView, layout: Layout): any
  /** 真的关掉了。onDispose 是同一个意思，在 onClose 之后。 */
  onClose?(view: PageView, layout: Layout): any
  onDispose?(view: PageView, layout: Layout): any
  /**
   * 分页列表：写了 onLoad 就不用 render。第一页由 onLoad 返回完整的页面；滚到底自动叫 onLoadMore（page 从 2 开始），返回下一页的几项，
   * 返回 null 或空数组就到底了；into 是接到哪个块（grid、list、videos 的 id）后面；onRefresh 是下拉刷新前先做的事。
   */
  onLoad?(state: PageState, view: PageView): Block[] | Promise<Block[]>
  onLoadMore?(state: PageState & { page: number }, view: PageView): any
  onRefresh?(state: PageState, view: PageView): any
  into?: string
}
/** render 收到的第一个参数。reason：'open' 第一次、'return' 从下一页回来、'refresh' 下拉、'action' 按了页面里的按钮、'search' 搜索。 */
interface PageState { query: string; params: any; reason: string; page: number; view: PageView }

/** 播放器从哪里放。url 支持 HTTP-FLV、HLS（m3u8）、MP4、MKV、TS 等；path 是插件文件夹里的文件。域名要写在 @connect。 */
interface PlayerSource {
  url?: string
  path?: string
  headers?: Record<string, string>   // Referer、User-Agent、Cookie 都可以
  audio?: string                     // 声音是另一路时写它的地址（DASH 的音视频分开）
  start?: number | string            // 从第几秒开始
}
interface PlayerOptions extends PlayerSource {
  id?: string                        // 之后用 lilite.player.get(id) 找到它
  // 116 以后：不写 url，写 B站 的视频或番剧，就是 App 自己的播放内核，画质、弹幕、字幕、续播、记录都有。
  bvid?: string; aid?: number; cid?: number; page?: number; epId?: number
  type?: 'live' | 'video'            // 直播：没有进度条，断了自动重连，退后台回来接着最新的
  title?: string; artist?: string; cover?: string
  autoplay?: boolean; muted?: boolean; volume?: number; speed?: number
  controls?: boolean | ((state: OwnPlayerState, player: OwnPlayer) => Block[])   // false：只要画面；116 以后可以写函数，控制栏全部自己画（现成的有 lilite.kit.controls）
  gestures?: boolean                 // false：不要 App 的双击、长按倍速、滑动调节
  mini?: boolean | 'bar' | 'window' | 'none'   // 116 以后：返回时接着在 App 的迷你条（bar）或小窗（window）里放，点它回到这一页、带着原来的参数；不写跟着用户的设置
  pip?: boolean; fullscreen?: boolean  // false：不给画中画、全屏按钮
  hdr?: boolean
  qualities?: PlayerChoice[]; quality?: string   // 控制栏里的画质；选中后放它的 url，没写 url 就问 onSelectQuality
  lines?: PlayerChoice[]; line?: string          // 线路，同上；这一条放不了会自动换下一条
  danmaku?: boolean | DanmakuLook
  onRefreshSource?: (info: { reason: string; url: string; quality: string | null; line: string | null }) => PlayerSource | string | null | Promise<PlayerSource | string | null>
  onSelectQuality?: (id: string) => PlayerSource | string | null | Promise<PlayerSource | string | null>
  onSelectLine?: (id: string) => PlayerSource | string | null | Promise<PlayerSource | string | null>
  on?: { [event in PlayerEvent]?: (detail: any, player: OwnPlayer) => any }
}
interface PlayerChoice extends PlayerSource { id: string | number; title: string }
/** 不写的跟着用户自己的弹幕设置。area 占屏幕上方多少（0.1–1），speed 0.5–2，fontSize 是点，stroke 描边 0–5，weight 1–9。 */
interface DanmakuLook { enabled?: boolean; opacity?: number; speed?: number; area?: number; fontSize?: number; preventOverlap?: boolean; merge?: boolean; stroke?: number; weight?: number; scroll?: boolean; top?: boolean; bottom?: boolean }
interface DanmakuLine { text: string; color?: Color; mode?: 'scroll' | 'top' | 'bottom'; size?: number; time?: number | string }
/**
 * loading 开始取、ready 出画面（width、height）、playing、paused、buffering 缓冲、stalled 卡住、reconnect 正在重连、ended 放完、stopped、error（message）、
 * time（每秒一次，time、duration）、seek、rateChange、sizeChange、fullscreenChange、pipChange（on）、qualityChange、lineChange（id、title）、
 * next / previous（写了才有上一个、下一个按钮）、close（离开页面或关掉全屏）。
 */
type PlayerEvent = 'loading' | 'ready' | 'playing' | 'paused' | 'buffering' | 'stalled' | 'reconnect' | 'ended' | 'stopped' | 'error' | 'time' | 'seek' | 'rateChange' | 'sizeChange'
  | 'fullscreenChange' | 'pipChange' | 'qualityChange' | 'lineChange' | 'danmakuChange' | 'miniChange' | 'next' | 'previous' | 'close'
/** controls 收到的，getState() 也是它。controls 表示控制栏现在该不该显示（点一下画面切换，3 秒自己收起）。 */
interface OwnPlayerState { id: string; state: string; controls: boolean; playing: boolean; time: number; duration: number; buffered: number; live: boolean; width: number; height: number; speed: number; muted: boolean; volume: number
  fullscreen: boolean; pip: boolean; mini?: boolean; danmaku: boolean; quality: string; qualities: { id: string; title: string }[]; title: string; error: string | null; safeArea: { top: number; left: number; bottom: number; right: number }; [key: string]: any }
/** 插件自己的播放器：播放、控制栏、手势、全屏、画中画、后台播放、弹幕、锁屏信息都由 App 做。 */
interface OwnPlayer {
  readonly id: string
  on(event: PlayerEvent, fn: (detail: any, player: OwnPlayer) => any): Handle
  once(event: PlayerEvent): Promise<any>
  once(event: PlayerEvent, fn: (detail: any) => any): Handle
  off(event: PlayerEvent, fn?: Function): void
  play(): void; pause(): void; toggle(): void; stop(): void
  /** 从头再连一次，会先问 onRefreshSource。 */
  retry(): void
  seek(time: number | string): void
  setSpeed(speed: number): void
  setMuted(on: boolean): void
  setVolume(volume: number): void
  setFit(fit: 'contain' | 'cover' | '4:3' | '16:9'): void
  enterFullscreen(): void; exitFullscreen(): void
  enterPiP(): void; exitPiP(): void
  /** 缩成 App 的小窗或底部迷你条，页面跟着退回去；exitMini 回到页面，{ close: true } 就是关掉。 */
  enterMini(way?: 'window' | 'bar'): void; exitMini(options?: { close?: boolean }): void
  showControls(on?: boolean): void
  /** 换一个地址，画面留着直到新的出来；keepPosition 从现在的时间接着放。 */
  setSource(source: string | PlayerSource, options?: { keepPosition?: boolean; quality?: string; line?: string }): void
  /** 改标题、封面、按钮这些，不动正在放的。 */
  set(options: Partial<PlayerOptions>): void
  setQualities(list: PlayerChoice[], current?: string): void
  setQuality(id: string): void
  setLines(list: PlayerChoice[], current?: string): void
  setLine(id: string): void
  /** 地址过期、放不了、断线重连前来问新地址。line、quality 是现在用的那条线路、那档画质的 id，reason 是出错原因（用户点「重新连接」时是 'retry'）。返回 null 就还用原来的；给的地址跟刚才一样，App 会自己换下一条线路。 */
  onRefreshSource(fn: (info: { reason: string; url: string; quality: string | null; line: string | null }) => PlayerSource | string | null | Promise<PlayerSource | string | null>): OwnPlayer
  onSelectQuality(fn: (id: string) => any): OwnPlayer
  onSelectLine(fn: (id: string) => any): OwnPlayer
  danmaku: {
    /** 现在就飞过去，适合直播。 */
    send(line: string | DanmakuLine, options?: Partial<DanmakuLine>): void
    sendBatch(lines: (string | DanmakuLine)[]): void
    /** 整部视频的弹幕，每条写 time（秒）。append: true 是加上，不是换掉。 */
    load(lines: DanmakuLine[], options?: { append?: boolean }): void
    configure(look: DanmakuLook): void
    show(): void; hide(): void; clear(): void
  }
  getState(): Promise<any>
  /** 看播放情况：width、height、codec、fps、bitrate、audioCodec、bufferDuration、isLive、hdr、hardwareDecoding、droppedFrames、format，加上 getState 的全部。 */
  getInfo(): Promise<any>
  /** 文件里的音轨、画面、字幕。setTrack('audio', id) 切换，setTrack('subtitle', null) 关掉。 */
  getTracks(): Promise<{ id: number; type: 'video' | 'audio' | 'subtitle'; title: string; language: string; codec: string; selected: boolean }[]>
  setTrack(type: 'video' | 'audio' | 'subtitle', id: number | null): void
  /** 加字幕：网址、SRT / VTT / ASS 文字或 cues；null 关掉。 */
  setSubtitle(subtitle: string | { title?: string; url?: string; text?: string; cues?: { from: number; to: number; text: string }[] } | null): Promise<any>
  capture(options?: { width?: number; format?: 'jpg' | 'png' }): Promise<ArrayBuffer>
  /** 关掉。页面里的播放器离开页面会自己关，不用管。 */
  destroy(): void
}

/** { html } 和 { web } 那块网页的另一头。网页里对应的是 window.lilite。 */
interface WebPage {
  /** 网页里用 lilite.onMessage(fn) 收。 */
  postMessage(data: any): void
  /** 有名字的消息，网页里用 lilite.on(name, fn) 收。攒在一起送，一秒几百条也不卡。 */
  emit(event: string, data?: any): void
  /** 字节，网页里用 lilite.onBinary(fn) 收，得到 ArrayBuffer。 */
  postBinary(data: ArrayBuffer | Uint8Array | Blob, label?: string): void
  onMessage(fn: (data: any) => any): Handle
  onBinary(fn: (data: ArrayBuffer, label: string | null) => any): Handle
  on(event: string, fn: (data: any) => any): Handle
  /** 在网页里运行，返回它的结果。 @example await lilite.webview('w').run(a => document.title + a, '!') */
  run(code: string | ((...args: any[]) => any), ...args: any[]): Promise<any>
  /** 网页加载好。没好之前发的消息会留着，好了再送。 */
  ready(): Promise<boolean>
  reload(): void
}

interface Socket {
  readonly state: 'connecting' | 'open' | 'waiting' | 'closed'
  /** 还没连上时先留着，连上再发。 */
  send(data: string | ArrayBuffer | Uint8Array): void
  on(event: 'open' | 'message' | 'close' | 'error' | 'state', fn: (...args: any[]) => any): Handle
  reconnect(): void
  close(code?: number, reason?: string): void
}
interface Queue { add<T>(job: () => Promise<T> | T): Promise<T>; map<A, B>(list: A[], fn: (item: A, index: number) => Promise<B> | B): Promise<B[]>; clear(): void; done(): Promise<void>; readonly size: number }
type Retry = number | boolean | { times?: number; delay?: number; factor?: number; maxDelay?: number; when?: (error: any, times: number) => boolean }
type Bytes = string | ArrayBuffer | Uint8Array | Blob | number[]

// html 块：完整的网页（可以有 <style>、<script>、canvas、SVG、CSS 动画），背景透明，自动适应深色模式（用 CSS 的
// prefers-color-scheme）。不写 height 时按内容自动调高；页面里只有这一个 html 块且没写 height 时，它铺满整个页面（适合游戏、可视化）。
// 网页里的脚本可以用：
//   await window.lilite.post(data)   把 data 交给这一块的 onMessage(data)，得到它的返回值（只能是 JSON）
//   window.lilite.open(url)          在 App 里打开链接
//   window.lilite.toast(text)        小提示
// 两头随时可以互相说话（116 以后）：网页里 lilite.postMessage(data)、lilite.emit(name, data)、lilite.postBinary(buffer) 发出去，
// lilite.onMessage(fn)、lilite.on(name, fn)、lilite.onBinary(fn) 收；插件这头是 lilite.webview(块的 id)（见 WebPage）。
// 高频数据用 emit / append，不要反复重画整个 html。图片、视频文件可以用 lilite.files.url(path) 的地址。
// 网页不能联网加载脚本（没有 lilite.bili），要数据就在 onMessage 里用 lilite.bili.get 取了返回给网页。
// 颜色用 App 当前主题的 CSS 变量，深浅色自动切换：var(--lilite-accent) 主题色、--lilite-text 文字、--lilite-secondary 次要文字、
// --lilite-card 卡片底、--lilite-page 页面底、--lilite-separator 分割线。不要写死颜色。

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

type SheetHeight = 'medium' | 'large' | 'full' | number
/** open(params) 打开页面；close() 关掉它；views 是现在开着的。remove() 不写 id 是撤掉整个页面，写 id 是去掉一个块。 */
interface PageHandle extends BlockEditor { title: string; readonly views: PageView[]; open(params?: any): void; refresh(): void; close(): void
  update(change: { title?: string; symbol?: string; color?: Color; hidden?: boolean }): void; update(id: string, change: Record<string, any>): void; remove(id?: string): void }

declare const lilite: {
  /** 插件自己的信息。 */
  plugin: { id: string; name: string; version: string }

  app: {
    version: string; build: string; platform: string
    /** 插件接口版本，对应头部的 @minApi。 */
    api: number
    /** 设备和环境：model、system、systemVersion、idiom（phone/pad/mac）、width、height、landscape、safeArea、dark、language、battery、charging、lowPower、network、storageFree、accent（主题色）。 */
    device(): Promise<any>
    /**
     * App 事件：'launch' 启动完、'foreground' 回到前台、'background' 退到后台、'network'（'wifi'|'cellular'|'none'）、'appearance'（'dark'|'light'）、
     * 'theme'（{ id, name }）、'account'（{ mid } 或 null）、'page'（AppPage）、'tab'（栏目名）、'orientation'（'landscape'|'portrait'）、
     * 'url'（{ url, query }：别的 App 或快捷指令打开了 lilite://plugin/<插件 id>/run?键=值）、'notification'（用户点了插件发的通知，{ id, title, url }）、
     * 'settings'（{ key, title, value, before }）、'download'（Cached）、'battery'（{ level, charging }）、
     * 'resize'（Layout：窗口大小变了）、'memoryWarning'（内存紧张，扔掉缓存）。
     * @example lilite.app.on('url', ({ query }) => lilite.open(query.bv))
     */
    on(event: 'launch' | 'foreground' | 'background' | 'network' | 'appearance' | 'theme' | 'account' | 'page' | 'tab' | 'orientation' | 'url' | 'notification' | 'settings' | 'download' | 'battery' | 'resize' | 'memoryWarning', fn: (info: any) => any): Handle
    /** 实体键盘的快捷键，在 App 里任何地方都能用。 @example lilite.app.shortcut('cmd+shift+k', '跳过片头', () => lilite.player.seek(90)) */
    shortcut(keys: string, title: string, run: () => any): Handle
    /** 现在在哪个页面。 */
    page(): Promise<AppPage>
    /** 切到底栏的一个栏目：'home' | 'dynamics' | 'messages' | 'favorites' | 'search' | 'mine'，或栏目的名字。 */
    go(tab: string): Promise<boolean>
    /**
     * 打开 App 自己的任何一个页面，写 id 或中文名：'history'、'later'、'favorites'、'bangumi'、'subscriptions'、'downloads'、'listen'、'inbox'、'myReplies'、
     * 'searchResults'、'ranking'、'liveHome'、'toyHome'、'agent'、'themes'、'plugins'（插件页）、'settings'、'settings/playback'（设置里的某一类）…，全部用 pages() 查。
     * 快捷指令里可以直接用 lilite://page/<id>。
     * @example lilite.app.open('plugins')
     */
    open(page: string): Promise<boolean>
    pages(): Promise<{ id: string; title: string; url: string }[]>
    /** 返回上一页（或关掉弹出的页面）；没有可返回的是 false。 */
    back(): Promise<boolean>
    /** App 自己的全部设置：先用 list('关键词') 找到 key 和能填的值，再 set。 */
    // 推荐过滤的屏蔽词也在里面：key 是 'feed.filter.titlePattern'，多个词用 | 隔开。
    settings: {
      list(keyword?: string): Promise<AppSetting[]>
      get(key: string): Promise<AppSetting>
      set(key: string, value: string | number | boolean): Promise<{ key: string; title: string; before: string; value: string }>
    }
    /**
     * 布局：底栏栏目和顺序（tabs）、启动页（launch）、首页频道（channels）、首页左上角按钮（homeLead）和右上角按钮（homeButton）、我的页栏目（mine）、
     * 滑动收起等开关，以及播放器各处的按钮（playerButtons）。get() 的 available 里有能填的值；set 只写要改的。
     * @example await lilite.app.layout.set({ tabs: ['home', 'dynamics', 'mine'], channels: ['推荐', '热门'] })
     */
    layout: { get(): Promise<any>; set(patch: Record<string, any>): Promise<any> }
    /** 主题：已安装的列表、换上（id 或名字，'default' 是默认）、从网址/文件安装、删除、导出。export 把主题包放进插件文件夹，再用 lilite.files.export(info.path) 或 share 交给用户。 */
    themes: {
      list(): Promise<{ id: string; name: string; current: boolean; accent: string }[]>
      apply(id: string): Promise<boolean>
      install(source: Source, options?: { apply?: boolean }): Promise<{ id: string; name: string; current: boolean; accent: string }>
      remove(id: string): Promise<boolean>
      export(id: string): Promise<{ path: string; name: string; size: number; url: string }>
    }
    /** App 图标：可选的列表、换图标。 */
    icons: { list(): Promise<{ id: string; title: string; current: boolean }[]>; set(id: string | null): Promise<{ id: string; title: string }> }
  }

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
    filter(fn: (video: Video, place: FeedPlace) => boolean | void | Promise<boolean | void>, places?: FeedPlace | FeedPlace[]): Handle
    /**
     * 在首页加一个频道（顶部标签）。load(page) 返回这一页的视频数组，page 从 1 开始；返回空数组表示到底了。
     * 数组里可以直接放 B站 接口返回的视频对象，App 会自己认 bvid/title/pic/owner/stat/duration。
     * @example lilite.feed.tab('全站热门', async page => (await lilite.bili.get('/x/web-interface/popular', { pn: page, ps: 20 })).data.list)
     */
    tab(title: string, load: (page: number) => any[] | Promise<any[]>): Handle
    /**
     * 改视频卡片：对首页、搜索等列表里的每个视频调用 fn。直接改 video.title / video.cover / video.badge，
     * 或 return { title, cover, badge }；return false 不显示这个视频；什么都不返回就不改。places 同 filter。
     * 卡片很多，fn 要快；可以是 async，但整批 4 秒内要完成，否则这一批不改。
     * 收到的 video 是副本，改了 video.title 之后再读就是新标题：要用原标题的（比如取【】里的字），先存到变量里再改。
     * @example lilite.feed.map(video => { video.title = video.title.replace(/【.*?】/g, '') })
     * @example lilite.feed.map(video => video.stat.view > 1e6 ? { badge: '百万播放' } : null)
     */
    map(fn: (video: Video, place: FeedPlace) => VideoPatch | false | void | Promise<VideoPatch | false | void>, places?: FeedPlace | FeedPlace[]): Handle
    /**
     * 116 以后：往 App 自己的列表里加视频。列表先显示，加的视频算好了再插进去，所以可以慢慢 await（90 秒内），适合 AI 推荐。
     * 写函数：每来一页调用一次，videos 是这一页，page 是 { place, page, keyword?, bvid?, rid? }（搜索有 keyword，相关推荐有 bvid）。返回视频对象或 BV 号，最多 20 个。
     * 写数组：马上加进正在显示的列表，返回加进去几个。已经在列表里的不会重复加。
     * at 是从这一页第几个位置开始（默认 1），every 是每两个之间隔几个原来的视频（默认 0，挨着放），mark 同 feed.mark。
     * @example lilite.feed.insert('recommend', async videos => pickByAI(videos), { at: 2, every: 4, mark: 'AI 推荐' })
     */
    insert(places: FeedPlace | FeedPlace[], fn: (videos: Video[], page: { place: FeedPlace; page?: number; keyword?: string; bvid?: string; rid?: number }) => any[] | void | Promise<any[] | void>, options?: { at?: number; every?: number; mark?: VideoMark }): Handle
    insert(place: FeedPlace, videos: any[], options?: { at?: number; every?: number; mark?: VideoMark }): Promise<number>
    /**
     * 116 以后：给视频卡片加跑马灯边框和角标，正在显示的马上变，以后再出现也有。mark 写 null 去掉。places 同 filter，不写就是到处都标。
     * @example lilite.feed.mark(['BV1xx411c7mD'], { border: ['#ff5c9d', '#3fa9ff'], label: 'AI 推荐' }, 'search')
     */
    mark(videos: string | Video | (string | Video)[], mark: VideoMark | null, places?: FeedPlace | FeedPlace[]): void
  }
  comments: {
    /** 筛选评论：返回 false 隐藏这条评论。 @example lilite.comments.filter(c => !/加群|私信/.test(c.text)) */
    filter(fn: (comment: Comment) => boolean | void | Promise<boolean | void>): Handle
    /** 改评论正文：直接改 c.text，或 return 新文字；return false 不显示。 @example lilite.comments.map(c => { c.text = c.text.replace(/哈{3,}/g, '哈哈') }) */
    map(fn: (comment: Comment) => { text: string } | string | false | void | Promise<{ text: string } | string | false | void>): Handle
    /**
     * 在评论者名字后面加小标签（如成分、等级、粉丝）。评论先显示，标签算好了再出现，所以 fn 可以 await 查接口（20 秒内）。
     * 同一个用户会出现很多次，查接口的结果自己用 Map 缓存。标签变了（例如刚写了备注），调用返回值的 refresh() 马上重新显示。
     * @example lilite.comments.badge(c => c.user.level === 6 ? { text: '六级', color: 'pink' } : null)
     */
    badge(fn: (comment: Comment) => CommentTag | CommentTag[] | null | void | Promise<CommentTag | CommentTag[] | null | void>): Handle & { refresh(): void }
  }
  dynamics: {
    /** 筛选动态：返回 false 隐藏。 @example lilite.dynamics.filter(d => d.type !== 'forward') */
    filter(fn: (dynamic: Dynamic) => boolean | void | Promise<boolean | void>): Handle
    /** 改动态正文：直接改 d.text，或 return 新文字；return false 不显示。 */
    map(fn: (dynamic: Dynamic) => { text?: string; card?: Block } | string | false | void | Promise<{ text?: string; card?: Block } | string | false | void>): Handle
  }
  /** 116 以后：App 自己在动的数，写进样式里跟着手指、滚动走（见 LiveValue）。同一个名字在哪都是同一个。 @example const y = lilite.value('home-y', 0) */
  value(id: string, start?: number): LiveValue
  value(start?: number): LiveValue
  /** 116 以后：B站 的数据，整理成统一的样子（Video、评论），不用自己拼接口。要 biliRead，改动的几个要 biliWrite。 */
  data: {
    video(video: string | object): Promise<any>                // 一个视频，带 pages 分P、tags、season 合集
    state(video: string | object): Promise<{ liked: boolean; disliked: boolean; coins: number; favorited: boolean; followed: boolean; [key: string]: any }>   // 我点过赞、投过币没有
    related(video: string | object): Promise<Video[]>
    recommend(options?: { page?: number; size?: number }): Promise<Video[]>
    popular(options?: { page?: number; size?: number }): Promise<Video[]>
    ranking(options?: { rid?: number }): Promise<Video[]>
    search(keyword: string, options?: { page?: number; order?: string; params?: object }): Promise<Video[]>
    comments(of: string | object | { oid: number; type?: number }, options?: { page?: number; sort?: 'hot' | 'new' }): Promise<{ items: any[]; total: number; next?: number }>   // next 是下一页，没有就到底了
    replies(comment: any, options?: { page?: number }): Promise<{ items: any[]; total: number; next?: number }>
    user(mid: number | string): Promise<any>
    userVideos(mid: number | string, options?: { page?: number; size?: number; order?: string; keyword?: string }): Promise<any>
    like(video: string | object, on?: boolean): Promise<any>
    coin(video: string | object, amount?: number): Promise<any>
    follow(mid: number | string, on?: boolean): Promise<any>
    later(video: string | object, on?: boolean): Promise<any>
    likeComment(comment: any, on?: boolean): Promise<any>
    reply(of: string | object, text: string, to?: any): Promise<any>   // to 是要回复的那条评论
  }
  /** 116 以后：拼好的零件，返回普通的块，可以再改。最后一个参数都是要改的样子。 */
  kit: {
    /** 整个视频页：播放器、简介、点赞投币、相关视频、评论。每一部分都能换或写 false 去掉。 @example lilite.ui.page('video', lilite.kit.videoPage({ color: '#00c2a8', related: v => […] }), { bar: false, scroll: false, safeArea: false }) */
    videoPage(options?: { color?: Color; controls?: PlayerOptions['controls']; player?: PlayerOptions; tab?: number; comment?: (comment: any, more: any) => Block
      author?: any; title?: any; actions?: any; related?: any; under?: any; [part: string]: any }): (state: any, view: PageView) => Promise<Block[]>
    /** 播放器的控制栏。top、bottom 是加在右上角、全屏键左边的几个块。 @example { player: { bvid, controls: lilite.kit.controls({ color: '#00c2a8' }) } } */
    controls(options?: { color?: Color; title?: string; top?: any; bottom?: any }): (state: OwnPlayerState, player: OwnPlayer) => Block[]
    video(video: Video | object, style?: object): Block        // 竖着的卡片
    videoRow(video: Video | object, style?: object): Block     // 横着的一行
    comment(comment: any, options?: { onReply?: () => any; onLike?: () => any; onReplies?: () => any; [style: string]: any }): Block
    person(user: { mid?: number; name: string; face?: string }, options?: { note?: string; size?: number; right?: any; [style: string]: any }): Block
    button(title: string, onTap: () => any, style?: object): Block
    stat(symbol: string, words: string | number, onTap?: () => any, style?: object): Block   // 图标下面一个数，像点赞、投币
    tabs(titles: string[], at: number, onChange: (index: number) => any, style?: object): Block
    bar(title: string, options?: { back?: boolean | (() => any); left?: any; right?: any; [style: string]: any }): Block      // 自己画的顶栏，带返回键
    dock(items: { title: string; symbol: string; on?: string }[], at: number, onChange: (index: number) => any, style?: object): Block   // 自己画的底栏
    count(n: number): string                                   // 12000 → 1.2万
    clock(seconds: number): string                             // 75 → 01:15
    ago(time: number): string                                  // 3分钟前
  }
  danmaku: {
    /** 筛选弹幕：返回 false 不显示这条。弹幕量大，函数要快，别在里面 await。 @example lilite.danmaku.filter(d => d.text.length <= 30) */
    filter(fn: (danmaku: Danmaku) => boolean | void): Handle
    /**
     * 改弹幕：直接改 d.text / d.color / d.mode / d.size，或 return 这些字段；return 字符串就是新文字；return false 不显示。要快，别 await。
     * @example lilite.danmaku.map(d => { if (/哈{3,}/.test(d.text)) d.text = '哈哈哈' })
     */
    map(fn: (danmaku: Danmaku) => Partial<NewDanmaku> | string | false | void): Handle
    /**
     * 给视频加自己的弹幕：每个视频（每个分 P）调用一次，返回弹幕数组（最多 5000 条），和原弹幕一起按时间出现。可以 await。
     * @example lilite.danmaku.add(async video => [{ text: '前方高能', time: '1:30', color: 'red', mode: 'top' }])
     */
    add(fn: (video: Video) => NewDanmaku[] | Promise<NewDanmaku[]>): Handle
    /** 现在就在画面上飞一条弹幕，只有自己看得到，不会发出去。 @example lilite.danmaku.show('前方高能', { color: 'yellow', mode: 'top' }) */
    show(text: string, options?: { color?: string; mode?: 'scroll' | 'top' | 'bottom'; size?: number }): Promise<void>
  }

  menu: {
    /**
     * 在视频的长按菜单和视频页「更多」菜单里加一项。symbol 是 SF Symbols 图标名。
     * @example lilite.menu.video('复制 BV 号', video => lilite.copy(video.bvid), { symbol: 'doc.on.doc' })
     */
    video(title: string, run: (video: Video) => any, options?: { symbol?: string; destructive?: boolean }): Handle
    /** 在评论的长按菜单里加一项。 */
    comment(title: string, run: (comment: Comment) => any, options?: { symbol?: string; destructive?: boolean }): Handle
    /** 在 UP 主/用户的菜单里加一项（空间页右上角）。 */
    user(title: string, run: (user: User) => any, options?: { symbol?: string; destructive?: boolean }): Handle
    /** 动态卡片右上角「更多」。 */
    dynamic(title: string, run: (dynamic: Dynamic) => any, options?: { symbol?: string; destructive?: boolean }): Handle
    /** 大图浏览时的菜单：url 是正在看的这张，urls 是全部，index 从 0 开始，motion 是实况视频地址；name 是 App 会用的文件名，author 是发图的人，id 是动态或评论编号。 @example lilite.menu.image('按 UP 名保存', p => lilite.photos.save(p.url, { name: '图' + (p.index + 1) })) */
    image(title: string, run: (picture: { url: string; urls: string[]; index: number; motion: string; name: string; author: string; id: string }) => any, options?: { symbol?: string; destructive?: boolean }): Handle
    /** 直播间里点一条弹幕。 */
    live(title: string, run: (message: LiveMessage & { room: LiveRoom }) => any, options?: { symbol?: string; destructive?: boolean }): Handle
    /** 弹幕列表里的一条弹幕。 */
    danmaku(title: string, run: (danmaku: Danmaku) => any, options?: { symbol?: string; destructive?: boolean }): Handle
    /** 专栏右上角「更多」。text 是正文，pictures 是配图。 */
    article(title: string, run: (article: { id: number; opus: string; title: string; url: string; text: string; pictures: string[]; user: { mid: number; name: string } }) => any, options?: { symbol?: string; destructive?: boolean }): Handle
    /** 私信里的一条消息。mine：是我发的。 */
    message(title: string, run: (message: { text: string; mine: boolean; time: number; user: { mid: number; name: string } }) => any, options?: { symbol?: string; destructive?: boolean }): Handle
    /** 长按「收藏」键的菜单（视频页、竖屏、全屏都有）。video 里还有 liked、coins、favorited。 @example lilite.menu.favorite('复制链接', v => lilite.copy('https://b23.tv/' + v.bvid), { symbol: 'link' }) */
    favorite(title: string, run: (video: Video & { liked: boolean; disliked: boolean; coins: number; favorited: boolean }) => any, options?: { symbol?: string; destructive?: boolean }): Handle
    /** 长按视频页标题的菜单（复制标题、BV 号那里）。 @example lilite.menu.title('搜这个标题', v => lilite.open('bilibili://search?keyword=' + encodeURIComponent(v.title)), { symbol: 'magnifyingglass' }) */
    title(title: string, run: (video: Video) => any, options?: { symbol?: string; destructive?: boolean }): Handle
    /** 评论「自由复制」里选中文字后弹出的菜单：text 是选中的，whole 是全文。 @example lilite.menu.text('翻译', async s => lilite.alert('翻译', await lilite.ai('翻译成中文：' + s.text))) */
    text(title: string, run: (selection: { text: string; whole: string }) => any, options?: { symbol?: string; destructive?: boolean }): Handle
    /** 番剧页的分享菜单。 */
    season(title: string, run: (episode: { epId: number; bvid: string; cid: number; title: string; season: string; cover: string; url: string }) => any, options?: { symbol?: string; destructive?: boolean }): Handle
  }

  player: {
    /**
     * 播放事件：'start' 开始播放一个视频（换 P 也算），'end' 播放结束，'pause' 暂停，'play' 继续，'quality' 画质变了，
     * 'time' 播放中每秒一次（state.time 是当前秒数；要快），'ready' 画面出来了，'seek' 跳转了，'rate' 倍速变了，'buffering' 卡住在缓冲，
     * 'error' 播放失败（state.error 是原因），'fullscreen' / 'exitFullscreen'，'danmaku' 弹幕开关变了，'pip' 进出画中画，'mini' 进出应用内小窗（看 state.mini），'leave' 离开这个视频，
     * 'controls' 控制栏出现或收起（看 state.controls），'hold' 长按倍速开始、换速、锁定、结束（看 state.holding / rateLocked / heldRate），
     * 'slide' 在被 player.gestures 设成 'none' 的地方滑了一下，state.slide 是 { direction: 'left' | 'right' | 'up' | 'down', dx, dy, x, y, side, scene }（页面播放器和全屏）。
     * @example lilite.player.on('end', video => lilite.toast('看完了：' + video.title))
     */
    on(event: 'start' | 'end' | 'pause' | 'play' | 'quality' | 'time' | 'ready' | 'seek' | 'rate' | 'buffering' | 'error' | 'fullscreen' | 'exitFullscreen' | 'danmaku' | 'pip' | 'mini' | 'leave' | 'controls' | 'hold' | 'slide', fn: (video: Video, state: PlayerState & { slide?: any }) => any): Handle
    /**
     * 改画面上任何一样东西的样子：透明度、底板、大小、位置、不显示。写在最外面的对所有场景生效，写在场景名里的只管那个场景，并且优先。
     * 每次调用都是整份替换；不带参数恢复原样；插件停用也恢复。要做成可调的，在 settings 里放滑块，settings.onChange 里再调一次。
     * 115 和更早的版本没有这个，写之前可以用 'look' in lilite.player 判断。
     * @example lilite.player.look({ cards: 0.5, holdSpeed: 0.4, lockedSpeed: { background: 0.2 } })
     * @example lilite.player.look({ shade: false, story: { storyRail: { opacity: 0.6, scale: 0.85 }, storySearch: false }, fullscreen: { statusRow: false } })
     */
    look(rules?: { [part in PlayerPart]?: PartLook } & { [scene in PlayerScene]?: { [part in PlayerPart]?: PartLook } }): void
    /**
     * 改画面上手势做什么。写法和 look 一样：最外面对所有场景，场景名里的优先；整份替换，不带参数恢复。115 及以前的版本没有。
     * 想让手势做 App 没有的事：点、双击、长按、双指用 lilite.actions.on 接管；滑动先设成 'none'，再用 player.on('slide') 接。
     * @example lilite.player.gestures({ story: { hold: 'seek' } })   // 刷视频时长按后左右滑，直接控制进度条
     * @example lilite.player.gestures({ left: 'volume', right: 'brightness', fullscreen: { holdDelay: 0.5 } })
     */
    gestures(rules?: TouchRules & { [scene in PlayerScene]?: TouchRules }): void
    /**
     * 显示或收起控制栏（show；竖屏刷视频里是清屏），和多久没碰就自动收起（hideAfter，1–600 秒，false 不自动收起）。不带参数恢复默认时间。115 及以前的版本没有。
     * @example lilite.player.controls({ hideAfter: 10 })
     */
    controls(options?: { show?: boolean; hideAfter?: number | false }): void
    /**
     * 给视频标片段：每个视频（每个分 P）开始播放时调用一次，返回片段数组（最多 50 个）。可以 await（查自己的数据库、问 AI）。
     * 片段和「空降助手」用同一套：自动跳过会提示并可「回看」，'ask' 出「跳过」按钮，'mark' 在进度条上标色。
     * 播放中数据变了（例如刚加了一个标记），调用返回值的 refresh() 重新取。
     * @example lilite.player.segments(video => video.duration > 600 ? [{ start: 0, end: 90, title: '片头' }] : [])
     */
    segments(fn: (video: Video) => Segment[] | Promise<Segment[]>): Handle & { refresh(): void }
    /**
     * 加一个播放器按钮。默认在「更多」面板里，用户也能在「设置 › 播放器按钮」里把它摆到画面上的任何一处；写了 place 就默认出现在那里：
     * 'inlineTop' / 'inlineBottom' 小窗右上 / 底栏，'tallTop' / 'tallLeft' 竖屏全屏右上 / 左下，'wideTop' / 'wideLeft' 横屏全屏右上 / 左下，'story' 竖屏刷视频底栏。
     * active 高亮，badge 角标文字，hidden 先不显示；之后用返回值的 update({ active: true }) 改。
     * @example const b = lilite.player.button('跳过 90 秒', (video, state) => lilite.player.seek(state.time + 90), { symbol: 'goforward.90', place: ['wideLeft', 'inlineBottom'] })
     */
    button(title: string, run: (video: Video, state: PlayerState) => any, options?: { symbol?: string; place?: ButtonPlace | ButtonPlace[]; active?: boolean; badge?: string; hidden?: boolean }): Handle
    /**
     * 画面上的浮层：render(video, state) 返回 Block 数组，直接画在画面上（没有卡片底，适合一两行文字、按钮、进度、html）；返回空数组就不显示。
     * 换视频、暂停、继续时会重画；函数写了 state 参数的，播放中每秒重画一次。其它时候自己调用返回值的 refresh()。
     * mini: true 时，缩成应用内小窗后也显示（地方小，只放一行短文字）；系统画中画里放不了。
     * place: 'controls'（116 以后）：换掉 App 播放器自己的整个控制栏，render 收到的 state 同 OwnPlayerState，可以直接写 lilite.kit.controls()。
     * @example const o = lilite.player.overlay((v, s) => [{ text: `还剩 ${Math.round((s.duration - s.time) / s.rate / 60)} 分钟` }], { place: 'topRight' })
     */
    overlay(render: (video: Video, state: PlayerState) => Block[] | null | Promise<Block[] | null>, options?: { place?: 'controls' | 'topLeft' | 'top' | 'topRight' | 'left' | 'center' | 'right' | 'bottomLeft' | 'bottom' | 'bottomRight'; hidden?: boolean; mini?: boolean }): Handle & { refresh(): void }
    /** 正在播放的状态；没有在播放时是 null。 */
    state(): Promise<PlayerState | null>
    /** 跳到第几秒。 */
    seek(seconds: number): Promise<void>
    /** 设倍速，0.25–4。 */
    setRate(rate: number): Promise<void>
    pause(): Promise<void>
    play(): Promise<void>
    /** 正在播放的画面和声音地址；没有时是 null。 */
    source(): Promise<PlaySource | null>
    /**
     * 任何视频的播放地址，不用打开它。quality 是想要的最高画质（见 PlayerState.quality），mp4: true 要一个画面声音在一起的文件（最高 1080P）。
     * @example const s = await lilite.player.resolve('BV…', { mp4: true }); await lilite.download(s.files[0], { name: '视频.mp4', headers: s.headers, to: 'photos' })
     */
    resolve(video: VideoRef, options?: { quality?: number; page?: number; mp4?: boolean }): Promise<PlaySource>
    /**
     * 改播放器要用的地址（换 CDN、走自己的代理、换成别的源）：直接改 source.video[i].url / source.audio[i].url / source.files[i].url，备用地址在 backup 里。
     * 原来的域名各种各样（*.bilivideo.com、*.bilivideo.cn、*.akamaized.net，有的带端口），换 CDN 时整个换掉，端口也要去掉。
     * @example lilite.player.redirect((video, source) => { for (const t of [...source.video, ...source.audio]) t.url = t.url.replace(/^https?:\/\/[^/]+/, 'https://upos-sz-mirrorali.bilivideo.com') })
     */
    redirect(fn: (video: { bvid: string; aid: number; cid: number; epId: number }, source: { quality: number; video: any[]; audio: any[]; files: any[] }) => any): Handle
    /** 可选的画质 / 音质 / 字幕，current 是正在用的。 */
    qualities(): Promise<{ id: number; name: string; current: boolean }[]>
    setQuality(quality: number): Promise<void>
    audioQualities(): Promise<{ id: number; name: string; current: boolean }[]>
    setAudioQuality(quality: number): Promise<void>
    subtitles(): Promise<{ id: string; name: string; language: string; ai: boolean; current: boolean }[]>
    /** 选字幕（id、语言代码或名字），null 关掉。 */
    setSubtitle(id: string | null): Promise<void>
    /** 给正在播的视频加一条字幕并选中，返回它的 id。cues 或 SRT / VTT / ASS 文字。 @example lilite.player.addSubtitle({ title: '中文', cues: [{ from: 0, to: 2.5, text: '你好' }] }) */
    addSubtitle(subtitle: { title?: string; language?: string; cues?: { from: number; to: number; text: string }[]; text?: string; select?: boolean }): Promise<string>
    setDanmaku(on: boolean): Promise<void>
    /** 0–1。 */
    setVolume(volume: number): Promise<void>
    setMuted(on: boolean): Promise<void>
    /** 左右镜像。 */
    setMirror(on: boolean): Promise<void>
    /** 画面比例。 */
    setFit(fit: 'contain' | 'cover' | '4:3' | '16:9'): Promise<void>
    /** 后台播放。 */
    setBackground(on: boolean): Promise<void>
    /** 播完之后：pause 停下，order 下一个，one 单个循环，cycle 列表循环，related 播推荐。 */
    setRepeat(mode: 'pause' | 'order' | 'one' | 'cycle' | 'related'): Promise<void>
    fullscreen(on?: boolean): Promise<void>
    pip(): Promise<void>
    /** 缩成应用内小窗继续播；false 回到视频页（不在小窗里时得到 false）。小窗里显示弹幕是设置项：lilite.app.settings.set('play.miniBullets', true)。 */
    mini(on?: boolean): Promise<boolean>
    next(): Promise<void>
    previous(): Promise<void>
    /** 重新取地址并接着播。 */
    reload(): Promise<void>
    /** 截下现在的画面。可以直接交给 lilite.photos.save / files.write。 */
    capture(options?: { width?: number; format?: 'jpg' | 'png' }): Promise<ArrayBuffer>
    /** 提前准备好这些视频，点开就能播。 */
    preload(videos: VideoRef | VideoRef[]): Promise<void>
    /**
     * 播放页画面顶上那一排（返回、主页、画中画、更多）。place: 'above' 单独占画面上方一条，不盖住画面；'over' 盖在画面上（默认）。
     * always: true 一直显示，不随控制栏收起；title 显示视频标题或一段文字；background 颜色或透明度；back / home / buttons: false 不要那个键；null 恢复。
     * @example lilite.player.header({ place: 'above', always: true, title: true })
     */
    header(options: true | null | { place?: 'above' | 'over'; always?: boolean; title?: boolean | string; background?: Color | number; height?: number; back?: boolean; home?: boolean; buttons?: boolean }): void
    /**
     * 打开插件自己的播放器，全屏盖在当前页面上；要放在页面里就用 { player: {…} } 块。选项见 PlayerOptions，返回 OwnPlayer。
     * @example const p = await lilite.player.open({ type: 'live', url, headers: { Referer: 'https://…' }, title: '直播间', lines: [{ id: 1, title: '线路 1', url }] })
     * p.danmaku.send('你好'); p.onRefreshSource(async () => ({ url: await newURL() }))
     */
    open(source: string | PlayerOptions, options?: PlayerOptions): Promise<OwnPlayer>
    /** 按 id 找到页面里或打开着的播放器。还没出现也可以先拿来设监听，出现后生效。 */
    get(id: string): OwnPlayer
    /** 用 App 的播放器放任何地址，关掉后才完成。要控制它就用 open。 */
    playURL(url: string, options?: { title?: string; headers?: Record<string, string>; audio?: string; start?: number | string; live?: boolean }): Promise<boolean>
  }

  /**
   * 添加一个页面：出现在「设置 › 插件 › 这个插件」里，也可以用 lilite://plugin/<插件 id>/<标题> 打开。
   * render 每次打开、下拉刷新、点了页面里的按钮后都会重新调用（60 秒内要返回），返回 Block 数组。
   * 状态（当前选中的标签、列表、筛选条件）放在 render 外面的变量里，按钮里改变量，页面自动刷新。
   * options.entry（可以写数组）: 'mine' 在「我的」页加一行入口，'settings' 在「设置 › 插件」顶部加入口，'home' 在首页右上角加一个图标按钮，
   * 'tab' 让它能放进底栏（用户在「导航布局」里添加，或 lilite.app.layout.set）；symbol/color 是入口图标。
   * options.search: 页面顶部加搜索框（true 或占位文字），用户打字时 render 收到 { query }。
   * @example lilite.page('今日热门', async () => {
   *   const res = await lilite.bili.get('/x/web-interface/popular', { ps: 20 })
   *   return [{ header: '全站热门' }, { videos: res.data.list }]
   * })
   * 116 以后：render 还收到第二个参数 view（PageView），返回 false 就保留现在的画面；options 里能写打开、离开、关掉、大小变化的回调和分页（见 PageOptions）；
   * 返回的对象能直接改块：page.update('id', {…})、page.append('id', […])；page.open(params) 把 params 带给打开的页面（state.params、view.params）。
   * @example const room = lilite.page('房间', ({ params }) => [{ player: { id: 'p', type: 'live', url: params.url, sticky: true } }, { id: 'chat', list: [], height: 'fill' }],
   *   { onOpen(view) { const ws = view.socket(wsURL, { json: true, onMessage: m => { view.append('chat', [{ name: m.user, text: m.text }]); lilite.player.get('p').danmaku.send(m.text) } }) } })
   * @example lilite.page('全部', { entry: 'mine', into: 'rooms',
   *   onLoad: async () => [{ id: 'rooms', grid: await load(1), aspectRatio: '16:9', onTap: r => room.open(r) }], onLoadMore: ({ page }) => load(page) })
   * @example lilite.page('搜 UP 主', async ({ query }) => query ? [{ users: … }] : [{ empty: '输入名字搜索' }], { search: '名字', entry: 'mine', symbol: 'person.fill' })
   */
  page(title: string, render: (state: PageState, view: PageView) => Block[] | false | Promise<Block[] | false>,
       options?: PageOptions & { entry?: Entry | Entry[]; symbol?: string; color?: Color; search?: boolean | string }): PageHandle
  page(title: string, options: PageOptions & { entry?: Entry | Entry[]; symbol?: string; color?: Color; search?: boolean | string }): PageHandle

  /**
   * 弹出一个面板（从底部升起的半屏卡片，可拖到全屏），内容和页面一样是 Block 数组，里面的按钮执行后面板刷新。
   * 在菜单、播放按钮、页面按钮里用来显示结果、做选择。返回的 Promise 在面板关闭后完成；它的 refresh() 让面板重画（后台加载完数据后）。
   * 可以先弹出面板显示「加载中」，不 await 它，等数据到了改变量再 refresh()，或用返回值的 update / append 直接改块；close() 关掉它。large: true 直接全屏。
   * height：'medium'、'large'、'full'、0–1 的比例或多少点，写数组就能拖着切换；locked: true 不能下拉关掉。回调和分页同 page。
   * @example lilite.menu.video('看数据', video => lilite.sheet(video.title, () => [{ stats: [{ title: '播放', value: video.stat.view }] }]))
   */
  sheet(title: string, render: (state: PageState, view: PageView) => Block[] | false | Promise<Block[] | false>,
        options?: PageOptions & { large?: boolean; height?: SheetHeight | SheetHeight[]; locked?: boolean }): Promise<void> & BlockEditor & { refresh(): void; close(): void }

  /** { html, id } 或 { web, id } 那块网页。 @example lilite.webview('live').emit('danmaku', rows) */
  webview(id: string): WebPage
  /** 页面大小。view 是哪个页面，不写就是整个窗口。 */
  layout: { get(view?: PageView): Promise<Layout>; onChange(fn: (layout: Layout) => any): Handle }

  video: {
    /**
     * 在视频页（简介下面、相关推荐上面）加一个可折叠的区块，每个视频调用一次 render(video)，返回 Block 数组；
     * 返回空数组就不显示。video 一般已经带着 title、owner、stat、duration，直接用；只有 video.stat.view 是 0（从链接打开、还不知道）时，
     * 才用 lilite.bili.get('/x/web-interface/view', { bvid: video.bvid }) 取详情。
     * @example lilite.video.section('数据面板', async video => [{ stats: [{ title: '点赞率', value: (video.stat.like / video.stat.view * 100).toFixed(1) + '%' }] }])
     */
    section(title: string, render: (video: Video) => Block[] | Promise<Block[]>): Handle & BlockEditor & { title: string; refresh(): void }
  }

  /**
   * 改 App 自己的页面：把现成的区块隐藏、换掉，或在它前后加内容。name 是位置名（SlotName），render 收到这个页面的对象
   * （视频页是 Video，空间是 User，直播间是 LiveRoom，其它页面是空对象），返回 Block 数组。
   * @example lilite.ui.hide('video.tags', 'search.hot')
   * @example lilite.ui.insert('mine.top', async () => [{ stats: [{ title: '今天看了', value: '12 个' }] }])
   * @example lilite.ui.replace('player.end', video => [{ button: '再看一遍', primary: true, action: () => lilite.player.seek(0) }])
   */
  ui: {
    hide(...names: SlotName[]): Handle
    insert(name: SlotName, render: (context: any) => Block[] | null | Promise<Block[] | null>, options?: { at?: 'before' | 'after' }): Handle & { refresh(): void }
    replace(name: SlotName, render: (context: any) => Block[] | null | Promise<Block[] | null>): Handle & { refresh(): void }
    /**
     * 用自己的页面换掉 App 的整个页面。render 收到页面的对象（有 search 时还有 query），返回 Block 数组；有导航栏时右上角有「显示原来的页面」。
     * 116 以后能换 WholePage 里的主要页面，选项和 lilite.page 一样（bar、scroll、safeArea、background、onOpen…），render 的第二个参数是 view。只想改一部分时，把原来的页面放进盒子：{ app: 'original' }。
     * @example lilite.ui.page('history', async () => [{ videos: (await lilite.bili.get('/x/v2/history')).data }], { title: '历史', search: true })
     */
    page(name: PageName | WholePage, render: (context: any, view: PageView) => Block[] | Promise<Block[]>, options?: PageOptions & { title?: string; search?: boolean | string; hidden?: boolean }): Handle & { refresh(): void }
    /**
     * 116 以后：App 列表里的视频卡片、评论、动态改成自己画的样子，App 所有列出它们的地方都跟着变；返回空就还用原来的。places 限定位置（见 feed.filter），ratio 是卡片的宽高比，columns 是一排几个。
     * @example lilite.ui.cell('video', v => lilite.kit.video(v, { radius: 16 }), { places: 'recommend', ratio: 0.9 })
     */
    cell(kind: 'video' | 'comment' | 'dynamic', render: (item: any, place?: string) => Block | Block[] | null | Promise<Block | Block[] | null>, options?: { places?: string | string[]; ratio?: number; columns?: number }): Handle
    /**
     * 在 App 页面的右上角加按钮，或在视频标题下面点赞投币那一排加按钮（'video.actions'，函数收到 Video）。第一个参数可以是数组。
     * @example lilite.ui.button('history', '导出', async () => { … }, { symbol: 'square.and.arrow.up' })
     * @example lilite.ui.button('video.actions', '下载', video => { … }, { symbol: 'arrow.down.circle' })
     */
    button(places: PageName | 'video.actions' | (PageName | 'video.actions')[], title: string, run: (context: any) => any,
           options?: { symbol?: string; id?: string; active?: boolean; hidden?: boolean; badge?: string }): Handle
    /**
     * 加一个按了就执行函数的入口：place 'mine'（默认）是「我的」页里的一行，'settings' 是「设置 › 插件」顶部的一行，'home' 是首页右上角的图标，可以写数组。
     * 要打开自己的页面用 lilite.page 的 entry。
     * @example lilite.ui.entry('插件', () => lilite.app.open('plugins'), { symbol: 'puzzlepiece.extension', color: 'purple' })
     */
    entry(title: string, run: () => any, options?: { place?: 'mine' | 'settings' | 'home' | ('mine' | 'settings' | 'home')[]; symbol?: string; color?: Color; hidden?: boolean }): Handle
    /**
     * 视频标题下面那一排：hide 去掉哪些，order 排在前面的顺序（可以写自己按钮的 id 或标题），没写到的接在后面。
     * @example lilite.ui.actionBar({ hide: ['dislike'], order: ['favorite', 'like', 'coin'] })
     */
    actionBar(options: { hide?: ('like' | 'dislike' | 'coin' | 'favorite' | 'share')[]; order?: string[] }): Handle
    /** 全部位置。 */
    slots(): Promise<{ id: string; page: string; name: string; context: string }[]>
  }

  /**
   * App 自己的按钮：接管（on）或替用户按下（run）。
   * on 的函数返回 true 表示「我处理了」，App 不再做原来的事；什么都不返回就照常。
   * like/coin/favorite/favoriteHold/triple/dislike/share/later/cache/more 收到 Video；follow 收到 { mid, following }；
   * comment/danmaku/search 收到（文字, 信息），返回新文字就用它发送；open 收到网址。
   * saveImage 在保存原图、保存全部、保存实况、保存封面前触发，收到 { url, name, author, id, index, motion, live, items }（items 是要存的每一张）；
   * 返回 { album, name } 让 App 存进那个相簿、用那个名字（多张时 name 可以是数组），返回 true 表示自己存好了。
   * @example lilite.actions.on('saveImage', () => ({ album: 'B站图片' }))
   * @example lilite.actions.on('saveImage', p => ({ album: p.author || 'B站', name: p.items.map(i => `${i.author} - ${i.id} - ${i.index + 1}`) }))
   * @example lilite.actions.on('favorite', async video => { await lilite.sheet('收藏到', () => [ … ]); return true })
   * 画面上的手势，函数收到 { x: 0–1, y: 0–1, side: 'left' | 'center' | 'right', time, fullscreen, scene }：
   * tap 点一下（平时是显示、收起控制栏）、doubleTap 双击、longPress 长按（接管后不加速）；竖屏刷视频里是 storyTap、storyDoubleTap、storyLongPress；直播间是 liveTap、liveDoubleTap（双击平时是点赞）。
   * twoFingerDoubleTap（双指双击，平时开关弹幕）收到 { time, fullscreen }；pinch、storyPinch（双指张合，松手时问）收到 { scale, time }；miniTap（点小窗）收到 { controls, time }。
   * 接管 tap 一类的，不处理的情况一定不要返回 true，否则控制栏叫不出来。
   * @example lilite.actions.on('danmaku', text => text + ' ~')
   * @example lilite.actions.on('doubleTap', p => { if (p.side === 'center') return; lilite.player.seek(p.time + (p.side === 'left' ? -5 : 5)); return true })
   */
  actions: {
    on(name: 'like' | 'coin' | 'favorite' | 'favoriteHold' | 'triple' | 'dislike' | 'share' | 'follow' | 'later' | 'cache' | 'comment' | 'danmaku' | 'search' | 'open' | 'more' | 'saveImage' | 'doubleTap' | 'longPress' | 'tap' | 'twoFingerDoubleTap' | 'pinch'
      | 'storyTap' | 'storyDoubleTap' | 'storyLongPress' | 'storyPinch' | 'liveTap' | 'liveDoubleTap' | 'miniTap', fn: (...args: any[]) => any): Handle
    /** 按下当前页面上的按钮；'search' 带关键词、'play' 带 BV 号、'open' 带网址时在哪里都能用。 @example lilite.actions.run('favorite') */
    run(name: 'like' | 'coin' | 'favorite' | 'favoriteHold' | 'triple' | 'dislike' | 'share' | 'follow' | 'later' | 'cache' | 'comment' | 'danmaku' | 'search' | 'open' | 'play' | 'more', ...args: any[]): Promise<boolean>
  }

  /**
   * 用用户在「AI 助手」里填好的模型回答一个问题（花用户自己的额度，第一次会请用户允许）。返回模型的文字。
   * json: true 时要求模型只回 JSON 并解析好返回（解析失败抛错，error.raw 是原文）。没填模型时抛错「先在 AI 助手里填好模型和 API Key」。
   * 一次可能要几秒到几十秒：在按钮里调用，结果存进变量再刷新页面，不要在 render 里每次都问。
   * 多轮对话传 messages（role 是 'user' | 'assistant'）；onText 边生成边收到到目前为止的全文。
   * @example const r = await lilite.ai({ system: '你是视频分析助手', prompt: '把这些评论分成正面和负面：' + texts.join('\n'), json: true })
   */
  ai(prompt: string | { prompt?: string; messages?: { role: string; content: string }[]; system?: string; json?: boolean; onText?: (text: string) => void }, options?: { system?: string; json?: boolean; onText?: (text: string) => void }): Promise<any>

  agent: {
    /** 给 AI 助手加一个工具：用户和助手聊天时，助手会按 description 决定要不要调用。params 是「参数名: 说明」，返回文字或对象。 @example lilite.agent.tool('weather', '查一个城市的天气', { city: '城市名' }, async ({ city }) => (await fetch('https://wttr.in/' + city + '?format=3')).text()) */
    tool(name: string, description: string, params: Record<string, string>, run: (args: Record<string, string>) => any): Handle
    /** 打开 AI 助手并填好一段话；send: true 直接发出去。 */
    ask(text: string, options?: { send?: boolean }): Promise<void>
  }

  api: {
    /**
     * 在 App 发出 B站 请求之前改它。path 是接口路径，可用 * 通配，也可以是正则。
     * 改 req.query（参数都是字符串）或 req.path；App 会重新签名。
     * @example lilite.api.request('/x/player/wbi/playurl', req => { req.query.fnval = '4048' })
     */
    request(path: string | RegExp, fn: (req: { method: string; host: string; path: string; query: Record<string, string>; headers: Record<string, string> }) => any): Handle
    /**
     * 在 App 解析 B站 返回的数据之前改它。fn 收到解析好的 JSON（B站 的 {code, message, data}），
     * 直接改它或者 return 新的对象都行。
     * @example lilite.api.response('/x/web-interface/view', json => { json.data.title = '【已看】' + json.data.title })
     */
    response(path: string | RegExp, fn: (json: any, req: { host: string; path: string; query: Record<string, string> }) => any): Handle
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
    /**
     * 当前账号的登录 Cookie：{ SESSDATA, bili_jct, DedeUserID, …, header }，header 是拼好的整行。
     * 高危：头部要声明 // @permission cookie，第一次用还会请用户同意。能用 get / post / request 就不要用它。
     */
    cookie(): Promise<{ header: string; [name: string]: string }>
    /**
     * bilibili.com 的任何地址、任何方法，用当前账号。form 是表单，json 是 JSON 内容，body 可以是字节；sign: 'wbi' | 'app' 指定签名（一般不用写）；
     * as: 'json'（默认）| 'text' | 'bytes' | 'response'。check: false 时 code 不为 0 也不抛错。登录和账号安全的接口不开放。
     */
    request(url: string, options?: { method?: string; params?: Record<string, any>; form?: Record<string, any>; json?: any; body?: string | ArrayBuffer | Blob; headers?: Record<string, string>; sign?: string; as?: 'json' | 'text' | 'bytes' | 'response'; check?: boolean; timeout?: number }): Promise<any>
    /** App 现成的操作（点赞、投币、收藏、关注、发动态、取字幕…），不用自己拼接口。名字和参数用 commands() 查。 @example await lilite.bili.run('like', { bvid: video.bvid }) */
    run(name: string, args?: Record<string, any>): Promise<any>
    commands(): Promise<{ name: string; title: string; params: string; writes: boolean }[]>
  }

  live: {
    /**
     * 直播间事件：'enter' / 'leave' 进出直播间（room）、'message' 弹幕（message, room）、'superchat' 醒目留言（{ text, price, user }, room）、
     * 'title' 标题变了、'online' 人数（数字, room）、'start' / 'end' 开播 / 下播。
     */
    on(event: 'enter' | 'leave' | 'message' | 'superchat' | 'title' | 'online' | 'start' | 'end', fn: (...args: any[]) => any): Handle
    /** 筛选直播弹幕：返回 false 不显示。要快。 @example lilite.live.filter(m => m.text.length < 30) */
    filter(fn: (message: LiveMessage) => boolean | void): Handle
    /** 正在看的直播间，没有时是 null。 */
    state(): Promise<LiveRoom | null>
    /** 发一条直播弹幕（最多 40 字）。 */
    send(text: string): Promise<void>
    /**
     * 用 App 自己的直播间打开别的网站的直播：画面、弹幕、输入栏、点赞、全屏、画中画都和 B站 直播间一样，你只管给数据。
     * @example
     * const room = lilite.live.room({ title, cover, user: { name, avatar }, online: '1.2万', player: { url: flv, headers }, onSend: async text => { await post(text) } })
     * const ws = lilite.socket(chatURL); ws.on('message', m => room.chat.push(parse(m))); room.closed.then(() => ws.close())
     */
    room(options: LiveRoomOptions): LiveRoomHandle
    /** 页面里 { chat: id } 那个弹幕列表。 */
    chat(id: string): LiveChat
  }

  /** 听视频：只听声音的播放队列，锁屏和后台也能继续。 */
  listen: {
    /** 'track' 换了一条、'play' / 'pause'、'stop' 听完或关掉（这时 state 是 null）。 */
    on(event: 'track' | 'play' | 'pause' | 'stop', fn: (state: ListenState | null) => any): Handle
    /** 正在听的，没有时是 null。 */
    state(): Promise<ListenState | null>
    queue(): Promise<ListenTrack[]>
    /** 开始听一个视频，或把一组视频（最多 100 个）当播放列表从第 index 个听起。start 是从第几秒开始。 @example lilite.listen.play((await lilite.bili.get('/x/web-interface/popular', { ps: 20 })).data.list) */
    play(videos: VideoRef | VideoRef[], options?: { index?: number; start?: number | string }): Promise<boolean>
    /** 加到播放列表最后。 */
    add(videos: VideoRef | VideoRef[]): Promise<boolean>
    /** 从播放列表移除，写 id 或 BV 号。 */
    remove(id: string): Promise<boolean>
    pause(): Promise<boolean>
    /** 继续；什么都没在听时，接着上次的听。 */
    resume(): Promise<boolean>
    next(): Promise<boolean>
    previous(): Promise<boolean>
    seek(time: number | string): Promise<boolean>
    /** 0.5–2。 */
    setRate(rate: number): Promise<boolean>
    setRepeat(mode: 'pause' | 'list' | 'one' | 'all' | 'shuffle'): Promise<boolean>
    stop(): Promise<boolean>
    /** 打开听视频页面。 */
    open(): Promise<boolean>
  }

  /** 插件自己的文件夹：没有大小限制，比 localStorage 适合放大的数据、图片、下载的文件。路径里可以带子文件夹。 */
  files: {
    /** 读文件；没有这个文件时是 null。as: 'json' 解析好，'bytes' 得到 ArrayBuffer，'blob'。 */
    read(path: string, as?: 'text' | 'json' | 'bytes' | 'blob'): Promise<any>
    write(path: string, data: string | object | ArrayBuffer | Uint8Array | Blob): Promise<FileInfo>
    append(path: string, data: string | ArrayBuffer | Uint8Array | Blob): Promise<FileInfo>
    list(folder?: string): Promise<FileInfo[]>
    info(path: string): Promise<FileInfo | null>
    remove(path: string): Promise<boolean>
    move(from: string, to: string): Promise<FileInfo>
    /** 请用户选文件。types 是扩展名或 MIME，如 ['json', 'image/*']。取消得到空数组。 */
    pick(options?: { types?: string | string[]; multiple?: boolean }): Promise<File[]>
    /** 让用户选个地方存（「文件」App、iCloud）。name 是默认文件名。 */
    export(source: Source, name?: string): Promise<boolean>
    /** 文件的地址，可以写进 { image }、{ grid }、{ html } 和播放器（116 以后）。 */
    url(path: string): string
    /** 用系统分享面板把文件发出去。 */
    share(source: Source, name?: string): Promise<void>
  }

  photos: {
    /** 把图片或视频存进相册。name 是文件名，album 是相簿名（没有就新建）。 @example await lilite.photos.save(video.cover, { name: video.title, album: 'B站封面' }) */
    save(source: Source, options?: { name?: string; album?: string; video?: boolean } | string): Promise<{ name: string }>
    /**
     * 把图片拷贝到剪贴板，能直接粘贴到微信、备忘录等 App（lilite.copy 只能复制文字）。source 可以是网址、插件文件夹里的路径或 Blob。
     * @example lilite.menu.comment('拷贝图片', async c => { if (!c.pictures.length) return lilite.toast('这条评论没有图片'); await lilite.photos.copy(c.pictures[0]); lilite.toast('已拷贝图片') }, { symbol: 'photo.on.rectangle' })
     */
    copy(source: Source): Promise<void>
    /** 请用户选照片。 */
    pick(options?: { count?: number }): Promise<File[]>
  }

  /**
   * 下载任何网址的文件。to: 'files' 存进插件文件夹（默认，返回 FileInfo）、'photos' 存进相册、'ask' 让用户选位置（取消得到 null）。
   * @example await lilite.download(url, { name: '封面/' + video.bvid + '.jpg', onProgress: p => bar.update({ badge: Math.round(p.progress * 100) + '%' }) })
   */
  download(url: string, options?: { name?: string; to?: 'files' | 'photos' | 'ask'; headers?: Record<string, string>; onProgress?: (p: { received: number; total: number; progress: number }) => void }): Promise<FileInfo | { name: string; size: number; mime: string } | null>

  /** App 的离线缓存。 */
  cache: {
    list(): Promise<Cached[]>
    /** 加进离线缓存。allParts 全部分 P，audioOnly 只要声音，extras 连弹幕字幕一起存（默认是）。 */
    add(video: VideoRef, options?: { quality?: number; page?: number; allParts?: boolean; audioOnly?: boolean; extras?: boolean }): Promise<Cached[]>
    /** 不写 id 就是全部。 */
    pause(id?: string): Promise<boolean>
    resume(id?: string): Promise<boolean>
    /** 删除前会请用户确认。 */
    remove(id: string): Promise<boolean>
    open(): Promise<boolean>
  }

  /**
   * Toy：B 站的网页小游戏和小工具，App 里直接运行。给指定的 toy 加功能、操作它、读它的数值和对象。
   * 参数里的 toy 可以写 slug、链接，或 '*'（全部）。
   */
  toy: {
    /**
     * 给 toy 装一个模块：打开对应的 toy 时自动运行，出现在它的悬浮窗里，用户可以单独关掉。
     * code 是函数（或代码文字），在 toy 的网页里运行，不能用外面的变量和 lilite，只有参数 mod（悬浮窗控件、画面绘制、对象、钩子、数值，写法见下面的 LiLiteMods）。
     * 模块里 mod.send(数据) 会触发 lilite.toy.on('message')；mod.expose('名字', fn) 的函数可以从外面用 handle.call('名字', …) 调用。
     * @example
     * const m = lilite.toy.mod('the-starry-flight', mod => {
     *   mod.slider('速度', { min: 0.5, max: 5, value: 1 }, v => mod.speed(v))
     *   mod.expose('boost', n => { mod.speed(n); return n })
     * }, { title: '加速', note: '调整飞行速度' })
     * lilite.toy.on('ready', async () => { await m.call('boost', 2) })
     */
    mod(toys: string | string[], code: ((mod: any) => any) | string, options?: { title?: string; note?: string; on?: boolean }): Handle & { call(name: string, ...args: any[]): Promise<any> }
    /** 'open' 打开、'ready' 载入完、'close' 离开收到 ToyState；'message' 收到（mod.send 的数据, ToyState）。 */
    on(event: 'open' | 'ready' | 'close' | 'message', fn: (...args: any[]) => any): Handle
    /** 正在运行的 toy，没有是 null。下面的操作都针对它。 */
    state(): Promise<ToyState | null>
    open(toy: string): Promise<ToyState>
    list(kind?: 'recommended' | 'top' | 'weekly' | 'visited' | 'game' | 'play' | 'tool' | 'guide' | 'other', page?: number): Promise<ToyItem[]>
    search(word: string, page?: number): Promise<ToyItem[]>
    /** 在 toy 的网页里运行一段代码，返回结果（要能转成 JSON）。 @example await lilite.toy.run(() => document.title) */
    run(code: string | ((...args: any[]) => any), args?: any[]): Promise<any>
    /** 整个游戏的速度，0 是暂停。 */
    speed(rate: number): Promise<number>
    /** 搜索数值：一个数、[最小, 最大]，或不写（先全部记下，再用 narrow('more' / 'less' / 'changed' / 'same') 筛）。 */
    find(value?: number | [number, number]): Promise<ToyHits>
    narrow(how: 'equal' | 'more' | 'less' | 'changed' | 'same' | 'between', value?: number | [number, number]): Promise<ToyHits>
    /** 改一个搜到的数。lock：true 锁定，'up' 只增不减，'down' 只减不增。 */
    set(id: number, value: number, lock?: boolean | 'up' | 'down'): Promise<true>
    tap(x: number, y: number, ms?: number): Promise<any>
    swipe(x: number, y: number, toX: number, toY: number, ms?: number): Promise<any>
    /** @example await lilite.toy.key('ArrowLeft', 500) */
    key(name: string, ms?: number): Promise<any>
    /** 引擎、相机和画面里的对象（id、类型、名字、屏幕位置）。 */
    scene(options?: { type?: string; name?: string; limit?: number }): Promise<any>
    inspect(target: string, options?: { depth?: number }): Promise<any>
    /** 现在的画面，JPEG。 */
    capture(): Promise<ArrayBuffer | null>
    saves(): Promise<Record<string, string>>
    /** 改一条存档，null 是删掉。 */
    save(key: string, value: any): Promise<true>
    reload(): Promise<ToyState>
  }

  /** 通知。马上弹出，或定时（at 时间、after 秒后、daily '08:30' 每天）；App 没开也会到。点了打开 url，没有 url 时触发 app.on('notification')。 */
  notify: {
    show(title: string, options?: { id?: string; body?: string; at?: Date | number; after?: number; daily?: string; url?: string; sound?: boolean }): Promise<string>
    cancel(id?: string): Promise<void>
    list(): Promise<{ id: string; title: string; body: string }[]>
  }

  device: {
    /** 震一下。 */
    haptic(kind?: Haptic): void
    /**
     * 管轻哩自己的振动：false 不振，true 照旧，写种类就换成那一种。没写的照旧，场合比种类优先，种类比 all 优先。
     * 每次调用整份替换；不带参数恢复原样，停用插件也会恢复。系统设置和轻哩「触感反馈」关着时，轻哩自己的都不振。
     * 场合：hold 长按倍速按下和松手，holdRate 长按时换倍速、锁定，jump 双击快进快退，chapter 拖进度经过章节，
     * level 音量亮度到头，fullscreen 手势进出全屏，like 点赞投币三连，tab 切换底栏。
     * @example lilite.device.haptics({ hold: false, holdRate: false })
     * @example lilite.device.haptics({ all: false, like: true, jump: 'soft' })
     */
    haptics(rules?: { [name in HapticPlace | Haptic | 'all']?: boolean | Haptic }): void
    /** 朗读，读完后完成。 */
    speak(text: string, options?: { language?: string; rate?: number; pitch?: number; volume?: number; interrupt?: boolean }): Promise<boolean>
    stopSpeaking(): void
    /** 读剪贴板。 */
    paste(): Promise<string | null>
    /** 不熄屏。 */
    keepAwake(on?: boolean): void
    /** 屏幕亮度 0–1；带参数就是设置。 */
    brightness(value?: number): Promise<number>
    volume(): Promise<number>
    /** 打开相机扫码，返回内容；取消是 null。 */
    scan(): Promise<string | null>
  }

  /** 加密。data / key / iv 可以是文字或字节。as: 'hex'（默认）| 'base64' | 'bytes'。标准的 crypto.subtle 也能用（digest、HMAC、AES）。 */
  crypto: {
    hash(algorithm: 'md5' | 'sha1' | 'sha256' | 'sha384' | 'sha512', data: string | ArrayBuffer | Uint8Array, as?: 'hex' | 'base64' | 'bytes'): Promise<any>
    hmac(algorithm: 'md5' | 'sha1' | 'sha256' | 'sha384' | 'sha512', key: string | ArrayBuffer | Uint8Array, data: string | ArrayBuffer | Uint8Array, as?: 'hex' | 'base64' | 'bytes'): Promise<any>
    encrypt(options: { mode?: 'cbc' | 'ecb' | 'gcm' | 'ctr'; key: any; iv?: any; data: any; padding?: boolean; as?: 'bytes' | 'base64' }): Promise<any>
    decrypt(options: { mode?: 'cbc' | 'ecb' | 'gcm' | 'ctr'; key: any; iv?: any; data: any; padding?: boolean; as?: 'bytes' | 'base64' | 'text' }): Promise<any>
    /** 压缩和解压（116 以后）。deflate 是不带头的那种，弹幕协议常见的是 zlib 和 brotli。默认得到 ArrayBuffer。 */
    compress(data: Bytes, format: 'gzip' | 'zlib' | 'deflate' | 'brotli', as?: 'bytes' | 'base64'): Promise<any>
    decompress(data: Bytes, format: 'gzip' | 'zlib' | 'deflate' | 'brotli', as?: 'bytes' | 'base64' | 'text' | 'json'): Promise<any>
  }

  // ———— 以下 116 以后才有 ————

  /** 这一版有没有某个接口。 @example if (!lilite.has('player.open')) return lilite.toast('请先更新轻哩') */
  has(...names: string[]): boolean
  /**
   * 存任何值，可以带有效期：ttl 写秒数或 '30s'、'10m'、'2h'、'7d'；persist: false 只留在内存里。
   * remember：有没过期的就用，没有才去取；同时要几次只取一次，取失败先用旧的。
   * @example const rooms = await lilite.store.remember('rooms', '5m', async () => (await fetch(url)).json())
   */
  store: {
    get<T = any>(key: string, fallback?: T): T
    set(key: string, value: any, options?: number | string | { ttl?: number | string; persist?: boolean }): void
    has(key: string): boolean
    remove(key: string): void
    keys(): string[]
    clear(): void
    update<T = any>(key: string, change: (value: T) => T, fallback?: T): T
    remember<T>(key: string, ttl: number | string, make: () => Promise<T> | T, options?: { fresh?: boolean; persist?: boolean; stale?: boolean }): Promise<T>
  }
  sleep(ms: number): Promise<void>
  /** 失败了再试，每次等得更久。 @example await lilite.retry(() => load(), { times: 3, delay: 500 }) */
  retry<T>(fn: (times: number) => Promise<T> | T, options?: Retry): Promise<T>
  /** 一次只做几件，interval 是两件之间隔多少毫秒。 @example const q = lilite.queue({ concurrency: 4 }); await q.map(ids, id => load(id)) */
  queue(options?: number | { concurrency?: number; interval?: number; retry?: Retry }): Queue
  /** 不跟着页面的计时：等上一次做完才算下一次。页面里用 view.every，离开会自己停。 */
  every(ms: number, run: () => any, options?: { immediate?: boolean }): Handle
  after(ms: number, run: () => any): Handle
  /**
   * 会自己重连、发心跳的 WebSocket。url 可以是函数（每次重连重新取地址）；json: true 自动解析；heartbeat.timeout 毫秒没收到任何东西就重连。
   * @example const ws = lilite.socket('wss://…', { heartbeat: { every: 30000, data: 'ping' }, onOpen: ws => ws.send(login), onMessage: data => … })
   */
  socket(url: string | ((times: number) => string | Promise<string>), options?: {
    protocols?: string | string[]; headers?: Record<string, string>; json?: boolean
    reconnect?: boolean | { delay?: number; factor?: number; maxDelay?: number; times?: number }
    heartbeat?: string | ArrayBuffer | Uint8Array | { every?: number; data?: any | (() => any); timeout?: number; immediate?: boolean }
    onOpen?: (socket: Socket) => any; onMessage?: (data: any, socket: Socket) => any; onClose?: (info: { code: number; reason: string }, socket: Socket) => any; onError?: (error: any, socket: Socket) => any; onState?: (state: string, socket: Socket) => any
  }): Socket
  /**
   * 字节：拼包、拆包、转换。reader / writer 有 u8、i8、u16、i16、u32、i32、u64、i64、f32、f64，默认大端。
   * @example const r = lilite.bytes.reader(buffer); const length = r.u32(), body = r.bytes(length - 4)
   * @example lilite.bytes.writer().u32(16 + body.length).u16(16).u16(1).u32(7).u32(1).bytes(body).done()
   */
  bytes: {
    from(data: Bytes): Uint8Array
    text(data: Bytes): string
    base64(data: Bytes): string
    fromBase64(text: string): Uint8Array
    hex(data: Bytes): string
    fromHex(text: string): Uint8Array
    concat(...parts: (Bytes | Bytes[])[]): Uint8Array
    reader(data: Bytes, endian?: 'little'): any
    writer(endian?: 'little'): any
  }
  /** 图片：看大小和主色、缩放转格式、做二维码。as: 'url' 得到能直接写进 { image } 的地址。 */
  image: {
    info(source: Source): Promise<{ width: number; height: number; size: number; type: string; frames: number; color: string | null }>
    resize(source: Source, options: { width?: number; height?: number; fit?: 'contain' | 'cover'; format?: 'jpg' | 'png'; quality?: number; radius?: number; as?: 'bytes' | 'base64' | 'url' }): Promise<any>
    qrcode(text: string, options?: { size?: number; as?: 'bytes' | 'base64' | 'url' }): Promise<any>
  }

  /** 插件之间：公开自己的函数，调用别的插件公开的函数，请用户安装另一个插件。 */
  plugins: {
    list(): Promise<{ id: string; name: string; version: string; author: string; description: string; enabled: boolean; exposes: string[] }[]>
    expose(name: string, fn: (...args: any[]) => any): Handle
    call(plugin: string, name: string, ...args: any[]): Promise<any>
    /** source 是代码或网址；安装前总会请用户确认，没同意是 null。 */
    install(source: string): Promise<{ id: string; name: string; version: string } | null>
    /** 打开一个插件的页面，不写就是自己的。 */
    open(plugin?: string): void
  }

  /** 屏幕下方的小提示，自动消失。 */
  toast(text: string): void
  /** 弹窗提示，用户点「好」后继续。 */
  alert(text: string, title?: string): Promise<void>
  /** 确认框，点「确定」返回 true。 */
  confirm(text: string, title?: string): Promise<boolean>
  /** 输入框，返回输入的文字；取消返回 null。 */
  prompt(text: string, value?: string): Promise<string | null>
  /** 把文字复制到剪贴板。拷贝图片用 lilite.photos.copy。 */
  copy(text: string): void
  /**
   * 在 App 里打开：BV 号、av 号、B站 链接、lilite:// 或 bilibili:// 链接、其它网址（App 内浏览器）。
   * 也可以写对象：{ bvid }、{ aid }、{ mid } 用户空间、{ room } 直播间、{ search } 搜索结果、{ comments: 'BV…' } 弹出那个视频的评论。
   */
  open(target: string | { url?: string; bvid?: string; aid?: number; mid?: number; room?: number; search?: string; comments?: string | number | { oid: number; type: number } }): void
  /** 弹出系统分享。 */
  share(text: string): void
}

// 网页标准里能用的（行为与浏览器一致）：
// fetch(url, { method, headers, body, signal, timeout, onChunk }) → { ok, status, url, headers, text(), json(), arrayBuffer(), blob() }。
//   任何网站都行，Cookie、Referer、User-Agent 可以自己写；不带 B站 登录态。body 可以是文字、字节、FormData、URLSearchParams。
//   onChunk(文字) 边下边收（流式接口）。timeout 是毫秒。AbortController 可以取消。
//   116 以后：retry: 3 断线、429、5xx 时再试；ttl: '1m' 一分钟内同一个地址不重复请求。
// WebSocket(url, protocols, { headers })。
// localStorage.getItem / setItem / removeItem / clear（每个插件独立，最多 10 MB，只存字符串；更大的用 lilite.files）。
// setTimeout / setInterval（最短 100 毫秒）/ clearTimeout / clearInterval。
// console.log / info / warn / error —— 输出到插件日志。
// URL、URLSearchParams、Headers、Blob、File、FormData、AbortController、TextEncoder、TextDecoder、crypto（randomUUID、getRandomValues、subtle）、structuredClone、atob、btoa。
//
// 改 App 内网页（油猴脚本）：头部写 @match，按油猴的写法即可，支持 GM_addStyle、GM_getValue、GM_setValue、
// GM_deleteValue、GM_listValues、GM_xmlhttpRequest、GM_setClipboard、GM_openInTab、GM_notification、
// GM_registerMenuCommand、GM_info、unsafeWindow 和 GM.* 的 Promise 写法。这种脚本里没有 lilite 对象。

// lilite.toy.mod 的 mod
/** 模块是页面上下文里的 JS 函数体，可直接使用 mod。时间单位为毫秒，坐标为视口 CSS 像素。
 * 注册函数通常返回取消函数。只自动清理通过 mod 登记的资源，额外副作用请用 onUnload 撤销。
 * 回调连续失败 20 次会单独停用。请只运行可信代码。
 */
declare const mod: LiLiteMods.Mod;
declare namespace LiLiteMods {
  type Off = () => void;
  type Value = string | number | boolean;
  type Kind = 'toggle'|'slider'|'number'|'text'|'select'|'button'|'label'|'section'|'group'|'color'|'progress'|'image'|'table';
  type Lock = boolean|'up'|'down';
  type Target = object | string;
  type Change<T> = (value: T) => void;
  interface Options<T> {
    /** 默认用标题，重名追加 #2、#3。例 {key:'hp'} */
    key?: string;
    note?: string;
    /** 原生面板分组标题。例 {group:'显示'} */
    group?: string;
    disabled?: boolean;
    value?: T;
    default?: T;
  }
  interface Range extends Options<number> { min?: number; max?: number; step?: number }
  interface Handle<T> {
    /** 当前值，例如 hp.value。写入等同 set。 */
    value: T;
    /** 例 hp.disabled = true */
    disabled: boolean;
    /** 值改变时通知。例 hp.set(80) */
    set(value: T): void;
    /** 追加监听。例 hp.onChange(mod.log) */
    onChange(fn: Change<T>): this;
  }
  interface Input<T, O = Options<T>> {
    (title: string, fn?: Change<T>): Handle<T>;
    (title: string, opts: O, fn?: Change<T>): Handle<T>;
  }
  interface Hits {
    total: number;
    items: {id: number; name: string; value: number; locked: boolean; rule?: 'hold'|'up'|'down'}[];
  }
  interface Search {
    /** 从 window 或指定对象出发，跳过 DOM、访问器及已访问对象。 */
    roots?: Target[];
    limit?: number;
    depth?: number;
  }
  interface Engine {
    name: string;
    version: string;
    /** 优先为场景或游戏实例，找不到时为引擎入口。 */
    main?: any;
    roots: object[];
  }
  type Hook = (original: (...args: any[]) => any, args: any[], self: any) => any;
  interface Recording {
    readonly recording: boolean;
    readonly playing: boolean;
    /** 事件数。例 mod.log(rec.length) */
    readonly length: number;
    /** 从头回放。例 rec.play({loop:true,speed:2}) */
    play(options?: {loop?: boolean; speed?: number}): this;
    /** 停录或停播，保留本次记录。例 rec.stop() */
    stop(): void;
  }
  interface Controls {
    /** 默认值不触发，恢复已保存值会触发。例 mod.toggle('开启', mod.log) */
    toggle: Input<boolean>;
    /** 例 mod.slider('音量',{min:0,max:1,step:0.1,value:0.5}, mod.log) */
    slider: Input<number,Range>;
    /** 例 const hp=mod.number('血量',{min:0}) */
    number: Input<number,Range>;
    /** 例 mod.text('名字',{value:'星星'}, mod.log) */
    text: Input<string>;
    /** 例 mod.select('颜色',['红','蓝'], mod.log) */
    select(title: string, opts: string[] | (Options<string> & {options: string[]; dynamic?: boolean}),
      fn?: Change<string>): Handle<string> & {setOptions(options: string[]): void};
    /** 按下时传 true，不恢复。例 mod.button('重置',()=>hp.set(100)) */
    button: Input<true | undefined>;
    /** 随原生轮询刷新。例 mod.label('得分',()=>mod.get('game.score')) */
    label(title: string, read: () => unknown): Handle<string>;
    /** 例 mod.section('玩家') */
    section(title: string): Handle<undefined>;
    /** 六位十六进制。例 mod.color('框色','#42E8AD') */
    color: Input<string,Options<string>|string>;
  }

  type Vec = [number,number] | {x:number; y:number};
  type Rect = [number,number,number,number] | {x:number;y:number;w:number;h:number} | DOMRect;
  interface Item<T=any> {
    /** 用 id 做轨迹和 inspect，用 ref 读游戏原对象。Canvas 的 ref 是合成记录。 */
    id: number;
    ref: T;
    type: string;
    name: string;
    x: number; y: number; w: number; h: number;
    /** 3D 为归一化深度，2D 为层级。visible 按屏幕相交判断，不做遮挡检测。 */
    depth: number;
    visible: boolean;
    /** 屏外目标相对可见区域中心的单位方向。 */
    direction?: {x:number;y:number};
    /** 普通对象取短属性。Canvas 含 source、sourceRect、matrix、box、text、color 和 CSS px/s 的 vx、vy。 */
    props: Record<string,any>;
  }
  interface Filter<T=any> {
    /** type 字符串精确匹配，name 字符串为包含。 */
    type?: string|RegExp;
    name?: string|RegExp;
    where?: (obj: Item<T>)=>boolean;
    visible?: boolean;
    limit?: number;
    /** 自定义来源。例 {from:()=>enemies,box:e=>[e.left,e.top,32,32]} */
    from?: ()=>T[];
    box?: (obj:T)=>Rect;
    /** 将包围框两个对角点换算成视口 CSS 像素。例 (x,y)=>[x-scrollX,y-scrollY] */
    worldToScreen?: (x:number,y:number,obj:T)=>Vec;
    /** 省略转换函数时用游戏画布最近的 2D 变换，可指定 canvas。默认 box 已经是 CSS 像素。 */
    auto?: boolean;
    canvas?: HTMLCanvasElement;
  }
  interface Camera {
    engine:string;
    /** 实际相机或 2D 舞台。例 mod.camera().ref?.zoom */
    ref?:any;
    scene?:any;
    renderer?:any;
    canvas?:HTMLCanvasElement;
    viewport:{x:number;y:number;w:number;h:number;width:number;height:number;sx:number;sy:number;
      left:number;right:number;top:number;bottom:number};
    zoom?:number;
    position?:any;
  }
  interface Style {
    color?:string; width?:number; lineWidth?:number; dash?:number[]; opacity?:number; alpha?:number;
    radius?:number; fontSize?:number; shadow?:string|number; size?:number; background?:string;
    outline?:string; fill?:string; margin?:number; length?:number; closed?:boolean; min?:number; max?:number;
  }
  type Paint = Style|string;
  interface Graphics extends CanvasRenderingContext2D {
    /** g.box(o,{color:'cyan',radius:4}) */
    box(rect:Rect,style?:Paint):void;
    /** g.corners(o,{size:8}) */
    corners(rect:Rect,style?:Paint):void;
    /** g.label(o.name,o.x,o.y-10,{background:'#111a'}) */
    label(text:string,x:number,y:number,style?:Paint):void;
    /** g.bar([o.x,o.y-5,o.w,3],hp/maxHp,'lime') */
    bar(rect:Rect,fraction:number,style?:Paint):void;
    /** g.link([w/2,h],o,{dash:[4,3]})，传 Item 取中心。 */
    link(a:Vec,b:Vec,style?:Paint):void;
    /** g.ring(40,30,10,'gold') */
    ring(x:number,y:number,radius:number,style?:Paint):void;
    ring(center:Vec,radius:number,style?:Paint):void;
    /** g.arrow(o.direction)，数字为弧度，0 指向右边。 */
    arrow(direction:Vec|number,style?:Paint):void;
    /** g.trail(o.id,o.x,o.y,{length:25}) */
    trail(id:number|string,x:number,y:number,style?:Paint):void;
    /** g.path([[1,1],[22,50],[55,2]],{closed:true}) */
    path(points:Vec[],style?:Paint):void;
    /** g.image(canvas,[4,4,32,32])，URL 首次异步加载。 */
    image(source:string|CanvasImageSource,rect:Rect):void;
    /** g.graph(fps,[0,0,w,h],{min:0,max:120}) */
    graph(values:number[],rect:Rect,style?:Paint):void;
  }
  type Draw = (g:Graphics,w:number,h:number)=>void;
  /** height 不写就跟着内容走，写了是最小高度；用户拉过右下角之后按用户的。 */
  interface PanelOptions {
    title?:string; x?:number; y?:number; width?:number; height?:number; resizable?:boolean;
    draggable?:boolean; style?:'glass'|'dark'|'light'|'clear'; opacity?:number; radius?:number;
    header?:boolean; collapsible?:boolean; closable?:boolean; snap?:boolean|number;
  }
  /** 控件按 key 与 mod 共用，省略 key 时按标题。位置、尺寸和收起状态保存在模块 store。 */
  interface Panel extends Controls {
    element:HTMLDivElement;
    body:HTMLElement;
    /** 替换正文。例 win.html('<button>清空</button>') */
    html(text:string):void;
    /** 只作用于此窗口。例 win.css('button{color:orange}') */
    css(text:string):HTMLStyleElement;
    /** 返回画布，默认占满窗口里剩下的高度，也可用 CSS 指定高度。例 win.canvas((g,w,h)=>g.graph(data,[0,0,w,h]),{fps:20}) */
    canvas(draw:Draw,opts?:{fps?:number}):HTMLCanvasElement;
    /** 正文内委托。例 win.on('click','button',()=>data.length=0) */
    on(type:string,selector:string,fn:(this:Element,e:Event,hit:Element)=>void):Off;
    /** win.move(20,40) */
    move(x:number,y:number):void;
    /** win.resize(240,160) */
    resize(w:number,h:number):void;
    /** win.show() */
    show():void;
    /** win.hide() */
    hide():void;
    /** win.close() 会移除窗口和窗口画布回调。 */
    close():void;
    /** win.collapsed=true */
    collapsed:boolean;
    /** win.onResize((w,h)=>mod.log(w,h)) */
    onResize(fn:(w:number,h:number)=>void):Off;
    /** win.onClose(stop) */
    onClose(fn:Off):Off;
  }

  interface Mod extends Controls {
    /** mod.group('显示')，也可以在各控件传 group。 */
    group(title:string):Handle<undefined>;
    /** 只读，可传初值或轮询函数。例 mod.progress('生命',()=>player.hp/100) */
    progress(title:string,source:number|Options<number>|(()=>number)):Handle<number>;
    /** data:image 或 https 地址，描述值最多 200 KB。例 mod.image('头像',canvas.toDataURL()) */
    image(title:string,source:string|Options<string>|(()=>string)):Handle<string>;
    /** 例 mod.table('敌人',{columns:['名称'],rows:[['狼']]},i=>mod.log(i))，行号从 0 开始。 */
    table(title:string,opts:Options<number>&{columns:string[];rows:Value[][]},fn?:Change<number>):Handle<number|undefined>;
    table(title:string,columns:string[],rows:Value[][],fn?:Change<number>):Handle<number|undefined>;
    /** mod.layout({native:false}) 给所有控件加 hidden，仍会同步值。 */
    layout(opts:{native:boolean}):void;
    /** const win=mod.window({title:'侦察',snap:true}); win.toggle('显示') */
    window(opts?:PanelOptions):Panel;

    /** DOM 就绪后执行一次。例 mod.ready(()=>mod.log('就绪')) */
    ready(fn: () => void): Off;
    /** 立即尝试，再每 50ms 检查，超时停止。例 mod.waitFor(()=>mod.get('game'),mod.log,{timeout:5000}) */
    waitFor<T>(test: () => T, fn: (value: NonNullable<T>) => void, opts?: {timeout?: number}): Off;
    /** 每帧一次；dt 是上一帧到现在的毫秒数（首帧为 0），帧率是 1000/dt，跟随游戏时钟。例 mod.frame((dt,now)=>{elapsed+=dt}) */
    frame(fn: (dt: number, now: number) => void): Off;
    /** 例 const stop=mod.every(200,()=>mod.tap(20,30)) */
    every(ms: number, fn: () => void): Off;
    /** 例 mod.after(2000,stop) */
    after(ms: number, fn: () => void): Off;

    /** original 已绑定 this。例 mod.hook('Hero.prototype','jump',(orig,args)=>orig(...args)*2)
     * 访问器可分开处理，例如 mod.hook(hero,'hp',{get:orig=>orig()+1}) */
    hook(target: Target, key: PropertyKey, fn: Hook | {get?: Hook; set?: Hook}, side?: 'get'|'set'): Off;
    /** 返回要写入的值。例 mod.watch(hero,'hp',(v,old)=>Math.max(v,old)) */
    watch(target: Target, key: PropertyKey, fn: (value: any, old: any) => any): Off;
    /** 阻止写入，每次读取可重算。例 mod.freeze(hero,'hp',()=>hp.value) */
    freeze(target: Target, key: PropertyKey, value: any): Off;
    /** 搜索结果写入，可锁定。例 mod.set(3,99,true) */
    set(id: number, value: number, lock?: Lock): boolean;
    /** mod.setAll(100,'up') 只升，'down' 只降。只对能从 list 读回全部原值的结果批量写入。 */
    setAll(value:number,lock?:Lock):number;
    /** 按对象写入。例 mod.set(hero,'hp',99) */
    set(target: Target, key: PropertyKey, value: any): boolean;
    /** 按路径写入。例 mod.set('game.hp',99) */
    set(path: string, value: any): boolean;
    /** 启动时同步声明，后加需重载，已执行的脚本需重载才能还原。例 mod.patch('jump=2','jump=3') */
    patch(find: string, replace: string): Off;
    /** 0 暂停，否则为 0.25 至 10 倍。例 mod.speed(1.5) */
    speed(rate: number): number;
    /** 搜索结果由所有模块和原生共享。例 mod.find(100)、mod.find(null) 未知值、mod.find([10,20]) 范围 */
    find(value: number|null|[number,number]): Hits;
    /** 例 mod.narrow('equal',80) */
    narrow(how: 'equal'|'same'|'more'|'less'|'changed', value?: number): Hits;
    /** 例 mod.narrow('between',[20,30]) */
    narrow(how:'between',value:[number,number]):Hits;
    /** 读当前列表。例 mod.values().items */
    values(): Hits;

    /** 取不到返回 undefined。例 mod.get('game.players[0].hp') */
    get(path: string): any;
    /** 有界遍历。例 mod.search(o=>o.hp===80,{roots:['game'],limit:5,depth:4}) */
    search(fn: (o: any) => boolean, opts?: Search): any[];
    /** 例 mod.instances('Player') 或 mod.instances(Player) */
    instances(cls: Function | string, opts?: Search): any[];
    /** 例 mod.engine()?.main */
    engine(): Engine | null;

    /** 自动清屏及缩放。例 mod.draw((c,w,h)=>c.fillRect(w/2,h/2,4,4)) */
    draw(fn:Draw):Off;
    /** 帧内共享只读结果。例 mod.objects({type:'Mesh',visible:true,limit:5}) */
    objects<T=any>(filter?:Filter<T>|((o:Item<T>)=>boolean)):Item<T>[];
    /** 例 mod.screen(enemy)?.direction */
    screen<T=any>(ref:T|Item<T>):Item<T>|undefined|null;
    /** 把游戏自己的坐标换成屏幕坐标，返回 [x,y,w,h]。size 是游戏用的画面大小，省略时用画布像素。
     * 竖屏时游戏常把整个画面转 90 度，自己乘比例会偏。例 g.box(mod.place('#game canvas',[hero.x,hero.y,32,40],[800,450])) */
    place(canvas:Element|string,box:[x:number,y:number,w?:number,h?:number],size?:[w:number,h:number]):[number,number,number,number]|undefined;
    /** 例 mod.camera().viewport */
    camera():Camera;
    /** 例 mod.kinds().map(k=>[k.source||k.type,k.count]) */
    kinds(filter?:Filter):{type:string;source?:string;count:number;sample:Item}[];
    /** 例 mod.mark({name:/enemy/i},(g,o)=>g.box(o)) */
    mark<T=any>(filter:Filter<T>|((o:Item<T>)=>boolean),draw:(g:Graphics,o:Item<T>)=>void):Off;
    /** 挂载新元素。例 const el=mod.dom(document.createElement('div')) */
    dom<T extends Element>(element: T): T;
    /** 例 mod.css('.my-pad{opacity:.7}') */
    css(text: string): HTMLStyleElement;
    /** 自动移除事件监听。例 mod.on(window,'resize',()=>mod.log(innerWidth)) */
    on(target: EventTarget, type: string, fn: (e: any) => void, opts?: boolean | AddEventListenerOptions): Off;
    /** 例 mod.tap(10,20) */
    tap(x: number, y: number): Promise<string | undefined>;
    /** 例 mod.swipe(10,20,100,200,300) */
    swipe(x: number, y: number, x2: number, y2: number, ms?: number): Promise<string | undefined>;
    /** 按键后自动松开。例 mod.press('Space',80) */
    press(key: string, ms?: number): Promise<boolean | undefined>;
    /** 定时长按。例 mod.press(20,30,500) */
    press(x: number, y: number, ms?: number): Promise<string | undefined>;
    /** 例 mod.hold(20,30) */
    hold(x: number, y: number, pointerId?: number): void;
    /** 例 mod.hold('a') */
    hold(key: string): void;
    /** 默认在原处松开。例 mod.release() */
    release(x?: number, y?: number, pointerId?: number): void;
    /** 例 mod.release('a') */
    release(key: string): void;
    /** 例 mod.keyDown('ArrowLeft') */
    keyDown(key: string): void;
    /** 例 mod.keyUp('ArrowLeft') */
    keyUp(key: string): void;
    /** 立即录制真实输入，最多 30000 个事件。例 const rec=mod.record() */
    record(): Recording;
    /** 按物理键码触发，忽略重复和合成事件。例 mod.bind('KeyF',()=>mod.toast('F')) */
    bind(code: string, fn: (event: KeyboardEvent) => void): Off;
    store: {
      /** 例 mod.store.get('配置',{}) */
      get<T=any>(key: string, fallback?: T): T;
      /** 按模块 id 隔离，保存 JSON。例 mod.store.set('配置',{x:5}) */
      set(key: string, value: unknown): void;
    };
    /** 例 mod.log('分数',42) */
    log(...args: unknown[]): void;
    /** 例 mod.toast('已开启') */
    toast(text: string): void;
    /** 例 mod.onUnload(()=>observer.disconnect()) */
    onUnload(fn: () => void): Off;
  }

  interface Control extends Options<Value> {
    key: string;
    kind: Kind;
    title: string;
    min?: number;
    max?: number;
    step?: number;
    options?: string[];
    hidden?: boolean;
    columns?: string[];
    rows?: Value[][];
  }
  interface State {
    id: string;
    controls: Control[];
    error?: string;
    logs: string[];
    needsReload: boolean;
    /** 本模块所有 frame、draw 和窗口绘制回调的平均毫秒/帧。 */
    fps: number;
  }
  interface SceneQuery {
    type?:string; name?:string; limit?:number; props?:boolean|string[];
  }
  interface Snapshot {
    engine:string;
    camera:{type?:string;position?:number[];zoom?:number;fov?:number;viewport:number[]};
    canvas:[number,number];
    kinds:{type:string;source?:string;sample:number;count:number}[];
    objects:{id:number;type:string;name:string;box:number[];visible:boolean;props?:Record<string,unknown>}[];
    /** 未列出的对象数和分组数。首次 Canvas 查询 capturing 表示还在采集。 */
    more:number; moreKinds?:number; capturing?:boolean;
  }
  interface Native {
    /** 例 api.scene({limit:30,props:['hp','maxHp']})，结果可直接 JSON.stringify，最多 12000 字。 */
    scene(opts?:SceneQuery & {wait?:false}):Snapshot;
    /** 纯 Canvas 第一次读用 await api.scene({wait:true})，等游戏绘制后自动撤钩。 */
    scene(opts:SceneQuery & {wait:true}):Promise<Snapshot>;
    /** 例 api.inspect(17,{depth:2})，只读取数据描述符。 */
    inspect(idOrPath:string|number,opts?:{depth?:number}):null|{
      props:Record<string,unknown>;methods:Record<string,{params:string[];source:string}>;prototype:string[]
    };
    /** 例 await api.watch(17,['userData.hp','position.x'],600) */
    watch(idOrPath:string|number,keys:string[],ms?:number):Promise<{ms:number;values:Record<string,unknown>}[]>;
    /** 例 await api.trace('Enemy','hit',800) */
    trace(pathOrClass:string,key:string,ms?:number):Promise<{
      count:number; samples:{args:unknown[];result?:unknown;error?:string}[];error?:string
    }>;
    /** 例 await api.probe("mod.log('观察'); return mod.objects().length",250)，默认 200ms，自动卸载。 */
    probe(code:string,ms?:number):Promise<{value:unknown;logs:string[];error?:string}>;
    /** 例 window.__liliteMods.load('a',"mod.toggle('开关')",{'开关':true}) */
    load(id: string, code: string, values?: Record<string,Value>): {ok: boolean; error?: string; line?: number; controls: Control[]};
    /** 例 window.__liliteMods.unload('a') */
    unload(id: string): void;
    /** 例 window.__liliteMods.change('a','开关',false) */
    change(id: string, key: string, value: Value): {ok: boolean; error?: string};
    /** 例 window.__liliteMods.state()[0]?.controls */
    state(): State[];
  }
}
interface Window {
  __liliteMods: LiLiteMods.Native;
  __liliteModsSaved?: {id: string; code: string; values?: Record<string,LiLiteMods.Value>}[];
}

/**
 * 怎么做一个标注类模块
 *
 * 在 Agent 里先观察类型、名字和属性。以下示例假设 Mesh 的 userData 里有 hp 和 maxHp。
 * const api = window.__liliteMods;
 * const scene = await api.scene({wait:true,limit:40});
 * const enemy = scene.objects.find(o=>o.type==='Mesh' && /enemy/i.test(o.name));
 * if (enemy) {
 *   console.log(api.inspect(enemy.id,{depth:2}));
 *   console.log(await api.watch(enemy.id,['userData.hp','userData.maxHp'],500));
 * }
 *
 * 把下面的函数体用作模块。连线起点是自己，没找到自己时退回屏幕中心。距离取屏幕像素。
 * const code = `
 * const color=mod.color('框色','#50E3B4');
 * let origin;
 * mod.frame(()=>{
 *   const p=mod.objects({name:'Player',visible:true,limit:1})[0];
 *   origin=p?[p.x+p.w/2,p.y+p.h/2]:[innerWidth/2,innerHeight/2];
 * });
 * mod.mark({type:'Mesh',name:/enemy/i},(g,o)=>{
 *   const style={color:color.value,width:2};
 *   if (!o.visible) return g.arrow(o.direction,style);
 *   const x=o.x+o.w/2,y=o.y+o.h/2;
 *   const d=Math.round(Math.hypot(x-origin[0],y-origin[1]));
 *   const {hp,maxHp}=o.props;
 *   g.corners(o,style);
 *   g.link(origin,[x,y],style);
 *   if (maxHp>0) g.bar([o.x,o.y-6,o.w,4],hp/maxHp,style);
 *   g.label(o.name+'  HP '+(hp??'?')+'  '+d+'px',o.x,o.y-18,{background:'#101622d9'});
 * });
 * return mod.objects({type:'Mesh',name:/enemy/i}).length;
 * `;
 * const trial=await api.probe(code,500);
 * if (!trial.error && trial.value) api.load('enemy-labels',code);
 * // 看场景结果后可改筛选条件，重复 load 同一 id。移除用 api.unload('enemy-labels')。
 * // Canvas 只能看到绘制记录，例如按 o.props.source 筛图片，真实血量需另找可达的游戏对象。
 */

```
