# tradingview_AI-BOT

Trading AI Bot（Red 清單：HSI1!、700、9988）——用 TradingView 上 **TL+CTX 8.5** 同 **Context Indicators V9.1** 嘅 Dashboard 數據（1H / 4H / 1D / 1W / 1M），按固定規則做 4 步分析：

1. **走勢**：綜合評分 · 5-Phase EMA · M2 趨勢線 → 上升 / 跌勢 / 轉勢
2. **波幅空間**：1D / 1W / 1M 波幅(1)、波幅(2) 同 H/L 推算位
3. **動能**：MACD★ · MACD % · RSI(5) · RSI★
4. **2R 2S**：由 1D 圖 R1–R5 / S1–S5 揀

另附 **TradingView 原版 Dashboard**（三個表格，照原本文字同顏色）。

- 網頁：`index.html`（單一檔案，直接用瀏覽器打開）
- 更新數據：網頁底「更新數據」有 Console script，喺 TradingView 網頁版執行後貼返 JSON 入網頁

> 只係將指標數據按固定規則整理，唔係投資建議。
