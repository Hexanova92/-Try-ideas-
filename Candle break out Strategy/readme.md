# 📈 Candle Breakout Strategy

A TradingView trading strategy based on **candle breakout price action**.
This repository contains the strategy and screenshots showing its setup, signals, and examples.


---

## 🎯 Strategy Overview

The **Candle Breakout Strategy** looks for price breaking important candle levels and attempts to identify potential continuation moves.

### Main Concept

```text
Previous Candle
      │
      ▼
 ┌───────────┐
 │   Candle  │
 │           │
 │   HIGH    │ ← Breakout Above
 │───────────│
 │   BODY    │
 │───────────│
 │   LOW     │ ← Breakout Below
 └───────────┘
      │
      ▼
Breakout Confirmation
      │
      ▼
Potential Trade
```

The strategy focuses on:

* 📌 Candle high/low breakout
* 📌 Price action
* 📌 Breakout confirmation
* 📌 Bullish breakout opportunities
* 📌 Bearish breakout opportunities
* 📌 Stop-loss management
* 📌 Take-profit opportunities

---

# 🖼️ Strategy Screenshots

## Screenshot 1

![Candle Breakout Strategy - Screenshot 1](Img/Screenshot%202026-08-11%20215327.png)

---

## Screenshot 2

![Candle Breakout Strategy - Screenshot 2](Img/Screenshot%202026-08-11%20215353.png)

---

## Screenshot 3

![Candle Breakout Strategy - Screenshot 3](Img/Screenshot%202026-08-11%20215505.png)

---

## Screenshot 4

![Candle Breakout Strategy - Screenshot 4](Img/Screenshot%202026-08-11%20215813.png)

---

## Screenshot 5

![Candle Breakout Strategy - Screenshot 5](Img/Screenshot%202026-08-11%20215854.png)

---

## Screenshot 6

![Candle Breakout Strategy - Screenshot 6](Img/Screenshot%202026-08-11%20220042.png)

---

# 📊 Trading Logic

### 🟢 Bullish Breakout

A bullish setup occurs when price breaks above the relevant candle high.

```text
        🚀 BUY
          ▲
          │
──────────┼──────────  Candle High
          │
       ┌─────┐
       │     │
       │     │
       └─────┘
```

### 🔴 Bearish Breakout

A bearish setup occurs when price breaks below the relevant candle low.

```text
──────────┼──────────  Candle Low
          │
       ┌─────┐
       │     │
       │     │
       └─────┘
          │
          ▼
        🔻 SELL
```

---

# ⚙️ Strategy Components

| Component        | Description                        |
| ---------------- | ---------------------------------- |
| 🕯️ Candle       | Identifies the reference candle    |
| 📈 High Breakout | Detects bullish breakout           |
| 📉 Low Breakout  | Detects bearish breakout           |
| 🟢 Buy Signal    | Generated after bullish conditions |
| 🔴 Sell Signal   | Generated after bearish conditions |
| 🛑 Stop Loss     | Used to control downside risk      |
| 🎯 Take Profit   | Used to capture potential profit   |

---

# 📸 Image Gallery

All screenshots are stored inside the `Img` folder.

> **Important:** Keep the `Img` folder in the same directory as `readme.md`.
> If you rename or move the images, the image links in this README must also be updated.

---

# ⚠️ Risk Disclaimer

This strategy is provided for **educational and research purposes only**.

Trading financial markets involves substantial risk. Past performance does not guarantee future results.

Always backtest the strategy and use proper risk management before considering live trading.

---

## ⭐ Repository

**Candle Breakout Strategy**

📁 Strategy
📁 Screenshots
📄 Documentation

---

### 👨‍💻 Author

**Iranna Hukkeri**

---

## 📌 Notes

This repository can be expanded with:

* Strategy source code
* Backtest results
* Entry rules
* Exit rules
* Risk management rules
* TradingView screenshots
* Performance statistics
* Future strategy improvements
