# SealedAccord ICT Suite

[sealedaccord_ict.pine](sealedaccord_ict.pine) · Pine Script v6

## What it draws

This overlay shades ICT killzones and Silver Bullet windows in New York time, including daylight-saving changes. It draws previous-day and previous-week highs and lows, the New York midnight open, an optional daily open, and the Asian range. It also marks liquidity sweeps, displacement-based market structure shifts (MSS), fair value gaps (FVG), inverted fair value gaps and optimal trade entry (OTE) zones between the 0.618 and 0.786 retracement levels.

In Strict mode, a setup requires a liquidity sweep, then a displacement MSS, then a retrace into an FVG or OTE zone. In Standard mode, it requires a displacement MSS followed by a retrace into an FVG. The script draws entry, stop and target levels, shows a status panel and defines alerts. It does not place orders.

Background shading is limited to intraday charts up to 1 hour. Above 1 hour, the time-window filter for setups is ignored. Swing-based events appear only after their pivots are confirmed.

## Inputs

| Group | Settings |
|---|---|
| Killzones (New York time) | Enable and adjust Asia 20:00–00:00, London 02:00–05:00, New York AM 08:30–11:00 and New York PM 13:30–16:00; toggle background shading. |
| Silver Bullet (New York time) | Enable and adjust London 03:00–04:00, New York AM 10:00–11:00 and New York PM 14:00–15:00. |
| Key Levels | Previous-day, previous-week, New York midnight open, daily open (off by default) and Asian range levels. |
| ICT Core Models | Sweeps, MSS, displacement threshold (default 0.8 × ATR), swing lengths, FVG and inverted FVG visibility and limits, and OTE zones. |
| Signal & Trade Setup | Strict (default) or Standard model; allowed time window; setup and sweep memory; cooldown; stop settings; Opposite Liquidity or Fixed R targets; drawing visibility and history. |
| HUD Panel & Style | Panel visibility, position and size; bullish, bearish and accent colors. |

## Add to TradingView

1. Open [sealedaccord_ict.pine](sealedaccord_ict.pine) and copy its entire contents.
2. Open a chart on TradingView and open the **Pine Editor**.
3. Create a new indicator script, replace the template with the copied code, and save the script.
4. Select **Add to chart**. Use the indicator's settings to adjust the inputs.
5. To receive alerts, create an alert on the chart, choose this indicator as the condition, and use **Once per bar close**.

## 繁體中文

複製 `.pine` 檔的全部內容，在 TradingView 圖表開啟 **Pine 編輯器**，建立新的指標腳本並貼上、儲存，再按 **新增到圖表**。可從指標設定調整上述參數。

---

For research and education only, not investment advice. Trading involves risk.
