<p align="center">
  <img src="Resources/Brand/banner.png" alt="轻哩 LiLite，iPhone 和 iPad 的哔哩哔哩第三方客户端" width="100%">
</p>

# 轻哩 LiLite · 哔哩哔哩第三方 iOS 客户端

[下载 iOS IPA](https://github.com/liuliuya2333/LiLite/releases/latest) · [订阅源](#订阅源) · [安装方法](#安装) · [TestFlight](https://testflight.apple.com/join/5X64cbk5) · [常见问题](#常见问题)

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

配色、图标、头图、壁纸和排布都能整套换。GitHub 版自带主题商店：下载别人做的，也能发布自己的；把制作技能交给 AI，一句话就能做一套。

**[主题的用法、制作和发布 →](docs/themes.md)**

## 截图

<p align="center">
  <img src="Resources/Screenshots/showcase.png" alt="轻哩 iPhone 界面：首页推荐、视频播放、听视频、全屏弹幕、直播间和评论区" width="100%">
</p>

## 安装

### TestFlight

在 iPhone 或 iPad 上[加入轻哩 TestFlight 公共测试](https://testflight.apple.com/join/5X64cbk5)，按页面提示安装。后续更新可直接在 TestFlight 中获取。

### IPA 侧载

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

可以通过 [TestFlight 公开邀请](https://testflight.apple.com/join/5X64cbk5) 安装轻哩。如果测试名额已满，可以从 [GitHub Releases](https://github.com/liuliuya2333/LiLite/releases) 下载 IPA 自行签名安装。本仓库暂未提供 App Store 下载链接。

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
- 感谢 Telegram 频道 [秀儿の科技软件|资源分享社🎀](https://t.me/jianjiaoPD) 和 [小声逼逼](https://t.me/me888888888888) 对轻哩的支持与贡献。

## 声明

- 本项目与哔哩哔哩（bilibili）官方无任何关联，所有视频、图片、弹幕和评论内容的版权归原作者及哔哩哔哩所有
- 本项目仅供学习交流使用，请勿用于任何违反法律法规或哔哩哔哩用户协议的用途
- 使用本项目产生的一切后果由使用者自行承担
