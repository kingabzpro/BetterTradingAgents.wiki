# Alpaca Paper Trading Plan (P2.1)

Working implementation plan for ROADMAP P2.1. Written 2026-09-27; the Alpaca
REST facts below were verified against the official docs on that date. If a
future session implements this item, follow the milestones in order: each one
names the files to touch, the checks to add, and the commit to make. Do not
start coding before reading the guardrails; they are acceptance criteria, not
suggestions.

Status: **planned, not started.** Scope decision and rationale live in
[[Roadmap]] under P2.1; this page is the step-by-step spec.

## Setting up the free Alpaca paper account

Yes, it is free. Alpaca's docs state paper trading is "free and available
to all Alpaca users"; the brokerage account itself is free to open with no
funding required, and the paper environment includes free IEX real-time
market data. Nothing is charged and paper trading never touches real
money. (The docs' own caveat, which our UI repeats: it is a simulation,
not live-trading proof.)

One-time setup, about five minutes:

1. Create a free account at https://app.alpaca.markets/signup (email
   sign-up; no deposit needed, we only use the paper environment).
2. In the dashboard, open the Paper Trading section and create a paper
   account if one does not exist. You pick the starting balance at
   creation (the standard default is $100,000); it cannot be changed
   afterwards, but paper accounts can be deleted and recreated at any
   time.
3. Generate API keys for the PAPER account from the paper section of the
   dashboard. Paper keys differ from any live-account keys; copy the
   secret immediately, it is shown only once.
4. Put them in the repo's `.env` (see [[Configuration]]):

   ```
   ALPACA_API_KEY_ID=...
   ALPACA_API_SECRET_KEY=...
   ALPACA_TRADING_ENABLED=1   # kill switch; leave 0 for read-only
   ```

5. Restart the app and open /trading: the connection card should show
   account status, equity, and buying power. "Test connection" re-checks
   on demand; a failure says whether the keys were rejected (401) or the
   kill switch is off.

The keys stay server-side in `.env` on the machine running the app. They
are never sent to the browser, never returned by an endpoint, and never
logged (guard rails in section 4).

## 0. Ground rules that bind this feature

These come from the roadmap product rules and repo conventions. Every design
decision below traces back to one of them.

- Paper accounts only. Real-money endpoints, automated submission, options,
  short selling, and background strategy execution are out of scope. There is
  no configuration that can point this adapter at the live host.
- Analyze and Place paper order are separate user actions. A recommendation
  never auto-submits; an explicit confirmation sits between them.
- Deterministic code owns money and limits. LLM output never sizes an order;
  the risk gate's `suggested_size_usd` and server-side caps do.
- No new SDK. Use the installed `httpx`; add `alpaca-py` only if the REST
  surface becomes painful.
- Credentials stay server-side, are redacted from logs and errors, and are
  never returned by any endpoint.
- Tests use a fake HTTP transport and make zero broker calls. Live paper
  verification, if any, follows the live-test isolation rules (temp DB_PATH,
  tiny notional, throwaway script, never in FAST_CHECKS).
- Client-side filtering, vanilla JS, no frameworks; page-per-feature with
  plain scripts like `history.js` / `portfolio.js`.

## 1. Verified Alpaca REST facts

Base URL: `https://paper-api.alpaca.markets` (the paper account has its own
API keys; the API spec is identical to live except order routing). Auth on
every request: headers `APCA-API-KEY-ID` and `APCA-API-SECRET-KEY`.

Endpoints this feature uses (all under the base URL):

| Call | Purpose |
|---|---|
| `GET /v2/account` | equity, cash, buying_power, status, trading_blocked |
| `GET /v2/positions` | open positions with qty, avg_entry_price, current_price, market_value, unrealized_pl, unrealized_plpc |
| `POST /v2/orders` | place order; returns the order object immediately |
| `GET /v2/orders?status=open&limit=50` | list orders for reconciliation views |
| `GET /v2/orders:by_client_order_id` | idempotent state recovery by our ID |
| `DELETE /v2/orders/{order_id}` | cancel; 204 if accepted, 422 if no longer cancelable |
| `GET /v2/account/portfolio/history?period=1M&timeframe=1D` | equity timeseries for the performance card |

