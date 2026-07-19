# 途见 tripsee

## 目标
极简旅行地图规划 PWA。主打"标记一点，发现一片"。

## 技术栈
- 地图渲染：Mapbox GL JS（开源引擎）
- 底图源：高德瓦片（国内无偏移）
- POI 发现：高德 Web API（周边搜索）
- 路径规划：高德方向 API（步行/骑行/公交/驾车）
- 前端：React 18 + TypeScript + Tailwind CSS
- 状态管理：Zustand
- 时间计算：Day.js
- 本地存储：IndexedDB（Dexie.js）
- 离线：Service Worker（Workbox）
- 打包 APP：Capacitor

## 功能
### v1 MVP
- 地图渲染 + 标记
- 点击标记 → 搜索周边景点（5km）
- 展示 POI 卡片列表
- 选择景点加入行程
- 手动拖拽排序行程
- 选择交通方式（步行/骑行/公交/驾车）
- 自动计算时间线 + 花费估算
- 行程存 IndexedDB

### v2
- 多天行程拆分
- 离线地图缓存
- 行程导出 PDF

### v3
- UGC 行程分享
- 热门路线推荐
- 酒店/门票预订外链

## API 成本
- 高德 Web API：5000 次/天免费额度，个人够用
- 无服务器成本（纯前端 PWA，静态部署）

## 部署
- 开发：Vite dev server
- 生产：GitHub Pages / Cloudflare Pages
- APP：Capacitor 打包 iOS + Android

## 文件结构
```
tripsee/
├── index.html
├── package.json
├── tsconfig.json
├── vite.config.ts
├── tailwind.config.js
├── public/
│   └── manifest.json
├── src/
│   ├── main.tsx
│   ├── App.tsx
│   ├── store.ts（Zustand 行程状态）
│   ├── db.ts（Dexie.js IndexedDB）
│   ├── components/
│   │   ├── MapView.tsx
│   │   ├── PoiList.tsx
│   │   ├── TripPlanner.tsx
│   │   ├── RouteModeSelector.tsx
│   │   └── Timeline.tsx
│   ├── services/
│   │   └── gaode.ts（高德 API 封装）
│   └── types.ts
```

## Demo 说明（v0）
当前 `index.html` 为无构建单文件 demo：CDN 加载 Mapbox GL JS 1.x + Tailwind。
- 所有 POI / 评分 / 票价为 mock 数据，代码中以 `/* TODO: replace with Gaode API */` 标注
- 高德 API key 占位符为 `__GAODE_KEY__`，集中在 `services/gaode.ts` 对应的 `GaodeService` 段落
- 行程暂存 localStorage（key: `tripsee.trip.v1`），v2 迁移 Dexie.js 时在 `db.ts` 中读取该 key 一次性导入后清除
- demo 内的 JS 分区注释（MapView / PoiList / TripPlanner / RouteModeSelector / Timeline / store / db / services）与上方文件结构一一对应，v2 拆文件时按分区迁移即可
