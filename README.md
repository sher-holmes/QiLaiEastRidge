# 奇萊東稜 五日縱走路線頁面

GPS 實測數據製作的靜態路線頁面，可直接部署至 GitHub Pages。

## 部署方式

1. GitHub → **New repository**（設為 Public）
2. 上傳 `index.html`
3. Settings → Pages → Branch: **main** / (root) → Save
4. 約 1 分鐘後上線：`https://<你的帳號>.github.io/<repo名稱>`

## 功能

- 五日全程海拔剖面（GPS 實測）
- 互動式地圖（Leaflet.js）
  - 底圖可切換：國土測繪 / OpenStreetMap / 衛星影像
  - GPS 軌跡分色顯示（五日各色）
  - 營地與百岳標記
- 每日卡片：高程數據、地形說明、路段地圖

## 資料來源

- 軌跡：Garmin MapSource GPS 實測（2022）
- 底圖：國土測繪中心 EMAP5、OpenStreetMap contributors
- 頁面由 Claude (Anthropic) 根據 GPX 資料自動生成
