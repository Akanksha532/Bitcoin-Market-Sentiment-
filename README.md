## Bitcoin Market Sentiment vs Trader Behavior (Hyperliquid)

#### Objective

The goal of this project is to analyze how Bitcoin market sentiment (Fear/Greed Index) affects trader behavior and performance on Hyperliquid.

Specifically, I wanted to understand:

- Does trader profitability change during Fear vs Greed?

- Do traders change their behavior depending on market sentiment?

- Are some types of traders more sensitive to sentiment changes?

- Can we extract simple strategy rules from these patterns?

Datasets Used :
1️ Bitcoin Fear & Greed Dataset

Columns:

timestamp

value

classification

date

2️ Hyperliquid Trader Dataset

Trade-level data including:

Account

Size USD

Closed PnL

Direction

Timestamp

Fee

Trade ID
and other execution-related fields.

Part A — Data Preparation
Steps Performed

1. Removed duplicate trades using Trade ID

2. Converted timestamps into daily date format

3. Filtered invalid trades (Size USD > 0)

4. Created a position_type column (Long/Short) using Direction

5. Created daily trader-level features:

    - daily_pnl

    - win_rate

    - trade_count

    - avg_trade_size

6. Merged daily trader data with sentiment classification

7. Final dataset: 686 trader-day observations

This ensured that sentiment and trading activity were aligned at a daily level.

Part B — Key Findings
1️ Performance vs Sentiment
- Average Daily PnL

- Highest during Fear (~₹1242)

- Positive during Extreme Fear (~₹660)

- Negative during Greed (~₹-30)

This shows that traders performed better during fearful market conditions compared to greedy market conditions.

Interestingly:

Win rate was highest during Greed (44.8%)

But average PnL was negative

This suggests that during Greed, traders win more frequently but lose larger amounts when wrong.

2️ Behavioral Changes
- Trade Frequency

- Highest during Fear (5.28 trades/day)

- Lower during Greed (~3.8 trades/day)

- Average Trade Size

- Largest during Fear (~₹8588)

- Smaller during Greed (~₹6736)

- Long Bias (Long Ratio)

- Fear: ~69% Long positions

- Greed: ~44% Long positions

This shows that traders become more bullish and more active during Fear regimes, possibly buying dips.

3️ Trader Segmentation
- Frequent vs Infrequent Traders

    - Frequent traders:

        - Fear: ₹2595 avg daily PnL

        - Greed: -₹161 avg daily PnL

    - Infrequent traders:

        - Smaller but more stable returns

This suggests active traders benefit more from volatile Fear markets but struggle during Greed.

- High vs Low Volatility Traders

    - High volatility traders:

        - Fear: ₹2307 avg daily PnL

        - Greed: -₹67 avg daily PnL

- Low volatility traders:

Stable but low returns across all regimes

This indicates that aggressive strategies are highly dependent on market sentiment.

Statistical Validation

A Welch’s t-test was conducted to compare daily PnL between Fear and Greed regimes.

Results:

t-statistic = 1.67

p-value = 0.0955

The result is marginally significant at the 10% level, suggesting moderate evidence that sentiment affects profitability, though variability in financial returns reduces strong statistical certainty.

🎯 Strategy Recommendations

Based on the findings:

 1. Increase Activity During Fear

Active traders perform significantly better during Fear regimes.
Trading strategies could increase participation during such periods.

 2. Reduce Risk During Greed

Since profitability turns negative during Greed despite high win rates:

Reduce position size

Tighten stop-loss levels

Limit aggressive trading strategies

## Conclusion

This analysis shows that market sentiment has a measurable impact on trader behavior and profitability.

Fear regimes appear to create better opportunities for active and high-risk traders, while Greed regimes reduce profitability and increase downside risk.

Incorporating sentiment as a regime filter may improve trading performance and risk management.