`POST /v2/orders` body fields used here: `symbol`, exactly one of `qty` /
`notional` (each up to 9 decimal points; notional is a dollar amount), `side`
(`buy`/`sell`), `type` (`market`/`limit`/...), `time_in_force`
(equity values: `day`, `gtc`, `opg`, `cls`, `ioc`, `fok`), `extended_hours`
(bool; only valid with `limit` + `day`/`gtc`), and `client_order_id`
(client-assigned unique ID, returned unchanged on every order object).

Order statuses: `new`, `accepted`, `pending_new`, `accepted_for_bidding`,
`partially_filled`, `filled`, `done_for_day`, `canceled`, `expired`,
`replaced`, `pending_cancel`, `pending_replace`, `stopped`, `rejected`,
`suspended`, `calculated`. Terminal for our purposes: `filled`, `canceled`,
`expired`, `rejected`. An order is cancelable until it reaches `filled`,
`canceled`, or `expired`.

Rate limit: 200 calls/min across the trading APIs, per account (paper and
live are separate). On `429`, stop and retry after `X-RateLimit-Reset`; the
headers `X-RateLimit-Limit` / `-Remaining` / `-Reset` ride on every response.

Error codes to map: `400` invalid request, `401` bad credentials, `403`
(insufficient buying power, account blocked, forbidden), `404` unknown
asset/order, `422` unprocessable (bad TIF/type combo, market closed,
not shortable), `429` rate limited.

