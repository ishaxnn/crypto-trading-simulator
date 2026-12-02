# Crypto Trading Simulator

A backend-first paper-trading platform for simulated spot trading with live cryptocurrency market data. Users receive a virtual balance, follow supported markets, submit simulated buy and sell orders, and review portfolio performance and trade history.

> **Paper trading only:** this project simulates orders. It does not place exchange orders, hold real assets, or provide financial advice.

## Project status

This repository currently contains the project scaffold and technical specification. The application modules are planned; implementation will be added in the milestones below.

## Planned stack

- Java and Spring Boot
- Spring Web and Spring Security with JWT authentication
- MySQL for accounts, holdings, trades, and ledger history
- Redis for latest market quotes and short-lived market data
- Spring WebSocket with STOMP for live updates to clients
- Binance public market streams as the first market data provider, behind a provider interface so another source can be added later

Exact framework versions and operational limits should be selected when the Maven project is initialized and checked against the current provider documentation.

## Repository layout

```text
.
├── README.md
├── Crypto_Trading_Simulator_Technical_Specification.docx
├── docs/                                # Design notes and future API documentation
└── backend/
    └── src/
        ├── main/
        │   ├── java/com/cryptosim/simulator/
        │   │   ├── account/             # Virtual wallet and account state
        │   │   ├── auth/                # Registration, login, and token handling
        │   │   ├── common/              # Shared errors, validation, and utilities
        │   │   ├── config/              # Security, persistence, Redis, and WebSocket config
        │   │   ├── leaderboard/         # Portfolio ranking and ranking queries
        │   │   ├── market/
        │   │   │   ├── adapter/         # Exchange/provider-specific clients
        │   │   │   ├── api/              # Public market REST endpoints
        │   │   │   ├── model/            # Normalized ticker and candle models
        │   │   │   ├── service/          # Quote cache and market data orchestration
        │   │   │   └── websocket/        # STOMP broker and market broadcasts
        │   │   ├── portfolio/            # Holdings, valuation, and PnL queries
        │   │   ├── trade/                # Order validation and paper execution
        │   │   └── watchlist/            # User watchlist operations
        │   └── resources/
        │       ├── application.yml       # Runtime configuration (to be added)
        │       └── db/migration/          # Versioned database migrations
        └── test/java/com/cryptosim/simulator/
            ├── account/                  # Account and balance tests
            ├── market/                   # Provider/cache tests
            └── trade/                    # Execution and concurrency tests
```

The `.gitkeep` files preserve empty directories until implementation files are added. They can be removed as each package gains source code.

## Core design

The first release is a modular monolith. MySQL is the durable source of truth for user and trading records. Redis holds the latest market quotes and bounded cache data. A market data adapter normalizes upstream exchange messages before the rest of the application consumes them.

```text
Exchange market feed -> Market data adapter -> Redis quote cache
                                             -> STOMP market topic -> Web client

Web client -> REST API -> Trade service -> MySQL transaction
                                      -> Account, holdings, trade, and ledger updates
```

Keep the provider-specific code inside `market/adapter`. Trade execution must use a server-side quote, never a price supplied by the browser.

## Planned features

1. User registration, login, and JWT-protected endpoints.
2. Virtual USDT wallet and portfolio summary.
3. Paper market buys and sells with trade history and an append-only ledger.
4. Exchange market feed, historical candles, Redis quote cache, and STOMP broadcasts.
5. Watchlists, chart indicators, and portfolio PnL.
6. Leaderboard with a documented ranking formula.

## Financial correctness rules

- Use `BigDecimal` in Java and `DECIMAL` columns in MySQL for money, prices, and quantities. Do not use `float` or `double` for financial values.
- Define scale and rounding rules for each currency and market before implementing orders.
- Execute account, holding, trade, and ledger changes in one database transaction.
- Lock or version account and holding records so simultaneous orders cannot spend or sell the same balance twice.
- Make order requests idempotent so a retry cannot execute a duplicate trade.
- Reject orders when the quote is missing or older than the configured freshness limit.
- Record the quote timestamp used by each simulated execution.
- Choose and consistently apply a cost-basis rule; average cost is the proposed initial rule.

## Initial API outline

Base path: `/api/v1`

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/auth/register` | Create a user and initialize a virtual wallet |
| `POST` | `/auth/login` | Authenticate and issue an access token |
| `GET` | `/market/tickers` | Read latest supported quotes |
| `GET` | `/market/candles` | Read historical OHLCV candles |
| `GET` | `/portfolio` | Read the authenticated user's portfolio and PnL |
| `POST` | `/trades` | Execute a simulated buy or sell |
| `GET` | `/trades` | Read the authenticated user's trade history |
| `GET` | `/watchlist` | Read the authenticated user's watchlist |
| `PUT` / `DELETE` | `/watchlist/{symbol}` | Add or remove a supported market |
| `GET` | `/leaderboard` | Read rankings under the published ranking rules |

Planned STOMP destinations:

- `/topic/market/{symbol}` for public market updates.
- `/user/queue/portfolio` for private account updates after a committed trade.

All private requests must derive the user identity from the authenticated token. Never trust a user ID supplied in the request body to authorize account access.

## Local development setup

The runnable application and database setup have not been created yet. Once the Spring Boot Maven project and local MySQL/Redis services are added, this section should include the exact prerequisites and commands. Do not commit real credentials or signing keys; keep local secrets in environment variables or an untracked local configuration file.

## Decisions to settle before implementing orders

- Starting virtual balance and quote currency.
- Supported exchange/provider, markets, and candle intervals.
- Buy input as quote spend and sell input as base quantity (proposed defaults).
- Fee rate, precision, rounding mode, and dust handling.
- Quote freshness limit and any slippage/deviation guard.
- Cost-basis method and realized PnL definition.
- Leaderboard formula, time period, and profile visibility.

See [the technical specification](./Crypto_Trading_Simulator_Technical_Specification.docx) for the fuller requirements, data model, security, non-functional targets, acceptance criteria, and delivery plan.
