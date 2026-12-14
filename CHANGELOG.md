# Changelog

格式遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，
版本遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

## [0.1.1] - 2026-12-14

### Fixed

- 兼容 DSH 0.3.0-rc.2 的会话标题 DOM：标题改为 `MarqueeText` 的嵌套 span（`span.title > span.travel > 文本`），`session-icon.js` 现在接受这种结构，默认会话图标重新显示。
- 跟随宿主新的 marquee 钩子：用 `[data-marquee]` 与 `--dsh-marquee-range/duration` 驱动替换文本的滚动，替代已不存在的 `data-scrolled` / `data-clipped`。

### Changed

- 兼容 DSH 0.3.0-rc.2：`engines.dsh` 改为 `>=0.3.0-rc.2 <0.4.0-0`；`lib/client.js` 由 `client-src` 重新生成。
