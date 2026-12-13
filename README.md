# 抖動實驗室 Dithering Lab

半色調／誤差擴散／有序抖動實驗室，單一 `index.html`、無外部相依。

## 功能
- 內建測試圖案：類照片風景、灰階漸層、放射漸層、正弦波紋、抽象肖像、彩色漸層條；亦可上傳圖片（僅本機處理）
- 演算法：純閾值、Floyd–Steinberg、Atkinson、Bayer 2×2/4×4/8×8 有序抖動、半色調網點
- 色盤：1-bit、灰階 4/8/16 階、Game Boy 四色、復古 8 色、原色 8 色
- 閾值、Bayer 大小、網點格距、誤差擴散強度、解析度可調
- 原圖／結果並排、五種演算法並排比較、平均亮度與顏色數統計、PNG 下載

## 技術
核心函數以純 RGBA 像素陣列運作，透過 `window.__app` 暴露供測試
（`floydSteinberg`、`atkinson`、`bayerDither`、`halftone`、`thresholdDither`、`bayerMatrix`、`generatePattern` 等）。
