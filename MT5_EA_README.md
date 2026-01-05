## MT5 Expert Advisor: `EA_MA_Crossover_Risk.mq5`

This is a simple MetaTrader 5 Expert Advisor that trades a **moving average crossover** with basic protections:
- One position per symbol (filtered by **Magic Number**)
- Optional **risk-based lot sizing** (risk % of equity) or fixed lots
- Optional **SL/TP** in points
- Optional **max spread** filter
- Optional **trailing stop**
- Optional **trading hours** filter (server time)
- Optional **trade only on new bar**

### Install / Compile
1. Open **MetaEditor** (from MT5: Tools → MetaQuotes Language Editor).
2. Create a new EA file named `EA_MA_Crossover_Risk.mq5` (or copy this file into):
   - `MQL5/Experts/`
3. Compile it (F7). Fix any broker-specific filling mode issues if your broker disallows FOK.

### Run
1. In MT5, open a chart for the symbol you want to trade.
2. Drag the EA onto the chart.
3. Enable **Algo Trading**.
4. Adjust inputs:
   - **InpMagicNumber**: unique per EA instance
   - **InpTimeframe**: `PERIOD_CURRENT` to use the chart timeframe
   - **InpFastMAPeriod / InpSlowMAPeriod**: crossover settings
   - **InpRiskPercent**: set > 0 to size by risk; set <= 0 to use **InpFixedLots**
   - **InpStopLossPoints / InpTakeProfitPoints**: 0 disables each
   - **InpMaxSpreadPoints**: 0 disables spread filter
   - **InpUseTrailingStop** and trailing inputs
   - **InpUseTimeFilter** and hour range inputs

### Notes / Customization
- This EA uses **closed bars** to detect MA crosses (bars 1 and 2), which helps reduce intrabar noise.
- Risk sizing depends on symbol tick value/size as reported by the broker; if that info is missing, it falls back to fixed lots.

