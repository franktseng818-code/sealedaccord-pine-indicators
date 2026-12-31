# SealedAccord SMC Suite

[sealedaccord_smc.pine](sealedaccord_smc.pine) · Pine Script v6

## What it draws

This overlay marks swing and internal market structure (BOS and CHoCH), order blocks, fair value gaps, equal highs and lows, and liquidity sweeps. Optional premium and discount zones show where price sits within the current swing range.

It marks setups on confirmed bars using one of three trigger modes and draws an entry, a stop level and three target levels with risk/reward boxes. A panel summarizes the current structure and setup. The script defines alerts for new setups and for TP1 or stop-level hits. It does not place orders.

Pivots are confirmed only after the selected number of bars to their right, so newly confirmed structure labels and zones are anchored back to earlier bars. If a bar reaches both the stop and a target, the script treats the stop as having been reached first.

## Inputs

| Group | Settings |
|---|---|
| Market Structure | Swing length (default 20), internal length (default 5), close or wick confirmation, and structure line and label visibility. |
| Order Blocks | Bullish and bearish blocks, maximum per side (default 5), mitigation by close or wick, display of mitigated blocks, and full-candle or body-only zones. |
| Fair Value Gaps | Visibility, minimum size (default 0.15 × ATR), maximum per side (default 6), extension and fill condition. |
| Liquidity | Equal highs and lows, tolerance (default 0.10 × ATR), sweep markers and the number of markers kept. |
| Premium / Discount | Show premium, discount and equilibrium zones (off by default). |
| Signal & Trade Setup | Conservative, Balanced (default) or Aggressive trigger mode; pullback memory, cooldown, stop buffer, minimum stop distance, three target multiples (1.5R, 2.5R, 4R), setup duration, drawing visibility and finished-setup history. |
| HUD Panel & Style | Panel visibility, position and size; bullish, bearish and accent colors. |

## Add to TradingView

1. Open [sealedaccord_smc.pine](sealedaccord_smc.pine) and copy its entire contents.
2. Open a chart on TradingView and open the **Pine Editor**.
3. Create a new indicator script, replace the template with the copied code, and save the script.
4. Select **Add to chart**. Use the indicator's settings to adjust the inputs.
5. To receive alerts, create an alert on the chart, choose this indicator as the condition, and use **Once per bar close**.

## 繁體中文

複製 `.pine` 檔的全部內容，在 TradingView 圖表開啟 **Pine 編輯器**，建立新的指標腳本並貼上、儲存，再按 **新增到圖表**。可從指標設定調整上述參數。

---

For research and education only, not investment advice. Trading involves risk.
