
# Practical Footprint Analysis: Bid, Ask and Delta on NQ Futures

**Project:** TradingTech Lab  
**Category:** Practical Research  
**Platform:** ATAS X  
**Instrument:** Nasdaq 100 Futures (NQ)  
**Chart timeframe:** 1 minute  
**Research level:** Beginner

## 1. Research Objective

The purpose of this research is to understand how Bid Volume, Ask Volume, and Delta can be interpreted using a Footprint chart.

This study uses a chart captured from ATAS X to demonstrate basic Order Flow analysis.

The objective is educational. It is not intended to generate trading signals or predict future market movements.

## 2. Chart Overview

The example uses an NQ Futures Footprint chart.

The chart displays:
- Bid Volume at individual price levels.
- Ask Volume at individual price levels.
- Delta information.
- Volume distribution.
- Session statistics.

![NQ Footprint Chart - ATAS X](nq-footprint-bid-ask-example.png)

*Figure 1. NQ Futures Footprint chart captured from ATAS X.*

## 3. Understanding Bid and Ask Volume

Bid Volume represents the volume of trades executed at the Bid.

Ask Volume represents the volume of trades executed at the Ask.

In general:

- Higher Ask Volume indicates more aggressive buying activity.
- Higher Bid Volume indicates more aggressive selling activity.

These values help traders examine the interaction between buyers and sellers at different price levels.

However, volume alone does not establish future price direction.

## 4. Delta Calculation

Delta measures the difference between Ask Volume and Bid Volume.

Formula:

Delta = Ask Volume - Bid Volume

A positive result indicates more volume executed at the Ask.

A negative result indicates more volume executed at the Bid.

## 5. Practical Data Observation

Two examples can be read from the statistics displayed in the ATAS screenshot.

| Metric | 04:57 | 04:58 |
|---|---:|---:|
| Ask Volume | 137 | 135 |
| Bid Volume | 71 | 98 |
| Delta | +66 | +37 |
| Total Volume | 208 | 233 |
| Delta / Volume | 32% | 16% |

### Example 1: 04:57

Ask Volume = 137

Bid Volume = 71

Delta = 137 - 71 = +66

The positive Delta indicates that aggressive buying volume exceeded aggressive selling volume by 66 contracts.

### Example 2: 04:58

Ask Volume = 135

Bid Volume = 98

Delta = 135 - 98 = +37

Delta remained positive, but the difference between Ask and Bid became smaller.

## 6. Comparing the Two Observations

Between the two displayed candles:

- Ask Volume decreased by 2 contracts.
- Bid Volume increased by 27 contracts.
- Delta decreased by 29 contracts.
- Total Volume increased by 25 contracts.

This observation suggests that the relative buying advantage became smaller in the second candle.

However, positive Delta remained present.

This does not independently confirm a bearish reversal or a bullish continuation.

Additional information about price movement, market structure, liquidity, and subsequent trading activity would be required.

## 7. Important Limitations

Footprint analysis has several limitations:

1. Positive Delta does not guarantee upward price movement.
2. Negative Delta does not guarantee downward price movement.
3. High volume does not automatically indicate strong institutional buying or selling.
4. Historical chart observations cannot guarantee future market behavior.
5. Data quality and feed updates must be checked before drawing conclusions.

The original chart also displayed a delayed market-data update warning at the time of capture.

Therefore, this example should be treated as a historical chart observation rather than verified live market data.

## 8. Research Conclusions

This practical exercise demonstrates how Bid Volume, Ask Volume, and Delta can be used to examine market activity.

The comparison between the two candles shows that Delta can change even when both candles maintain positive values.

The main lesson is that Order Flow analysis requires context.

Traders should combine volume information with price behavior and market structure rather than interpreting a single indicator independently.

## 9. Future Research

The next research stage will investigate:

- Footprint Imbalance.
- Absorption and price reaction.
- Cumulative Volume Delta.
- Relationships between Delta and price movement.
- Differences between aggressive orders and resting liquidity.

## Disclaimer

This research is an educational project.

It does not provide financial advice, trading signals, or guaranteed trading results.

All observations are based on the displayed historical chart example.

---

**Author:** Vlkay  
**Repository:** TradingTech Lab  
**Status:** Initial practical research
