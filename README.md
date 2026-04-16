# Trader Sentiment Analysis

## Objective
Provide a data-driven view of trader behavior under changing market sentiment using historical trade records and the Fear & Greed index. The analysis focuses on how risk appetite, leverage use, trade frequency, and performance differ on Fear vs Greed days.

## Methodology
1. Load the Fear & Greed index and historical trade dataset from the `data/` folder.
2. Clean and normalize timestamps to a common daily date field.
3. Aggregate trade data at the account-day level and compute daily metrics:
   - PnL, win rate, loss rate, and profit factor
   - trade count and average notional size
   - leverage proxy and directional bias
   - segment behavior for leverage, frequency, and consistency
4. Compare account behavior across sentiment regimes and trader segments.

## Key Findings
- **Fear days show higher aggregate returns and greater risk-taking.** Traders post higher mean daily PnL and use more leverage on Fear days than on Greed days.
- **High-leverage traders are most active during Fear regimes.** These accounts trade at much higher frequency under Fear, indicating a bias toward exploiting volatility rather than avoiding it.
- **Frequent traders retain the strongest edge across sentiment.** Frequent traders outperform infrequent traders in both Fear and Greed, with the gap widening under Fear.
- **Inconsistent traders generate the largest returns but also the highest volatility.** This suggests a behavioral profile of high conviction and position-sizing variability, especially in extreme sentiment periods.
- **Greed compresses risk appetite.** Trade frequency and leverage both decline in Greed, showing that traders generally reduce exposure during complacent market conditions.

## Strategy Recommendations
- **Apply sentiment-specific leverage controls.** Use tighter leverage caps for high-leverage accounts during Fear periods to preserve upside while limiting tail risk.
- **Prioritize frequent execution with disciplined risk controls.** Allocate capital to frequent traders, but enforce stronger stop-loss and volatility constraints for inconsistent profiles.
- **Monitor sentiment-driven behavior shifts.** Treat Fear regimes as environments where active firms may increase exposure, while Greed regimes warrant a more defensive posture.

## How to Run the Project
1. Install dependencies if needed:
   ```bash
   pip install pandas matplotlib seaborn
   ```
2. Place the datasets in the `data/` folder:
   - `fear_greed_index.csv`
   - `historical_data.csv`
3. Launch the notebook:
   ```bash
   jupyter notebook notebook.ipynb
   ```
4. Run the notebook cells in order to reproduce the data cleaning, feature engineering, and sentiment comparison analysis.
