# tradingview_AI-BOT

Trading AI Bot（測試：NDX、TSLA、AVGO、NVDA、MU（Green 清單）；HSI、HSI1!、700、9988（Red 清單））——用 TradingView 上 **TL+CTX 8.5** 同 **Context Indicators V9.1** 嘅 Dashboard 數據（1H / 4H / 1D / 1W / 1M），按固定規則做 4 步分析：

1. **走勢**：綜合評分 · 5-Phase EMA · M2 趨勢線 → 上升 / 跌勢 / 轉勢
2. **波幅空間**：1D / 1W / 1M 現時波幅、波幅(1)、波幅(2)，向上 / 向下空間以 H / L 減現價嘅差值顯示
3. **動能**：MACD★ · MACD % · RSI(5) · RSI★
4. **N 個 R / S（3–8，預設 8）**：揀波幅(1) 或波幅(2) 做空間 → 1M 揀 2R 2S、1W 同 1D 各揀 3R 3S（喺空間內、最接近現價）→ 再揀最接近現價嘅 N 個，標籤例如 `[M] EMA 150 : 22618.47`

另附 **TradingView 原版 Dashboard**（三個表格，照原本文字同顏色）。

- 網頁：`index.html`（單一檔案，直接用瀏覽器打開）
- 更新數據（網頁底「更新數據」）：
  - 手機：複製「書籤碼」加入瀏覽器書籤，喺 TradingView 圖表頁撳書籤，完成後撳「開啟 Trading AI Bot」自動載入
  - 電腦：Chrome Console 執行 script，貼返 JSON 入網頁

> 只係將指標數據按固定規則整理，唔係投資建議。
