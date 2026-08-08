# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概览

**UK Travel Journal · Poetic Refined** — 一个手绘风格的个人旅行游记静态网页，记录 2026 年英国旅行（Brighton → Cheltenham → Cornwall → London）。单文件、零构建、零依赖。

## 快速开始

- **预览**: 直接在浏览器中打开 `index.html`。无需开发服务器，无需构建。
- **所有代码都在 `index.html` 中**：CSS 写在 `<style>` 内，JS 写在 `<script>` 内。

## 架构

这是一个**单文件静态站点**，包含三层结构：

1. **CSS 自定义属性**（`:root`）— 定义手绘/纸质风格配色（暖色调：`--paper`、`--ink`、`--accent`、`--line` 等）
2. **数据数组**（在 `<script>` 中）— `maps`、`filters`、`days`、`checks` 驱动所有动态渲染
3. **渲染函数** — `renderFilters()`、`renderMaps()`、`renderDays()`、`renderChecks()` 从数据数组生成 HTML
4. **媒体交互** — `initRouteMotion()` 管理首页动态路线；`initCoastalScreenings()` 管理海岸影片切换、预热、键盘操作与省流量策略；`initDragonJourney()` 管理龙崽横竖双影片的近视口、空闲串行预加载

### 主要板块（HTML ID）

| 板块 | ID | 用途 |
|------|-----|------|
| 首屏 | `#top` | 落地页头，含总览拍立得卡片 |
| 概述 | `#overview` | 4 列信息卡片，解释游记设计理念 |
| 地图画廊 | `#maps` | 可筛选的 6 张手绘地图卡片网格 |
| 动态路线 | (无) | 首页动态路线视频，支持延迟加载和播放控制 |
| 海岸放映 | `#coastal-screenings` | Brighton、Seven Sisters、Cornwall 四段影片切换 |
| 精选 | (无) |  Cornwall 精选章节 |
| 旅行章节 | `#itinerary` | 按日期划分的旅行章节，侧边栏标签切换 |
| 龙崽同行 | `#dragon-journey` | 两只龙崽崽横竖双影片，含创作性意象说明与按需预加载 |
| 书签 | `#checklist` | 旅前书签（状态存在 localStorage 中） |
| 边注 | `#notes` | 4 张旅行提示卡片 |
| 灯箱 | `#lightbox` | 全屏地图查看器，支持左右切换 |

### 响应式断点

- **> 1000px**: 桌面端（完整网格布局，侧边标签栏）
- **720px – 1000px**: 平板（2 列网格，水平滚动标签）
- **< 720px**: 移动端（单列，标签栏 sticky 置顶，内容重排）
- **< 420px**: 小屏手机（进一步压缩）

## 静态资源

所有地图图片在 `assets/maps/` 目录下。每张地图有三个版本：
- `*.webp` — 卡片/缩略图展示（懒加载）
- `*-thumb.webp` — 小缩略图
- `*.png` — 全分辨率（灯箱查看）

地图文件：`overview`、`brighton`、`seven-sisters`、`cotswolds`、`cornwall`、`london`

影片与海报在 `assets/videos/` 目录下：

- `uk-itinerary-map-v1.mp4` 与 `uk-itinerary-map-v1-poster.webp` — 首页动态路线
- `brighton-pier-pebbled-beach.mp4` 与对应海报 — Brighton
- `seven-sisters-white-cliffs.mp4` 与对应海报 — Seven Sisters
- `cornwall-coastal-town-aerial.mp4` 与对应海报 — Cornwall
- `cornwall-coastal-town-fog-aerial.mp4` 与对应海报 — Cornwall 雾岸
- `dragon-companions-painted-journey.mp4` 与对应海报 — 龙崽横屏同行
- `dragon-companions-portrait-journey.mp4` 与对应海报 — 龙崽竖屏同行
- `st-ives-cornwall-anime-narrated.mp4` 与 `st-ives-cornwall-anime-poster.jpg` — St Ives 旁白动画影像

海岸影片不会在页面载入时自动播放；点击任意影片影笺后，所选影片会立即播放并循环。空闲时会按网络条件预热，`saveData`、`slow-2g` 和 `2g` 下跳过预热。影片旁的说明必须保留，明确这些是创作性视觉素材而非现场记录。

龙崽影片必须保持 `controls playsinline preload="metadata"`，不可自动播放或循环；横屏维持 `16:9`，竖屏维持 `360:487`，且以 `object-fit: contain` 完整呈现画面。`initDragonJourney()` 只在 `#dragon-journey` 接近视口（`rootMargin: 1200px`）、页面 `load` 后的浏览器空闲时间，按横屏再竖屏的顺序用 `fetch(..., { cache: 'force-cache' })` 串行完整下载，并只给尚未播放的播放器切换 Blob URL。`Save-Data`、`slow-2g`、`2g` 时跳过；网络转弱时中止；`pagehide` 时释放 Blob URL。不可把它并入首屏或海岸模块的预热。

视频替换或新增时，将对应的技术报告、视觉审查和 contact sheet 保存在 `media/grok-video/<shot>/qa/source/`，并在 README 的“媒体 QA”部分登记入口。

St Ives 影像作为独立的 `#st-ives-film` 章节放在 Cornwall 精选与旅行章节之间。它默认不自动播放，保留旁白和原生控件，并以旅途归来后的旅行 vlog 语气呈现，而非攻略式说明。页面加载完成后会在浏览器空闲时按网络条件后台预加载；`saveData`、`slow-2g` 和 `2g` 下跳过，用户开始播放后不打断当前请求。

## 编辑指南

- **新增地图**：在 `maps` 数组中添加条目 + 在 `assets/maps/` 中添加对应图片
- **新增一天行程**：在 `days` 数组中添加条目（通过 `map` 字段关联 `maps` 中的地图）
- **新增书签项**：在 `checks` 数组中添加条目
- **新增海岸影片**：在 `initCoastalScreenings()` 的 `videos` 数组中添加 MP4 与海报路径，同时在 `#coastal-screenings` 中添加选择卡片
- **新增龙崽影片**：更新 `initDragonJourney()` 的 `films` 数组与 `#dragon-journey` 中对应独立卡片；保持横竖画幅、状态区和版本参数 `?v=20260801-dragon`
- **修改样式**：CSS 从上到下组织（变量 → 基础样式 → 各板块 → 媒体查询 → 视觉秩序覆盖层 → 精细化覆盖层）
- CSS 有多层覆盖块（约 103-564 行），在基础样式之上调整组件节奏和响应式行为

## 约束条件

- 无构建系统、无打包器、无 package.json
- 所有内容必须保持在 `index.html` 中（或作为静态资源链接）
- 不依赖任何外部 CDN 或第三方库 — 完全自包含
- 文件大小很重要：这是一个直接提供的单个 HTML 文件
- 视频必须作为仓库内静态资源引用，不使用外部视频 CDN；新增视频后要检查 Pages 单文件大小限制和实际 `Content-Type`
- 龙崽 QA 记录固定在 `media/dragon-journey/painted/qa/source/` 与 `media/dragon-journey/portrait/qa/source/`；只在验收通过后登记和发布对应资源
