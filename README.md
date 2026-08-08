# UK Travel Journal · Poetic Refined

> 一册英伦手绘旅行日记

2026 年英国个人旅行游记网页，以手绘地图与旅行手账风格记录英伦南行。

## 路线

```
Brighton → Seven Sisters → Cheltenham → Cotswolds → Cornwall → London
```

## 功能

- **手绘地图画廊** — 6 张手绘旅行地图，支持筛选、点击放大浏览
- **动态路线** — 首页路线动画支持延迟加载、播放/暂停、减弱动态效果与省流量处理
- **海岸放映** — Brighton、Seven Sisters、Cornwall 四段影片，可切换播放并提供海报与键盘操作
- **龙崽同行** — 两只龙崽崽的横竖双影片页；保留完整画幅与原生控件
- **St Ives 影像札记** — 一段 2 分 43 秒的旁白旅行 vlog，作为 Cornwall 章节与 St Ives 日程之间的情绪转场；页面空闲时会按网络条件后台预加载
- **旅行章节** — 按日期分页展示每天的行程、路线、餐桌线索与温柔提醒
- **旅前书签** — 可勾选的出行清单，状态自动保存在浏览器中
- **灯箱查看器** — 全屏查看高清地图，支持左右切换
- **响应式设计** — 适配桌面端、平板、手机三种尺寸

## 使用方式

直接打开 `index.html` 即可本地预览。无需构建、无需依赖。

## 技术栈

- 纯 HTML + CSS + JavaScript 单文件
- 零依赖、零构建
- CSS 自定义属性驱动手绘/纸质风格配色
- 数据驱动的动态渲染（`maps` / `days` / `checks` 数组）

## 静态资源

```
assets/maps/
├── overview.{webp,png}        # 总览地图
├── brighton.{webp,png}        # Brighton 初见
├── seven-sisters.{webp,png}   # 白崖海岸
├── cotswolds.{webp,png}       # Cotswolds 乡村
├── cornwall.{webp,png}        # 康沃尔海岸
└── london.{webp,png}          # 伦敦终章
```

每个地图提供 `.webp` 缩略图版和 `.png` 高清原版。

视频资源位于 `assets/videos/`：

```
assets/videos/
├── uk-itinerary-map-v1.{mp4,poster.webp}             # 首页动态路线
├── brighton-pier-pebbled-beach.{mp4,poster.webp}    # Brighton 卵石与码头
├── seven-sisters-white-cliffs.{mp4,poster.webp}     # Seven Sisters 白崖
├── cornwall-coastal-town-aerial.{mp4,poster.webp}   # Cornwall 海岸小镇
├── cornwall-coastal-town-fog-aerial.{mp4,poster.webp} # Cornwall 雾岸
├── dragon-companions-painted-journey.{mp4,poster.webp} # 龙崽横屏同行
└── dragon-companions-portrait-journey.{mp4,poster.webp} # 龙崽竖屏同行
├── st-ives-cornwall-anime-narrated.mp4              # St Ives 旁白动画影像
└── st-ives-cornwall-anime-poster.jpg                # St Ives 影像海报
```

海岸影片不会在页面载入时自动播放；用户点击任意影笺后，所选影片会立即播放并循环，仍可通过原生控件暂停和调整声音。页面会在浏览器空闲时预热影片，在省流量或慢速网络下跳过预热。影片意象属于创作性视觉素材，不是现场记录，页面已保留对应说明。

“龙崽同行”中的两支影片也不会自动播放或循环，均使用原生控件、`playsinline` 和 `preload="metadata"`。只有该区域进入约 1200px 预读范围、页面完成加载且浏览器处于空闲时，页面才会按横屏、竖屏的顺序串行完整获取影片并以 Blob URL 供尚未播放的播放器使用；`Save-Data`、`slow-2g`、`2g` 会跳过，网络转弱会中止，离开页面会释放 Blob URL。预加载失败不会影响原始视频 URL 的直接播放。

## 媒体 QA

新增或替换的 Cornwall 影片保留了独立的技术和视觉验收记录：

- [CW50 Cornwall aerial 技术报告](media/grok-video/CW50-cornwall-aerial/qa/source/technical-report.md) 与 [视觉审查](media/grok-video/CW50-cornwall-aerial/qa/source/visual-review.md)
- [CW70 Cornwall fog aerial 技术报告](media/grok-video/CW70-cornwall-fog-aerial/qa/source/technical-report.md) 与 [视觉审查](media/grok-video/CW70-cornwall-fog-aerial/qa/source/visual-review.md)
- [龙崽横屏同行 QA](media/dragon-journey/painted/qa/source/)
- [龙崽竖屏同行 QA](media/dragon-journey/portrait/qa/source/)
- [ST163 St Ives 技术报告](media/grok-video/ST163-st-ives-anime-narrated/qa/source/technical-report.md) 与 [视觉审查](media/grok-video/ST163-st-ives-anime-narrated/qa/source/visual-review.md)

报告旁的 contact sheet 用于抽样核对源视频与生产压缩版本的画面一致性。视频进入 Pages 前应同时检查文件大小、音频轨道、海报匹配和线上 `Content-Type`。

## 自定义

所有数据在 `index.html` 底部的 `<script>` 中：

| 数组 | 用途 |
|------|------|
| `maps` | 地图画廊数据（图片路径、标题、标签） |
| `days` | 每日行程（日期、城市、行程、时间线） |
| `checks` | 旅前书签清单 |
| `filters` | 地图筛选标签 |

直接修改对应数组即可更新内容。

## 部署

项目已连接 Cloudflare Pages 的 Git 集成：

- 项目：`uk-travel`
- 生产分支：`main`
- 构建命令：留空（静态文件直接发布）
- 构建目录：仓库根目录
- 生产域名：<https://uk.travel.lsyzyz.fun>

推送到非 `main` 分支会生成 Pages 预览部署；合并到 `main` 后会触发生产部署。部署前请确认新增视频文件小于 Pages 的单文件限制，并验证视频 URL 返回 `video/mp4`。
