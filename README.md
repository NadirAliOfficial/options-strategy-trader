**Options Trading Algorithm**

*Brief description*
This repository provides a Python implementation of an options trading strategy that operates on 5‑minute price candles. It connects to Interactive Brokers TWS, identifies trigger candles based on a wick‑break pattern, sizes positions to a fixed USD amount, and manages trades with take‑profit and stop‑loss orders.

**Options Trading Algorithm**

This repository implements a strategy based on 5-minute stock price candles, executing options orders via Interactive Brokers TWS.

## Features
- Ignores the first 15 minutes of trading
- Trades only between 07:45 and 10:00 MST
- Identifies a trigger candle and confirms entry on a wick-break pattern
- Positions sized to $10,000 per trade in next-day expiration options < $1 OTM
- Take profit at 10% (sell 90%), hold 10% until EOD or 10% SL
- IB TWS integration with clean code and basic logging

## Requirements
- Python 3.8+
- `ib_insync`, `pandas`, `pytz`, `schedule`

## Installation
```bash
pip install ib_insync pandas pytz schedule
```

## Configuration
Edit the `CONFIG` section in `strategy.py` for symbol and IB connection parameters.

## Usage
```bash
python strategy.py
```

## Output
```bash
Trigger found at: 2025-04-21 07:20:00+00:00

Contract sizing tests:
  Price = 2.5 → Contracts = 40
  Price = 0 → Contracts = 0
  Price = -1 → Contracts = 0

```
<!-- updated: 2026-06-13 -->

## Project Structure
- `.gitignore` – standard Python ignore patterns
- `LICENSE` – MIT license for the project
- `README.md` – this documentation file
- `requirements.txt` – minimal Python dependencies
- `strategy.py` – main script implementing the trading logic

## License
This project is licensed under the MIT License (see `LICENSE`).
