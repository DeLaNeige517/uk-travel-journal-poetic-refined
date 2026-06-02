# UK Travel Journal · Poetic Refined

> 一册英伦手绘旅行日记

2026 年英国个人旅行游记网页，以手绘地图与旅行手账风格记录英伦南行。

## 路线

```
Brighton → Seven Sisters → Cheltenham → Cotswolds → Cornwall → London
```

## 功能

- **手绘地图画廊** — 6 张手绘旅行地图，支持筛选、点击放大浏览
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

## 自定义

所有数据在 `index.html` 底部的 `<script>` 中：

| 数组 | 用途 |
|------|------|
| `maps` | 地图画廊数据（图片路径、标题、标签） |
| `days` | 每日行程（日期、城市、行程、时间线） |
| `checks` | 旅前书签清单 |
| `filters` | 地图筛选标签 |

直接修改对应数组即可更新内容。
