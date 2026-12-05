
# Understanding Order Flow: A Beginner's Guide

**Category:** Trading Education  
**Topic:** Market Microstructure and Order Flow  
**Platform Reference:** ATAS  
**Level:** Beginner

## 1. Introduction

Order Flow is an approach to analyzing financial markets by studying executed trading activity.

Instead of focusing only on price movements, Order Flow analysis examines buying and selling activity at different price levels.

It helps traders understand how aggressive buyers and sellers interact with the market.

This guide introduces the fundamental concepts of Order Flow and explains how they can be explored using the ATAS platform.

## 2. What Is Order Flow?

Every executed trade involves a buyer and a seller.

However, the two sides do not always show the same level of urgency.

- Aggressive buyers generally execute against available selling orders at the Ask.
- Aggressive sellers generally execute against available buying orders at the Bid.

Order Flow analysis studies this activity to understand which side is showing more aggressive participation.

It is important to remember that aggressive buying or selling does not automatically mean price must move in that direction.

## 3. Four Important Concepts

### 3.1. Bid Volume

Bid Volume represents the volume of trades executed at the Bid price.

It is commonly associated with aggressive selling, where sellers execute against available buying liquidity.

### 3.2. Ask Volume

Ask Volume represents the volume of trades executed at the Ask price.

It is commonly associated with aggressive buying, where buyers execute against available selling liquidity.

### 3.3. Delta

Delta measures the difference between Ask Volume and Bid Volume.

Formula:

Delta = Ask Volume - Bid Volume

Interpretation:

- Positive Delta: More volume traded at the Ask.
- Negative Delta: More volume traded at the Bid.
- Zero Delta: Equal Ask and Bid volume.

Example:

Suppose a price level records:

- Ask Volume: 120 contracts
- Bid Volume: 85 contracts

Delta = 120 - 85 = +35

This indicates that aggressive buying volume exceeded aggressive selling volume by 35 contracts at that price level.

### 3.4. Cumulative Volume Delta (CVD)

Cumulative Volume Delta tracks the accumulated Delta over time.

It helps traders examine how aggressive buying and selling activity changes throughout a selected period.

A simplified calculation is:

CVD = Previous CVD + Current Delta

Depending on platform settings, CVD can accumulate continuously or reset at the beginning of a trading session.

## 4. Understanding Footprint Charts

A Footprint Chart displays executed trading volume at individual price levels within a candle.

Unlike a traditional candlestick chart, it provides more detailed information about trading activity inside each candle.

Common display modes include:

- Volume
- Bid x Ask
- Delta
- Volume and Delta

These modes help traders examine buying and selling activity at different prices.

### Why Is Footprint Useful?

Footprint charts can help traders:

- Compare buying and selling volume.
- Identify areas of strong trading activity.
- Observe changes in Delta.
- Study aggressive buying and selling behavior.
- Examine how price reacts to trading activity.

However, Footprint data should always be interpreted in the context of market structure and price movement.

## 5. Practical Example

Consider a hypothetical futures market.

At a particular price level:

| Metric | Value |
|---|---:|
| Ask Volume | 250 |
| Bid Volume | 160 |
| Delta | +90 |

The positive Delta indicates that more contracts were executed at the Ask than at the Bid.

However, this information alone does not confirm a bullish trading opportunity.

A trader should also examine:

- Where the activity occurs.
- How price reacts after the trades.
- Whether buying pressure is followed by upward price movement.
- Whether selling liquidity prevents further price increases.

The objective is to combine multiple pieces of market information rather than relying on one number.

## 6. Common Mistakes for Beginners

1. Assuming positive Delta always means price will rise.
2. Treating negative Delta as an automatic sell signal.
3. Ignoring important price levels and market structure.
4. Confusing executed volume with resting limit orders.
5. Using Order Flow indicators without understanding the underlying data.

Order Flow is an analytical tool, not a guaranteed prediction system.

## 7. Learning Checklist

- [ ] Understand Bid Volume.
- [ ] Understand Ask Volume.
- [ ] Calculate Delta manually.
- [ ] Understand Cumulative Volume Delta.
- [ ] Identify the main Footprint display modes.
- [ ] Practice reading Footprint charts in ATAS.
- [ ] Compare Delta with actual price movement.

## 8. References and Further Reading

The following official ATAS resources provide additional explanations:

1. [Chart Display Modes - ATAS](https://help.atas.net/en/support/solutions/articles/72000602349-chart-display-modes)

2. [Footprint Settings - ATAS](https://help.atas.net/en/support/solutions/articles/72000606631)

3. [CVD - Cumulative Volume Delta - ATAS](https://help.atas.net/en/support/solutions/articles/72000602360-cvd-cumulative-volume-delta)

4. [Cluster Statistics - ATAS](https://help.atas.net/en/support/solutions/articles/72000602624)

## 9. Disclaimer

This document is intended for educational and research purposes only.

It does not provide financial advice or guarantee trading results.

All examples are hypothetical and should not be interpreted as actual market signals.

---

**Project:** TradingTech Lab  
**Author:** Vlkay  
**Status:** Initial educational documentation
