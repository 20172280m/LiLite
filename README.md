<p align="center">
  <img src="Resources/Brand/banner.png" alt="轻哩 LiLite，iPhone 和 iPad 的哔哩哔哩第三方客户端" width="100%">
</p>

# 轻哩 LiLite · 哔哩哔哩第三方 iOS 客户端

[下载 iOS IPA](https://github.com/liuliuya2333/LiLite/releases/latest) · [订阅源](#订阅源) · [安装方法](#安装) · [TestFlight 与常见问题](#常见问题)

<p align="center">
  <img alt="iOS 17+" src="https://img.shields.io/badge/iOS-17%2B-3F8DF5?style=flat-square&logo=apple&logoColor=white">
  <img alt="Swift 6" src="https://img.shields.io/badge/Swift-6-F05138?style=flat-square&logo=swift&logoColor=white">
  <img alt="License" src="https://img.shields.io/badge/License-PolyForm%20Noncommercial-14C8F5?style=flat-square">
  <img alt="QQ 群 1136576646" src="https://img.shields.io/badge/QQ%E7%BE%A4-1136576646-12B7F5?style=flat-square&logo=qq&logoColor=white">
  <a href="https://t.me/Lilitexxx"><img alt="Telegram" src="https://img.shields.io/badge/Telegram-Lilitexxx-26A5E4?style=flat-square&logo=telegram&logoColor=white"></a></p>

---

## 简介

轻哩是给 **iPhone 和 iPad** 用的 B 站第三方客户端，以 SwiftUI 和 UIKit 编写。支持 iOS / iPadOS 17+

## 功能

| 模块 | 内容 |
|---|---|
| 浏览 | 推荐、热门、排行、分区、番剧影视、直播、专栏、搜索与历史 |
| 播放 | **mpv / AVPlayer 双内核**（设置中可切换，默认 mpv）、多画质与音轨、倍速与长按加速、手势调节亮度音量进度、平滑全屏进出与横屏 |
| 画面 | SDR转HDR 插帧、画面比例与缩放、截图与动图 |
| 弹幕 | 实时弹幕、ASS 字幕渲染（libass）、弹幕屏蔽与样式设置、发送弹幕 |
| 互动 | 评论楼中楼、表情与图片评论、点赞投币收藏、动态、私信 |
| 系统 | 画中画、DLNA 投屏、后台听视频与歌词、离线缓存 |
| 账号 | 扫码 / 网页 / Cookie 登录、多账号切换 |
| 数据 | WebDAV 备份、数据包导入导出 |
| 外观 | 主题（配色、图标、头图、壁纸、排布），GitHub 版有主题商店，可以发布自己的主题 |



## 主题

轻哩可以换一整套外观：
- 日间和夜间两套配色；
- 底栏、播放器和互动图标；
- 首页与「我的」头图，列表页壁纸；
- 加载、刷新与空状态的插图和帧动画，进度条滑块；
- 几项排布：底栏只显示图标、「我的」头图通顶、磨砂卡片、圆体或衬线字。

主题是一个 `.lilitetheme` 文件（一个 ZIP，里面是一份 `theme.json` 和图片）。只换配色的主题也可以只是一份 `theme.json`。

| | 怎么做 |
|---|---|
| 用主题 | 设置 → 外观与布局 → 主题 → **主题商店**，下载即用。也可以导入别人分享的 `.lilitetheme`，或复制 `theme.json` 全文后点「从剪贴板导入」。 |
| 做主题 | 照 [主题包制作指南](https://github.com/liuliuya2333/LiLite-Themes/blob/main/docs/theme-pack.md) 写 `theme.json`，图片放进 `assets/`。用 [`validate_pack.py`](https://github.com/liuliuya2333/LiLite-Themes/blob/main/scripts/validate_pack.py) 自检，它的规则和 App 导入时一致。 |
| 让 AI 做 | 把 [主题制作技能](https://github.com/liuliuya2333/LiLite-Themes/tree/main/skill) 里的 `SKILL.md` 交给 Claude、DeepSeek 等模型，说一句「做一个以 ××× 为主题的轻哩主题」。模型负责配色，画原创 SVG 图标和头图；技能里的脚本负责渲染、打包、校验和出预览图。 |
| 发布 | 在主题商店点「发布主题」。主题用当前登录的 B 站账号署名，显示头像、昵称和等级，校验通过后自动上架。以后只有发布时的那台设备能更新或删除它。 |

只能发布原创作品，或你有权分享的作品。侵权或不适的内容可以在主题详情里举报。

- 主题商店只在 GitHub 版里有，所有主题都存放在公开仓库 [LiLite-Themes](https://github.com/liuliuya2333/LiLite-Themes)。
- 主题商店从 1.0.70 起提供。
- 用到排布选项、壁纸或评论区颜色的主题需要 1.0.70 及以上。

## 截图

<p align="center">
  <img src="Resources/Screenshots/showcase.png" alt="轻哩 iPhone 界面截图，展示 B 站浏览和播放" width="100%">
</p>

## 安装

在 [Releases](https://github.com/liuliuya2333/LiLite/releases/latest) 下载最新的未签名 IPA（`LiLite-版本号-unsigned.ipa`），再用以下任一工具签名安装：

| 工具 | 说明 |
|---|---|
| [AltStore](https://altstore.io) / [SideStore](https://sidestore.io) | 免费 Apple ID 即可，7 天后需刷新签名 |
| [Sideloadly](https://sideloadly.io) | 电脑端签名安装，支持免费或付费开发者账号 |
| [TrollStore](https://github.com/opa334/TrollStore) | 支持的系统版本可永久安装 |

- 支持 iOS 17+。
- 用 AltStore Classic 或 SideStore 的话，可以添加下面的[订阅源](#订阅源)，以后直接在侧载工具里更新。

### 订阅源

在 AltStore Classic 或 SideStore 的「源」（Sources）页点 ＋，粘贴这个地址：

```
https://github.com/liuliuya2333/LiLite/releases/latest/download/LiLite-source.json
```

## 常见问题

### 轻哩有公开的 TestFlight 或 App Store 下载吗？

目前没有在本仓库公布公开 TestFlight 邀请或 App Store 下载地址。2026 年的公开版本记录和 iPhone / iPad IPA 都在 [GitHub Releases](https://github.com/liuliuya2333/LiLite/releases)

## 交流

| 渠道 | 地址 |
|---|---|
| Telegram 群 | [t.me/Lilitexxx](https://t.me/Lilitexxx) |


## 许可证

本项目以 [PolyForm Noncommercial License 1.0.0](LICENSE) 发布。使用的第三方组件（mpv、FFmpeg、libass、SwiftProtobuf 等）各自遵循其原有许可证，详见应用内"开源许可"页面
本仓库公开了轻哩的源码，公开源码快照与最新 IPA 的进度可能不同

## 致谢

- [mpv](https://mpv.io)、[FFmpeg](https://ffmpeg.org)、[libass](https://github.com/libass/libass)、[Anime4K](https://github.com/bloc97/Anime4K)
- [bilibili-API-collect](https://github.com/SocialSisterYi/bilibili-API-collect)

## 声明

- 本项目与哔哩哔哩（bilibili）官方无任何关联，所有视频、图片、弹幕和评论内容的版权归原作者及哔哩哔哩所有
- 本项目仅供学习交流使用，请勿用于任何违反法律法规或哔哩哔哩用户协议的用途
- 使用本项目产生的一切后果由使用者自行承担