Paper-fill limitations the UI must disclose (link to
https://docs.alpaca.markets/us/docs/paper-trading ): fills only when
marketable, no queue position, order quantity not checked against NBBO
liquidity, no dividends, simplified market impact. Paper results are a
simulation, never live-trading proof.

## 2. Architecture in this repo

New module `app/broker.py`, modeled on `app/watchlist.py`: SQLite persistence
for the order lifecycle plus a thin async httpx adapter. It owns three things:
the HTTP wrapper, the local `broker_orders` table, and the submission guard
rails. Nothing else imports httpx for broker work.

Config additions in `app/config.py` (env, all optional; feature is dormant
until keys exist):

```
ALPACA_API_KEY_ID          # paper key id
ALPACA_API_SECRET_KEY      # paper secret
ALPACA_TRADING_ENABLED     # kill switch, default 0 = no submissions
ALPACA_MAX_ORDER_USD       # default 10000, per-order notional cap
ALPACA_MAX_ORDERS_PER_DAY  # default 20
ALPACA_MAX_DECISION_AGE_HOURS  # default 72, stale research cannot order
```

The paper base URL is a module constant, not config. If `ALPACA_BASE_URL` is
set and its host is not `paper-api.alpaca.markets`, `app.broker.init()`
raises at startup: the adapter refuses to run against any other host. This is
what makes "paper only" structural rather than a promise.

Pydantic models in `app/models.py`: `BrokerStatus`, `BrokerAccount`,
`BrokerPosition`, `BrokerOrderRequest`, `BrokerOrder`, mirroring the naming
and Field style of the existing models.

Pages: a new `/trading` page (`static/trading.html`, `static/js/trading.js`,
`static/css/trading.css`, plain script like `history.js`) with a "Trading"
nav link added to every page. The order action itself lives on the analysis
result card, next to the existing portfolio/watch actions, because that is
where the decision it trades is. Once a paper account is connected it
becomes the primary portfolio (section 6): the Portfolio page shows the
Alpaca account and the local demo ledger drops to a labeled backup.

## 3. Data model

```sql
CREATE TABLE IF NOT EXISTS broker_orders (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    client_order_id TEXT NOT NULL UNIQUE,
    alpaca_order_id TEXT,
    run_id TEXT NOT NULL,
    ticker TEXT NOT NULL,
    side TEXT NOT NULL CHECK (side IN ('buy', 'sell')),
    notional REAL NOT NULL,
    order_type TEXT NOT NULL DEFAULT 'market',
    time_in_force TEXT NOT NULL DEFAULT 'day',
    status TEXT NOT NULL,             -- pending_submit | unknown | Alpaca statuses
    decision TEXT,                    -- final call at submission time
    confidence REAL,
    decision_as_of TEXT,
    filled_qty REAL,
    filled_avg_price REAL,
    error TEXT,
    origin TEXT NOT NULL DEFAULT 'decision' CHECK (origin IN ('decision', 'replay')),
    local_position_id INTEGER,      -- set on origin='replay' rows
    created_at TEXT NOT NULL DEFAULT (datetime('now')),
    updated_at TEXT NOT NULL DEFAULT (datetime('now'))
);
```

The Alpaca account, positions, and equity curve are the source of truth and
are fetched fresh on every API read; the local table exists only for orders
this app placed and the decision linkage, which Alpaca does not store.
The local positions table gains a `replay_client_order_id TEXT` column
(same ALTER pattern `app/portfolio.py` already uses) so a replayed
position is marked and cannot be replayed twice.

## 4. Submission contract (the safety core)

`async def submit_order(run_id, ticker, side, notional) -> BrokerOrder` in
`app/broker.py`. Server-side validation, in order, all before any HTTP call:

1. Kill switch: `ALPACA_TRADING_ENABLED` must be on; keys must exist; the
   account must be `ACTIVE` with `trading_blocked` false.
2. Ticker passes `^[A-Z0-9.\-]{1,10}$`.
3. `run_id` resolves in run history with a result for `ticker`; the final
   decision must match the side (`BUY` -> buy, `SELL` -> sell; `HOLD` is
   rejected with a clear message, never traded).
4. `SELL` requires an existing long paper position in that symbol, and the
   notional is capped at its market value (no shorting through this feature).
5. Decision freshness: `as_of` of the result is within
   `ALPACA_MAX_DECISION_AGE_HOURS`, else `409` "research too old to trade".
6. Notional: `1 <= notional <= ALPACA_MAX_ORDER_USD`.
7. No duplicate: an active (non-terminal) order for the same
   `run_id + ticker + side` returns `409`.
8. Daily cap: fewer than `ALPACA_MAX_ORDERS_PER_DAY` non-rejected orders
   today.

Idempotency, which the roadmap acceptance tests explicitly: generate
`client_order_id = "bta-" + uuid4()` and INSERT the row with status
`pending_submit` BEFORE the HTTP call. All retries reuse it. A timeout or
connection error after submit sets the local status to `unknown` and the only
recovery is `GET /v2/orders:by_client_order_id` - never a blind second POST.
Every response path (accepted, rejected, timeout) updates the row from the
order object: `alpaca_order_id`, `status`, `filled_qty`, `filled_avg_price`.

Order placement defaults (decided; change only if the user objects):
`type=market`, `time_in_force=day`, `extended_hours=false`, notional taken
from the risk gate's `suggested_size_usd` and editable in the review step.
Notional (dollar) orders avoid share rounding and match how the risk gate
already speaks.

Error mapping, one function `_map_broker_error(status_code, body) -> str`:
`401` -> "check the ALPACA API keys", `403`/`422` -> pass Alpaca's message
through, `429` -> "rate limited, try again shortly", timeouts -> "order state
unknown, refreshing". Log HTTP status and error code only; never log request
bodies, keys, or Authorization headers. The feature's own client errors keep
the repo's HTTPException conventions.

## 5. API surface (app/main.py)

| Endpoint | Behavior |
|---|---|
| `GET /api/broker/status` | `{configured, enabled, paper_url}`; no credentials echoed |
| `GET /api/broker/account` | mapped `BrokerAccount`; 503 with a setup hint when unconfigured |
| `GET /api/broker/positions` | mapped list of `BrokerPosition` |
| `POST /api/broker/orders` | body `{run_id, ticker, side, notional, confirm}`; `confirm` must be `true` else `400`. Calls `submit_order` |
| `GET /api/broker/orders?limit=50` | local rows, newest first; non-terminal rows are reconciled by client_order_id first |
| `DELETE /api/broker/orders/{client_order_id}` | cancel via Alpaca by `alpaca_order_id`; 422 passthrough when no longer cancelable |
| `POST /api/broker/replay` | body `{position_id}`; replays one open local position as an origin=replay order; idempotent per position |
| `GET /api/broker/equity?period=1M` | passthrough of portfolio/history for the performance card |

Reconciliation on read: for each local non-terminal row, fetch by
client_order_id and update; bounded by the 200/min limit (a page of 50 rows
is well within it).

## 6. UI slices

Result card (analysis page): for a non-error BUY (and SELL when a paper
position exists), a "Paper order" button in the actions row opens an inline
review step: symbol, side, notional (prefilled from `suggested_size_usd`),
order type and TIF stated as fixed text, buying power, reference-price
timestamp, and "exposure after" from `GET /api/broker/status`. The place
button stays disabled until an "I reviewed this order" checkbox is checked.
After placement: an inline status line with a link to `/trading`. HOLD cards
get no button. While a paper account is connected, the BUY card's primary
action is the paper order; "Add to Demo Portfolio" moves to a secondary
position with its demo label, so the two ledgers are never confused.

`/trading` page sections, top to bottom: paper-mode banner ("Paper trading
via Alpaca. Simulated fills; not live-trading proof." + limitations link);
connection card (status, kill-switch notice when submissions are disabled,
Connect/settings hint when unconfigured); account summary cards (equity,
cash, buying_power, last P&L); equity curve as a small inline SVG polyline
(reuse the `price-chart` visual language; every mark also stated as text);
positions table (ticker, qty, avg entry, current, value, unrealized P&L with
the shared pnl-green/pnl-red classes); orders table (time, ticker, side,
notional, status chip, filled avg price, cancel button on non-terminal,
"View decision" link to `/?run=...`); performance card (per filled order:
return since fill and alpha vs SPY using `get_closes_between`).

Unconfigured state is a first-class citizen: the page renders with an
explanation of which env vars to set and a "Test connection" button that hits
`GET /api/broker/account`.

Portfolio page takeover (once connected): a banner ("This portfolio now
lives in your Alpaca paper account" + link to /trading) and the summary
cards switch to paper numbers: cash, equity, positions value, and last
P&L from `/v2/account`, positions from `/v2/positions` with the shared
pnl-green/pnl-red classes. The local demo ledger collapses into a clearly
labeled "Local backup (demo, not traded)" section; its add/import and CSV
controls keep working exactly as before, so offline use loses nothing.
With no paper account configured the page renders exactly today's view.

Replaying the local portfolio into the paper account: from the backup
section, each open local position gets a "Replay in paper account"
action, plus one "Replay all" button. For each position the replay places
a market/day notional BUY equal to the position's current live value,
with `origin='replay'` and a `bta-replay-{position_id}` client_order_id
persisted before the HTTP call, so a repeated click or a timeout retry
cannot double-order (the same mechanism as decision orders). A replayed
position is stamped with its client_order_id and its button goes away.
Skipped positions (over the per-order cap, daily cap reached, rejected by
Alpaca) are reported in a summary with the reason, never silently
dropped.

Disclosed before confirming: replay fills at the live simulated price, so
the paper cost basis will differ from the local entry price, and demo
cash is not transferable: only open long positions replay, and the paper
account keeps its own starting balance. This replay is the migration path
behind the roadmap's direction that the paper account becomes the primary
feedback loop; the local history is never erased.

## 7. Milestones (implement in this order)

M1 - Read-only foundation
- Files: `app/config.py`, `app/models.py`, `app/broker.py` (http wrapper,
  `account()`, `positions()`, `connection_test()`, host guard),
  `app/main.py` (status/account/positions endpoints), `app/main.py` startup
  init.
- Check: `scripts/check_paper_trading.py` offline scenarios: auth headers
  sent, account/positions mapping, unconfigured -> 503 with hint, secrets
  absent from every payload.
- Wire into `FAST_CHECKS` in `app/cli.py`.
- Commit: "Add Alpaca paper account connection, read-only (P2.1 M1)"

M2 - Submission with review step
- Files: `app/broker.py` (DDL, `submit_order`, guard rails, error mapping,
  cancel), `app/main.py` (POST/DELETE endpoints), `static/js/render.js`
  (review step on the card), `static/css/analysis.css`.
- Check additions: happy submit persists client_order_id first; timeout
  then reconcile-by-client-id never issues a second POST; 403/422/429
  mapping; HOLD rejected; SELL without position rejected; stale decision
  409; notional and daily caps; kill switch; duplicate 409.
- Commit: "Add paper order submission with review step (P2.1 M2)"

M3 - Trading page and lifecycle
- Files: `static/trading.html`, `static/js/trading.js`,
  `static/css/trading.css`, nav links on all pages, `app/main.py` (orders
  list with reconcile-on-read).
- Check additions: orders table renders statuses; cancel calls DELETE;
  decision links resolve; banner text present.
- Commit: "Add trading page with order lifecycle (P2.1 M3)"

M4 - Portfolio switch and local replay
- Files: `static/portfolio.html`, `static/js/portfolio.js`,
  `static/css/portfolio.css` (paper-primary view, Local backup section,
  replay actions), `app/broker.py` (`replay_position`, origin column,
  position stamping), `app/portfolio.py` (replay marker ALTER),
  `app/main.py` (POST /api/broker/replay), `static/js/render.js`
  (primary BUY action flips to Paper order while connected).
- Check additions: replay persists the client_order_id and stamps the
  position; a repeated replay issues no second POST; oversized positions
  are skipped and reported; the portfolio page renders paper data when
  connected and the legacy view when not.
- Commit: "Make the paper account the primary portfolio with replay (P2.1 M4)"

M5 - Performance loop
- Files: `app/broker.py` (`equity()`, per-order return helpers),
  `app/main.py` (equity endpoint), `static/js/trading.js` (curve, alpha
  columns), reuse `get_closes_between` for SPY comparison.
- Check additions: equity mapping; filled-order return math; alpha vs SPY
  on fake closes.
- Commit: "Add paper trading performance loop (P2.1 M5)"

M6 - Hardening and docs
- Files: redaction audit across `app/broker.py`, portfolio-switch and
  replay documentation, banner/kill-switch polish,
  wiki updates: [[API]] (new endpoints), [[Configuration]] (env vars),
  [[Architecture]] (broker module), [[Roadmap]] (mark P2.1 complete with a
  shipped-as paragraph, same pattern as P1.6).
- Optional live verification (manual, not in checks): temp `DB_PATH`, paper
  keys from the environment, one SPY market order at the minimum notional,
  confirm the fill appears, then close the position. Throwaway script.
- Commit: "Harden and document Alpaca paper trading (P2.1 M6)"

## 8. Testing rules

- All broker HTTP goes through one `_request()` helper so tests can inject
  an `httpx.MockTransport` by constructing the client with it; no test ever
  hits the network.
- Browser smoke (`scripts/check_browser_smoke.py`) runs without Alpaca keys:
  assert the trading page renders its unconfigured state, nav link present,
  result cards unaffected, every button named, 320 px reflow. For the
  connected-path smoke, monkeypatch `app.broker` functions the same way
  `runs.analyze_ticker` is patched today.
- Keep the new check in `FAST_CHECKS` fast: no sleeps, no polling loops.

## 9. Acceptance checklist (from the roadmap, made concrete)

- A duplicate HTTP retry cannot place a second order (proved by the
  timeout-then-reconcile check).
- Partial fills update `filled_qty` and `filled_avg_price` in the local row
  and the orders table UI.
- A rejected order never becomes a position anywhere in the UI.
- Kill switch set -> submission endpoints return disabled errors, banner
  states it, account reads still work.
- Credentials never appear in any API response, log line, or error message
  (asserted in the offline check).
- After a restart, orders/positions/performance reconcile from Alpaca and
  every filled order still links to its originating run.
- Paper-fill limitations are disclosed on the trading page.
- With a connected account the Portfolio page shows paper cash, equity,
  and positions as the primary view and the local ledger is visibly
  labeled as a demo backup; with no account the page is unchanged.
- Replaying a position twice cannot place two orders (proved by the
  fake-transport check), and replayed orders carry origin=replay so they
  stay distinguishable from decision orders.
- Replay respects the per-order and daily caps: oversized positions are
  reported as skipped with the reason.
- All controls work at 320 px and with a keyboard; FAST_CHECKS and browser
  smoke pass with broker fakes and with no keys configured.

## 10. Explicit non-goals

Live trading of any kind; short selling; options or crypto; limit/stop order
types beyond the documented defaults (add later only if a real need shows
up); background order polling or websockets; portfolio auto-rebalancing;
letting the LLM decide size or timing; deleting the local demo portfolio
(replay moves its open trades into the paper account, but the local
history is kept as the offline fallback).
