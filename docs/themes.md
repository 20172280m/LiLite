# 轻哩主题

[← 返回主页](../README.md)

轻哩可以换一整套外观：

- 日间和夜间两套配色
- 底栏、播放器和互动图标
- 首页与「我的」头图，列表页壁纸
- 加载、刷新与空状态的插图和帧动画，进度条滑块
- 几项排布：底栏只显示图标、「我的」头图通顶、磨砂卡片、圆体或衬线字

主题是一个 `.lilitetheme` 文件（一个 ZIP，里面是一份 `theme.json` 和图片）。只换配色的主题也可以只是一份 `theme.json`。

## 用主题

设置 → 外观与布局 → 主题 → **主题商店**，下载即用。

也可以导入别人分享的 `.lilitetheme`，或者复制 `theme.json` 全文后点「从剪贴板导入」。

## 做主题

照 [主题包制作指南](https://github.com/liuliuya2333/LiLite-Themes/blob/main/docs/theme-pack.md) 写 `theme.json`，图片放进 `assets/`。

做好后用 [`validate_pack.py`](https://github.com/liuliuya2333/LiLite-Themes/blob/main/scripts/validate_pack.py) 自检，它的规则和 App 导入时一致。

## 让 AI 做

把 [主题制作技能](https://github.com/liuliuya2333/LiLite-Themes/tree/main/skill) 里的 `SKILL.md` 交给 Claude、DeepSeek 等模型，说一句「做一个以 ××× 为主题的轻哩主题」。

模型负责配色，画原创 SVG 图标和头图；技能里的脚本负责渲染、打包、校验和出预览图。

## 发布

在主题商店点「发布主题」，或在「已安装」里点主题右侧的 ⋯ →「发布到主题商店」。

- 主题用当前登录的 B 站账号署名，显示头像、昵称和等级，校验通过后自动上架。
- 以后只有发布时的那台设备能更新或删除它。
- 只能发布原创作品，或你有权分享的作品。侵权或不适的内容可以在主题详情里举报。

## 版本与仓库

- 主题商店只在 GitHub 版里有，从 1.0.70 起提供。
- 用到排布选项、壁纸或评论区颜色的主题需要 1.0.70 及以上。
- 商店里的主题都存放在公开仓库 [LiLite-Themes](https://github.com/liuliuya2333/LiLite-Themes)，那里有完整的规则和目录说明。
