# Key Liquidity & Session Levels

[key_liquidity_session_levels.pine](key_liquidity_session_levels.pine) · Pine Script v6

## What it draws

This overlay draws previous-day and previous-week highs and lows, marks liquidity sweeps, and shades the Asia, London and New York sessions in UTC. It also connects nearby swing highs and lows as equal-high and equal-low liquidity pools. A dashboard shows the current session and the distance to each level. Alerts are available for level sweeps and taken liquidity pools. Display text can be switched between English, Traditional Chinese and Simplified Chinese.

Previous-day levels appear on charts below the daily timeframe, and previous-week levels appear on charts below the weekly timeframe. Equal highs and lows appear only after the required pivot bars have confirmed them.

## Inputs

| Group | Settings |
|---|---|
| Language / 語言 | English (default), 繁體中文, 简体中文. Settings titles and alert names remain in English. |
| Key Levels | Show or hide previous-day levels, previous-week levels and sweep markers. |
| Sessions (UTC) | Enable each session and set its hours. Defaults: Asia 00:00–08:00, London 07:00–16:00, New York 12:30–21:00. Keep 5 sessions per market; draw session boxes on timeframes up to 60 minutes. |
| Equal Highs / Lows | Pivot length 5, ATR length 14, tolerance 0.10 × ATR, up to 150 bars between swings, 4 active pools per side. |
| Style & Dashboard | Show or hide the dashboard; choose its position (default top right) and text size. |

## Add to TradingView

1. Open [key_liquidity_session_levels.pine](key_liquidity_session_levels.pine) and copy its entire contents.
2. Open a chart on TradingView and open the **Pine Editor**.
3. Create a new indicator script, replace the template with the copied code, and save the script.
4. Select **Add to chart**. Use the indicator's settings to adjust the inputs.
5. To receive alerts, create an alert on the chart, choose this indicator as the condition, and use **Once per bar close**.

## 繁體中文

複製 `.pine` 檔的全部內容，在 TradingView 圖表開啟 **Pine 編輯器**，建立新的指標腳本並貼上、儲存，再按 **新增到圖表**。可從指標設定調整上述參數。

---

For research and education only, not investment advice. Trading involves risk.
