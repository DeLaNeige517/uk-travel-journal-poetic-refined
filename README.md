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
- **海岸放映** — Brighton、Seven Sisters、Cornwall 三段影片，可切换播放并提供海报与键盘操作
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
└── cornwall-coastal-town-aerial.{mp4,poster.webp}   # Cornwall 海岸小镇
```

海岸影片不会自动播放；用户选择影片后可自行控制播放与声音。页面会在浏览器空闲时预热影片，在省流量或慢速网络下跳过预热。影片意象属于创作性视觉素材，不是现场记录，页面已保留对应说明。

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
