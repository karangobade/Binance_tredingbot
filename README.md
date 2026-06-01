# Binance Futures Testnet – Trading Bot

A clean, production-grade Python CLI application that places **Market**, **Limit**, and **Stop-Limit** orders on the Binance Futures USDT-M Testnet.

---

## Project Structure

```
trading_bot/
├── bot/
│   ├── __init__.py          # Package marker
│   ├── client.py            # Binance REST client (signing, HTTP, error handling)
│   ├── orders.py            # Order placement logic (market / limit / stop-limit)
│   ├── validators.py        # Input validation (raises ValueError on bad input)
│   └── logging_config.py   # Rotating file + console log setup
├── cli.py                   # Argparse CLI entry point
├── logs/
│   ├── market_order_sample.log
│   └── limit_order_sample.log
├── README.md
└── requirements.txt
```

---

## Setup

### 1. Prerequisites

- Python 3.8+
- A Binance **Futures Testnet** account

### 2. Clone / download the project

git clone https://github.com/<your-username>/trading_bot.git
cd trading_bot

### 3. Create a virtual environment (recommended)


python -m venv .venv
source .venv/bin/activate        # Linux / macOS
.venv\Scripts\activate.bat       # Windows


### 4. Install dependencies


pip install -r requirements.txt


### 5. Create Testnet API credentials

1. Visit [https://testnet.binancefuture.com](https://testnet.binancefuture.com)
2. Log in with your GitHub account (or create one).
3. Go to **API Key** → **Generate HMAC_SHA256 Key**.
4. Save the **API Key** and **Secret Key** shown — the secret is only displayed once.

### 6. Set credentials as environment variables


# Linux / macOS
export BINANCE_API_KEY="your_api_key_here"
export BINANCE_API_SECRET="your_api_secret_here"

# Windows (PowerShell)
$env:BINANCE_API_KEY="your_api_key_here"
$env:BINANCE_API_SECRET="your_api_secret_here"


Alternatively, pass them directly via `--api-key` / `--api-secret` flags (less secure).

---

## Running Examples

### Market BUY


python cli.py --symbol BTCUSDT --side BUY --type MARKET --quantity 0.001


### Market SELL


python cli.py --symbol ETHUSDT --side SELL --type MARKET --quantity 0.01


### Limit BUY (price below market to sit in the order book)


python cli.py --symbol BTCUSDT --side BUY --type LIMIT --quantity 0.001 --price 60000


### Limit SELL (price above market)


python cli.py --symbol BTCUSDT --side SELL --type LIMIT --quantity 0.001 --price 70000


### Stop-Limit BUY *(bonus order type)*

The order triggers when the market price reaches `--stop-price`, then executes as a limit order at `--price`.


python cli.py \
  --symbol BTCUSDT \
  --side   BUY     \
  --type   STOP_LIMIT \
  --quantity  0.001 \
  --price     95000 \
  --stop-price 96000


### Adjust console verbosity


python cli.py --symbol BTCUSDT --side BUY --type MARKET --quantity 0.001 --log-level DEBUG


---

## Sample Output

```
────────────────────────────────────────────────────────────
  ORDER REQUEST SUMMARY
────────────────────────────────────────────────────────────
  Symbol      : BTCUSDT
  Side        : BUY
  Order Type  : MARKET
  Quantity    : 0.001
────────────────────────────────────────────────────────────

────────────────────────────────────────────────────────────
  ORDER RESPONSE
────────────────────────────────────────────────────────────
  Order ID          : 4751823
  Symbol            : BTCUSDT
  Side              : BUY
  Type              : MARKET
  Status            : FILLED
  Orig Qty          : 0.001
  Executed Qty      : 0.001
  Avg Price         : 67842.30
  Time in Force     : GTC
  Client Order ID   : web_abc123
────────────────────────────────────────────────────────────
```
  ✔  MARKET order placed successfully!


