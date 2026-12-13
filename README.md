# 三角套利實驗室（triangular-arbitrage）

互動式教學網站：真實實作外匯三角套利的 bid/ask 迴圈計算——由 EUR/USD、GBP/USD 兩條美元腿合成隱含 EUR/GBP 交叉價，與市場交叉價比較，檢測兩個方向的套利迴圈並計算扣價差與手續費後的利潤。單一 `index.html`、無任何外部相依，全部在本機運算。所有報價皆為模擬數字，頁面有明確標示與「非投資建議」聲明。

## 功能
- 三個報價（EUR/USD、GBP/USD、EUR/GBP 交叉）皆可自由調整，含報價合法性檢查（bid < ask）
- 隱含交叉匯率（bid/ask 正確合成：賣 EUR 經 USD 換 GBP 用 EUR/USD bid ÷ GBP/USD ask）、偏離 bps、隱含 vs 市場價差、無套利區間檢查
- 順時針／逆時針兩迴圈毛倍率、扣費淨倍率、損益；起始資金與每腿手續費（bps）可調
- 最佳迴圈逐步交易明細（每腿成交匯率、投入、換得、手續費、扣費後金額）
- 損益兩平手續費：毛利存在時算出每腿費用上限
- 情境預設：交叉價偏貴、偏便宜、公平定價、隨機模擬報價（seedable）
- 套利壓力收斂模擬：每輪套利交易流把交叉價推向隱含價，圖表顯示缺口衰減與累計利潤，停在無套利區間而非零缺口

## 使用方式
直接用瀏覽器開啟 `index.html` 即可（或部署到 GitHub Pages）。

## 技術筆記
- 迴圈 A 倍率 = `(1/EURUSD ask) × EURGBP bid × GBPUSD bid`；迴圈 B = `(1/GBPUSD ask) × (1/EURGBP ask) × EURUSD bid`；兩者乘積等於三組 bid/ask 比值乘積 < 1，故不可能同時獲利
- 無套利條件：交叉 bid ≤ 隱含 ask 且交叉 ask ≥ 隱含 bid（區間重疊）
- 收斂模擬簡化：只讓交叉匯率調整（美元腿假設流動性深），頁面已誠實標示；同時成交、無滑價、無額度上限
- `window.__app` 暴露 `impliedCross`、`loopGross`、`analyze`、`fairCross`、`simulateConvergence`、`randomQuotes`、`mulberry32` 等核心函數供測試

## 免責聲明
本網站為教育與學習用途的互動示範，**非投資建議**，不構成任何買賣外匯或金融商品的推薦。所有匯率皆為模擬數字，非即時市場報價；模型經過簡化，與真實交易環境有重大差異。外匯交易具高度風險，可能損失全部本金。
