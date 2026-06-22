# Sniper-Quant: Dual-Stream Market Ingestion & Execution Engine

An event-driven, low-latency algorithmic trading framework designed to eliminate execution lag by decoupling macro statistical modeling from micro-structural real-time tick triggers. Built with Python `asyncio` and `websockets`, this engine processes high-throughput live data streams from the Binance exchange and implements memory-cached threshold evaluations.

## 🏗️ System Architecture & Engineering Highlights

* **Isolated Compute / Microsecond Reflex Trigger:** To solve the standard retail bottleneck of thread-blocking calculation lag, this system decouples concerns. Heavy matrix manipulations (Pandas DataFrames, rolling standard deviations, EMAs, and MACD matrices) execute strictly once per minute on candle rollovers. The resulting technical levels are cached in global memory, allowing the live tick loop to run rapid, sub-millisecond numeric evaluations on a raw data stream.
* **Concurrent Dual-Stream Ingestion:** Implements a single unified multi-stream WebSocket connector via asynchronous coroutines to pipe both high-speed price transaction tickers and Order Book Depth (top 5 bid/ask levels updated at 100ms intervals) concurrently.
* **Instantaneous Hydration Backfill:** Bypasses the traditional 25-minute warmup delay. Upon initialization, the engine executes a synchronous HTTP REST query to backfill historical klines, populating lookback arrays immediately so the mathematical model is completely armed from the very first incoming WebSocket tick.
* **Microstructural Liquidity Shielding:** Includes an order book imbalance filter that acts as a defensive shield during volatile flushes. It evaluates real-time buyer-to-seller volume ratios (`bids_depth >= asks_depth * 1.5`) right at the breach threshold to protect capital from catching toxic downward trends.
* **Dynamic Volatility Risk Brackets:** Replaces static profit/loss targets with localized market context by utilizing a rolling Average True Range (ATR) calculation to auto-scale stop-losses and take-profits, ensuring clear risk boundaries relative to asset volatility.

## 📁 Repository Structure

```text
├── data_engine/
│   ├── main.py             # System orchestrator and async event loop
│   ├── connectors.py       # Asynchronous Dual-Stream WebSocket connector
│   ├── strategy.py         # Warmup manager, global caching layer, and sniper math
│   └── sim_execution.py    # Local paper trading, PnL math, and Excel sync pipeline
├── config/
│   └── settings.yaml       # Asset pairs, allocation metrics, and core parameters
├── requirements.txt        # Production dependency manifest
└── README.md
