# Competitive Trading Platform

**[Open the live app](https://competitive-trading-platform.vercel.app/)** · [Build a trading bot](docs/BOT_API.md) · [Run the engine locally](#run-the-engine-locally)

Competitive Trading Platform is a real-time trading simulator you can play in your browser. Practice solo or join a 10-minute multiplayer match. Everyone starts with 100,000 in virtual cash. Trade fictional stocks and try to finish with the most valuable portfolio.

**Vercel** hosts the React and TypeScript web app. **Render** runs the C++20 matching engine and HTTP API. The server tracks portfolios in real time and updates Elo ratings after each match. You can also write a Python bot that trades through the same API as the web app.

## Try your first trade

1. Sign in, choose **Solo Alpha Lab**, and click **Enter room**. The simulator supplies buy and sell orders, so you can start without other players.
2. Select **NOVA**. In **Order Ticket**, choose **Buy** and **Market**, set the quantity to **1**, and click **Submit**.
3. In **Account**, check **Recent Fills** for the price you paid and **Positions** for the share you now own.

## Compete with other players

Choose **Aurora Competitive** and join a lobby for 10, 15, or 20 players. Each lobby has its own market. The countdown starts when the lobby is at least half full. If you're switching from solo play, click **Exit** and wait one minute before joining.

When time runs out, the server adds your remaining cash to the value of your shares at their last traded prices. That total determines your rank. The platform ranks manual traders and bots separately and updates their Elo ratings after each match.

## How orders match

An order book lists outstanding buy and sell orders. The engine gives buyers the lowest available sell price and sellers the highest available buy price. At the same price, the oldest order takes priority. This rule is called **price-time priority**.

In the [C++ demo](examples/demo.cpp), a buyer wants 12 shares and will pay at most 101 per share.

| Sell price | Shares available | Shares bought | Shares left for sale |
| ---: | ---: | ---: | ---: |
| 100 | 10 | 10 | 0 |
| 101 | 5 | 2 | 3 |

The limit of 101 is a ceiling. The buyer pays 100 for the first 10 shares and 101 for the last two, averaging **100.167** per share.

## How the platform works

| Component | Responsibility |
| --- | --- |
| [Web app](web/src/main.tsx) | React and TypeScript display live orders, trades, cash, and positions. Clerk handles sign-in. |
| [C++ HTTP server](apps/api_server.cpp) | Verifies sessions, runs timed matches, and checks that players have enough cash or shares before accepting orders. Clients receive updates through HTTP long polling. |
| [Matching engine](src/orderbook.cpp) | Maintains a book per symbol with integer prices and a queue at each price. A mutex protects each book when multiple threads submit orders. |
| [PostgreSQL](docs/DEPLOY_API.md) | The server keeps active markets in memory. With PostgreSQL enabled, it records events and replays them on startup to restore orders, sessions, and accounts. |

The engine supports limit, market, immediate-or-cancel, and fill-or-kill orders. Traders can cancel or replace open orders. The engine prevents a trader from matching against their own orders.

## Run the engine locally

The demo and tests need a C++20 compiler and GNU Make. They run without a server, database, or account. On Windows with MinGW, use `mingw32-make` in place of `make`.

```sh
git clone https://github.com/minhcool/competitive-trading-platform.git
cd competitive-trading-platform
make demo
make test
```

The demo prints `Filled 12 at average price 100.167` and shows the three shares still for sale at 101.

### Engine performance

Run `make perf` to benchmark the [in-memory engine](benchmarks/perf_orderbook.cpp). The table shows median throughput across seven runs on an AMD Ryzen AI 9 HX 370 with GCC 15.1 on Windows (`-O2 -DNDEBUG`). The benchmarks exclude HTTP and database work.

| Workload | Operations per run | Operations per second |
| --- | ---: | ---: |
| Add limit orders that stay on the book | 10,000 | 421,900 |
| Submit orders from four threads to one book | 8,000 | 313,980 |
| Cancel orders by ID | 5,000 | 1,642,845 |
| Replace open orders | 5,000 | 1,016,880 |

## Run the full app locally

The following commands use PowerShell on Windows. Install the OpenSSL development libraries for MinGW and Node.js 22.12 or later. Use the public keys from a single Clerk application for both terminals.

**Terminal 1** — Set `CLERK_JWT_KEY` to the contents of your Clerk JWT public key file and start the API on port 8080.

```powershell
$env:CLERK_JWT_KEY = Get-Content -Raw -LiteralPath "path\to\clerk-public-key.pem"
mingw32-make api
```

**Terminal 2** — From the repository root, install the web dependencies and set your Clerk publishable key.

```powershell
cd web
npm ci
$env:VITE_CLERK_PUBLISHABLE_KEY = "pk_test_replace_me"
npm run dev
```

Open [the local console](http://127.0.0.1:5173). The default local build keeps state in memory. For persistence, use the [Docker build with PostgreSQL](docs/DEPLOY_API.md) and set `DATABASE_URL`.

## Developer guides

- [C++ order book API](docs/API.md) and [HTTP endpoints](docs/HTTP_API.md)
- [Bot authentication and trading](docs/BOT_API.md) with a [Python example](examples/simple_bot.py)
- [Website configuration](docs/WEBSITE.md) and [API deployment](docs/DEPLOY_API.md)
- [Engine tests](tests/test_orderbook.cpp) and [lobby tests](tests/test_api_lobbies.ps1). Run `mingw32-make api-test` on Windows to test lobbies, authentication, and server controls.
