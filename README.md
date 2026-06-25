# Trump Trade Signal — LLM-Powered Political Sentiment Trading

> NLP pipeline that reads Donald Trump's posts on X (Twitter), uses an LLM to classify their market impact, generates trading signals, and backtests them on crypto (BTC, ETH) and US equities (SPY, sectors).

---

## Motivation

Political statements — especially from high-profile figures like Donald Trump — have a measurable and immediate impact on financial markets. This project builds a systematic, data-driven pipeline to:

1. **Detect** market-relevant posts in real time
2. **Classify** their sentiment and the assets they impact
3. **Generate** actionable trading signals
4. **Validate** those signals through rigorous backtesting

This is what quantitative hedge funds (Renaissance, Two Sigma, Citadel) do with alternative data. This project is an open-source implementation of that concept.

---

## Pipeline Architecture

```
X (Twitter) API  →  collect posts from @realDonaldTrump
        │
        ▼
LLM Classifier (Claude Haiku)
    ├── Topic       : economy / trade / crypto / geopolitics / other
    ├── Sentiment   : bullish / bearish / neutral
    ├── Assets      : BTC, ETH, SPY, DXY, sector ETFs...
    └── Confidence  : 0.0 → 1.0
        │
        ▼
Signal Generator
    ├── Rule: bullish crypto + confidence > 0.7  → BUY  BTC/ETH
    ├── Rule: bearish trade policy               → SHORT SPY / BUY DXY
    └── Rule: confidence < 0.4                  → NO TRADE
        │
        ├── [Backtest mode]   Historical tweets + OHLCV prices
        │       └── Metrics: Sharpe ratio, max drawdown, win rate, PnL
        │
        └── [Live mode]       Real-time signal on new posts
                ├── Crypto   → Binance
                └── Equities → Alpaca
```

---

## Features

| | Feature | Detail |
|---|---|---|
| 🤖 | **LLM classification** | Claude Haiku reads each post and extracts structured signal data |
| 📊 | **Full backtest** | Tested on historical Trump tweets matched with market prices |
| 📈 | **Performance metrics** | Sharpe ratio, max drawdown, win rate, annualized return |
| ⚡ | **Live signal** | Real-time execution on Binance (crypto) and Alpaca (equities) |
| 🎯 | **Confidence filter** | Only trades when LLM confidence exceeds threshold |
| 🔒 | **Secure credentials** | All API keys in `.env` — never hardcoded |

---

## Project Structure

```
trump-trade-signal/
├── src/
│   ├── classifier.py         # LLM tweet classifier (Claude Haiku)
│   ├── signal_generator.py   # Sentiment → trading signal rules
│   ├── backtester.py         # Historical backtest engine
│   ├── collector.py          # X API tweet collector
│   └── live_trader.py        # Live execution (Binance + Alpaca)
├── data/
│   └── tweets_historical.csv # Historical Trump tweets for backtesting
├── notebooks/
│   └── analysis.ipynb        # Results visualization and analysis
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md
```

---

## LLM Classification Schema

Every post is analyzed by Claude Haiku and returns a structured JSON:

```json
{
  "actionable":  true,
  "topic":       "trade_policy",
  "sentiment":   "bearish",
  "assets":      ["SPY", "DXY", "BTC"],
  "direction":   { "SPY": "short", "DXY": "long", "BTC": "neutral" },
  "confidence":  0.82,
  "reasoning":   "Tariff announcement historically negative for equities"
}
```

---

## Signal Rules

| Condition | Signal |
|---|---|
| Bullish crypto + confidence ≥ 0.70 | BUY BTC and/or ETH |
| Bearish crypto + confidence ≥ 0.70 | SELL / SHORT BTC and/or ETH |
| Bullish equities + confidence ≥ 0.70 | BUY SPY or sector ETF |
| Bearish trade policy + confidence ≥ 0.70 | SHORT SPY, BUY DXY |
| Confidence < 0.40 | NO TRADE |

---

## Backtest Results *(coming soon)*

| Metric | Crypto | Equities |
|---|---|---|
| Annualized Return | — | — |
| Sharpe Ratio | — | — |
| Max Drawdown | — | — |
| Win Rate | — | — |
| Total Trades | — | — |

*Results will be updated once backtesting is complete.*

---

## Setup

### 1. Clone and install

```bash
git clone https://github.com/Younesbenzouai/trump-trade-signal.git
cd trump-trade-signal
pip install -r requirements.txt
```

### 2. Configure credentials

```bash
cp .env.example .env
```

| Key | Where to get it |
|---|---|
| `ANTHROPIC_API_KEY` | [console.anthropic.com](https://console.anthropic.com/) |
| `X_BEARER_TOKEN` | [developer.twitter.com](https://developer.twitter.com/) |
| `BINANCE_API_KEY` / `SECRET` | [binance.com → API Management](https://www.binance.com/en/my/settings/api-management) |
| `ALPACA_API_KEY` / `SECRET` | [alpaca.markets](https://alpaca.markets/) |

### 3. Run

```bash
# Backtest on historical data
python src/backtester.py

# Live signal mode
python src/live_trader.py
```

---

## Tech Stack

`Python 3.11` · `anthropic` · `tweepy` · `pandas` · `yfinance` · `python-binance` · `alpaca-trade-api` · `matplotlib` · `backtrader`

---

## Disclaimer

This project is for research and educational purposes. It does not constitute financial advice. Use at your own risk.

---

## Author

**Younes Benzouai**
Analyst | MSc Applied Finance, UQAM | CFA Candidate

[GitHub](https://github.com/Younesbenzouai) · [LinkedIn](https://linkedin.com/in/younesbenzouai)
