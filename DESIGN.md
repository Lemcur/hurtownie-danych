# Orders Data Warehouse: Kimball design draft

Sources: `order-api` Postgres (`db/schema.rb`) for orders, plus **customer-account-api** (account, customer),
the **instruments service** (instrument), and **account-positions-api** (balance and position snapshots).

Diagrams are also available as PlantUML: `01_order_api_current.puml` and `02_warehouse_star_schema.puml`
(PNG renders next to them).

---

## 1. What the source actually looks like

### The order tables in order-api

| Table | What it is | Grain |
|---|---|---|
| `orders` | The order ticket: account, underlying, type, TIF, price, size, status, lifecycle timestamps, router | 1 row per order (an edit creates a **new** order) |
| `order_legs` | What is traded: symbol, instrument type, action (Buy to Open…), quantity, remaining_quantity | 1..n per order (spreads have several) |
| `order_fill_legs` | Executions: quantity, price, exchange, venue, filled_at | 0..n per leg |
| `order_events` | Audit log of state transitions | many per order |
| `routed_orders` | One row each time the order was sent to a venue | 0..n per order |
| `complex_orders` | Groups orders into OTO / OCO / OTOCO / PAIRS / BLAST | 0..1 per order |
| `order_routers` | The FIX gateways orders leave through | reference data |
| `destination_venues` (+ `destination_venue_rules`, `data_centers`) | Who a router talks to, and which orders each venue accepts | reference data |

**Not in this DB.** These are linked only by a string natural key, with no FK:
- account & customer: customer-account-api, via `orders.account_number`
- instrument: instruments service, via `orders.underlying_symbol` / `order_legs.symbol`
- balances and positions: **account-positions-api**, via `account_number` (order-api reaches it through the
  `tastyworks-balances_and_positions` gem). It has two kinds of tables:
  - *live*, overwritten in place: `account_balances`, `current_positions`
  - *snapshots*, BOD / EOD per `snapshot_date`: `account_balance_snapshots` (one row per account **per currency**:
    CAD, EUR, GBP, USD) and `position_snapshots` (one row per account per contract, with position-level Greeks)

### Findings that shape the design

1. **There is no "Partially Filled" status.** The statuses (`lib/tastyworks/api/order.rb:94`) are:
   - working: Received, Contingent, Routed, In Flight, Live, Cancel Requested, Replace Requested
   - terminal: Filled, Cancelled, Expired, Rejected, Removed, Partially Removed

   A partial fill is a *terminal* Cancelled/Expired order whose filled quantity is > 0
   (`order_legs.quantity - remaining_quantity`). The warehouse has to **derive** it.
2. **Editing an order cancels it.** The original goes `Replace Requested -> Cancelled`. A new order is created, and the two are
   linked both ways: `original.replacing_order_id = new.id` and `new.replaces_order_id = original.id`. Counting raw
   `Cancelled` therefore overstates customer cancels, so edits must be split out.
3. **Removed / Partially Removed are post-trade corrections** (trade busts and moves, done through `administrative_actions`).
   They can happen *after* an order was Filled, so an order that looks finished can still change.
4. **Industry is not in our systems for equities.** Instruments carry the listing exchange (`listed_market`),
   ETF/index flags and CUSIP. Futures carry a `market_sector`. Equity sector/industry needs an external source (see §5.4).
5. **"Venue" means three different things** (see §5.5).
6. **Orders are multi-leg.** An iron condor is one order with 4 legs on 4 option contracts, but only one underlying.
7. **Orders change for days.** A GTC order can sit Live for weeks, and its status and timestamps are updated in place.
8. **Position history is deleted after about 2 weeks.** `ReconciliationCleanupService` in account-positions-api deletes
   `position_snapshots` older than `2.weeks.ago`. Balance snapshots are not in any cleanup job found. So balances can be
   backfilled, but positions only exist from the day the warehouse starts collecting them.

---

## 2. Design decisions (Kimball's four steps)

| Step | Decision |
|---|---|
| **1. Business process** | Order placement and lifecycle: from a customer submitting a ticket until it ends filled, cancelled, expired, rejected or busted. |
| **2. Grain** | **One row per order** (`fact_order`). Every order has exactly one account, one underlying, one router and one outcome. |
| **3. Fact type** | **Accumulating snapshot.** This is Kimball's pattern for a process with a clear start, an end and milestones in between. Each order is one row that is *updated* as it reaches each milestone (received, routable, in flight, live, terminal). Lag measures (time to go live, time to fill) come for free from the milestone timestamps. |
| **4. Dimensions** | date (role-played), time of day, account, customer, instrument, route (router + venue), order profile (junk dimension), order outcome. |

**Second fact: `fact_start_of_day_balance_snapshot` (phase 2).** Account balance is a different business process,
so it gets its own fact table. It uses Kimball's third fact type, the **periodic snapshot**: one row per account per
trade date, holding that day's start-of-day (BOD) balances. It shares `dim_account`, `dim_customer` and `dim_date`
with `fact_order`. That shared set is what lets you match each order to the balance its account had that morning
(see §5.8).

**Third fact: `fact_start_of_day_position_snapshot` (phase 2).** This is the same pattern for holdings: one row per
account per contract per trade date, from `position_snapshots` BOD. It also shares `dim_instrument`, so you can see
what the account already held in the underlying it was trading (see §5.9). `current_positions` is *not* used.
It is live state with no history, and the BOD snapshot is the daily copy of it.

**Alternatives considered**
- *Leg grain.* This gives contract detail (strike, expiry), but every order count then needs `COUNT(DISTINCT order_id)`,
  and order-level numbers (commission, the net price of a spread) have to be split across legs. It is deferred to the optional `fact_fill`.
- *Transaction fact on `order_events`.* This is good for "cancel requests per minute", but answering "what % filled" means
  rebuilding each order's state in every query. The accumulating snapshot does that rebuild once, in ETL.

---

## 3. Diagram 1: order-api today (main tables only)

Solid lines are real ids/FKs in order-api. Dotted lines are string keys pointing into another service (no FK, no guarantee).

```mermaid
erDiagram
    ORDERS ||--|{ ORDER_LEGS : "has 1..n"
    ORDER_LEGS ||--o{ ORDER_FILL_LEGS : "filled by 0..n"
    ORDERS ||--o{ ORDER_EVENTS : "lifecycle log"
    ORDERS ||--o{ ROUTED_ORDERS : "sent to venue"
    COMPLEX_ORDERS |o--o{ ORDERS : "groups OTO/OCO/OTOCO"
    ORDERS |o--o| ORDERS : "replaces (edit)"
    ORDER_ROUTERS |o--o{ ORDERS : "carries"
    DESTINATION_VENUES ||--o{ ORDER_ROUTERS : "reached via"
    DESTINATION_VENUES ||--o| DESTINATION_VENUE_RULES : "eligibility + weights"
    DATA_CENTERS |o--o{ ORDER_ROUTERS : "hosts"
    ACCOUNT ||..o{ ORDERS : "account_number"
    CUSTOMER }o..o{ ACCOUNT : "owns / authorised on"
    ACCOUNT ||..o{ ACCOUNT_BALANCE_SNAPSHOTS : "account_number"
    ACCOUNT ||..o{ POSITION_SNAPSHOTS : "account_number"
    INSTRUMENT ||..o{ POSITION_SNAPSHOTS : "symbol"
    INSTRUMENT ||..o{ ORDERS : "underlying_symbol"
    INSTRUMENT ||..o{ ORDER_LEGS : "symbol"

    ORDERS {
        bigint id PK
        string account_number "-> customer-account-api"
        string underlying_symbol "-> instruments"
        string underlying_instrument_type
        string order_type "Limit, Market, Stop, ..."
        string time_in_force "Day, GTC, GTD, Ext, IOC, ..."
        string status "Received ... Filled, Cancelled"
        decimal price
        string price_effect "Debit or Credit"
        decimal size
        decimal cancelled_size
        decimal value "dollar-based orders"
        decimal commission
        string source "client that submitted it"
        bigint order_router_id FK
        string destination_venue_name
        bigint complex_order_id FK
        bigint replaces_order_id FK
        bigint replacing_order_id FK
        boolean preflight_reject
        text reject_reason
        datetime created_at "received"
        datetime routable_at
        datetime in_flight_at
        datetime live_at
        datetime terminal_at
        date effective_trade_date
    }
    ORDER_LEGS {
        bigint id PK
        bigint order_id FK
        string symbol "the actual contract"
        string instrument_type
        string action "Buy to Open, Sell to Close, ..."
        decimal quantity
        decimal remaining_quantity
    }
    ORDER_FILL_LEGS {
        bigint id PK
        bigint order_leg_id FK
        decimal quantity
        decimal fill_price
        string exchange "where it printed"
        string destination_venue_name
        datetime filled_at
        date trading_date
    }
    ORDER_EVENTS {
        bigint id PK
        bigint order_id FK
        string event_name
        datetime occurred_at
    }
    ROUTED_ORDERS {
        bigint id PK
        bigint order_id FK
        string destination_venue
        string status
    }
    COMPLEX_ORDERS {
        bigint id PK
        string type "OTO, OCO, OTOCO, PAIRS, BLAST"
        string account_number
    }
    ORDER_ROUTERS {
        bigint id PK
        string name
        bigint destination_venue_id FK
        bigint data_center_id FK
        boolean enabled
        boolean equity
        boolean equity_option
        boolean future
        boolean future_option
        boolean cryptocurrency
    }
    DESTINATION_VENUES {
        bigint id PK
        string name
        string venue_type "Equity, Future, Crypto"
        string equities_mpid
        string options_mpid
        boolean extended_hours
    }
    DESTINATION_VENUE_RULES {
        bigint destination_venue_id FK
        json leg_count_weights
        json order_size_weights
        integer equity_weight
        boolean market_orders_enabled "one flag per type/TIF"
    }
    DATA_CENTERS {
        bigint id PK
        string name "CH2, NY5"
    }
    ACCOUNT {
        string account_number PK "customer-account-api"
        string account_type_name
        string margin_or_cash
        string day_trader_status
    }
    ACCOUNT_BALANCE_SNAPSHOTS {
        string account_number PK "account-positions-api"
        string currency PK "CAD, EUR, GBP, USD"
        date snapshot_date PK
        string time_of_day PK "BOD or EOD"
        decimal net_liquidating_value
        decimal cash_balance
        decimal equity_buying_power
        decimal derivative_buying_power
    }
    POSITION_SNAPSHOTS {
        string account_number PK "account-positions-api"
        date snapshot_date PK "purged after about 2 weeks"
        string time_of_day PK "BOD, EOD or intraday"
        string symbol PK
        string instrument_type PK
        string underlying_symbol
        decimal quantity "unsigned"
        string quantity_direction "Long or Short"
        decimal average_open_price
        decimal mark "price x qty x multiplier"
        decimal mark_price
        int multiplier
        decimal delta "position-level, signed"
    }
    CUSTOMER {
        bigint id PK "customer-account-api"
        string citizenship_country
        string address_state_region
    }
    INSTRUMENT {
        string symbol PK "instruments service"
        string instrument_type
        string listed_market
        boolean is_etf
    }
```

---

## 4. Diagram 2: proposed warehouse (star schema)

`fact_order` is the core. The two start-of-day snapshots (balance and position, phase 2) and `fact_fill` (optional,
phase 3) reuse the **same (conformed) dimensions**. That is what lets you "drill across" from orders to what the
account had and held that morning, and to the orders' executions.

```mermaid
erDiagram
    DIM_DATE ||--o{ FACT_ORDER : "placed / trade / terminal"
    DIM_TIME_OF_DAY ||--o{ FACT_ORDER : "placed at"
    DIM_ACCOUNT ||--o{ FACT_ORDER : "placed in"
    DIM_CUSTOMER ||--o{ FACT_ORDER : "primary owner"
    DIM_INSTRUMENT ||--o{ FACT_ORDER : "underlying"
    DIM_ROUTE ||--o{ FACT_ORDER : "routed via"
    DIM_ORDER_PROFILE ||--o{ FACT_ORDER : "how it was placed"
    DIM_ORDER_OUTCOME ||--o{ FACT_ORDER : "how it ended"

    DIM_DATE ||--o{ FACT_SOD_BALANCE : "snapshot date"
    DIM_ACCOUNT ||--o{ FACT_SOD_BALANCE : "balance of"
    DIM_CUSTOMER ||--o{ FACT_SOD_BALANCE : "primary owner"
    FACT_ORDER }o..o| FACT_SOD_BALANCE : "drill-across (account_key + trade_date_key)"

    DIM_DATE ||--o{ FACT_SOD_POSITION : "snapshot date"
    DIM_ACCOUNT ||--o{ FACT_SOD_POSITION : "held in"
    DIM_CUSTOMER ||--o{ FACT_SOD_POSITION : "primary owner"
    DIM_INSTRUMENT ||--o{ FACT_SOD_POSITION : "contract + underlying"
    FACT_ORDER }o..o{ FACT_SOD_POSITION : "drill-across (account + trade date + underlying)"

    FACT_ORDER ||..o{ FACT_FILL : "order_id (phase 3)"
    DIM_INSTRUMENT ||--o{ FACT_FILL : "leg contract"
    DIM_ROUTE ||--o{ FACT_FILL : "venue"
    DIM_DATE ||--o{ FACT_FILL : "fill date"

    FACT_ORDER {
        bigint order_id PK "degenerate dim (orders.id)"
        int placed_date_key FK
        int trade_date_key FK "effective_trade_date"
        int terminal_date_key FK
        int placed_time_key FK
        int account_key FK
        int customer_key FK
        int underlying_key FK
        int route_key FK
        int order_profile_key FK
        int outcome_key FK
        bigint replaces_order_id "degenerate (edit chain)"
        int order_count "always 1"
        int leg_count
        int fill_count
        decimal ordered_size
        decimal filled_size
        decimal cancelled_size
        decimal ordered_value "dollar orders only"
        decimal limit_price "non-additive"
        decimal avg_fill_price "non-additive"
        decimal filled_notional
        decimal commission
        int secs_to_live "created_at to live_at"
        int secs_to_first_fill
        int secs_to_full_fill "last fill, fully filled orders only"
        int secs_to_terminal
    }
    FACT_SOD_BALANCE {
        int account_key PK "FK, also part of PK"
        int snapshot_date_key PK "FK, trade date"
        int customer_key FK
        string balance_band "under 2k ... 1M+"
        boolean in_margin_call
        bigint net_liquidating_value "semi-additive, whole USD"
        bigint cash_balance
        bigint equity_buying_power
        bigint derivative_buying_power
        bigint day_trading_buying_power
        bigint maintenance_requirement
        bigint maintenance_call_value
    }
    FACT_SOD_POSITION {
        int account_key PK "FK, also part of PK"
        int instrument_key PK "FK, the contract held"
        int snapshot_date_key PK "FK, trade date"
        int underlying_key FK
        int customer_key FK
        string quantity_direction "Long or Short"
        decimal signed_quantity "semi-additive, short is negative"
        bigint market_value "signed mark, whole USD"
        bigint cost_basis "avg open x qty x multiplier"
        decimal delta "position-level, stock is shares"
        decimal gamma
        decimal theta
        decimal vega
        decimal average_open_price "non-additive"
        decimal mark_price "non-additive"
    }
    FACT_FILL {
        bigint fill_id PK "order_fill_legs.id"
        bigint order_id "degenerate (drill-across)"
        int fill_date_key FK
        int fill_time_key FK
        int account_key FK
        int customer_key FK
        int instrument_key FK "the leg contract"
        int underlying_key FK
        int route_key FK
        string execution_exchange
        string leg_action
        int fill_seq "1, 2, 3... within the order"
        decimal quantity
        decimal fill_price
        decimal notional
        decimal fill_pct_of_order "chunk size vs order size"
        int secs_since_prev_fill "gap between chunks"
    }
    DIM_DATE {
        int date_key PK "20261122"
        date full_date
        string day_of_week
        int month
        int quarter
        int year
        boolean is_trading_day
        boolean is_monthly_opex "3rd Friday"
    }
    DIM_TIME_OF_DAY {
        int time_key PK "minute of day, ET"
        int hour
        int minute
        string market_session "Overnight, Pre, Regular, After"
    }
    DIM_ACCOUNT {
        int account_key PK
        string account_number "natural key"
        string account_type_name "Individual, IRA, Entity..."
        string margin_or_cash
        string options_level
        string day_trader_status
        string investment_objective
        string risk_tolerance
        boolean is_firm_account "proprietary or error"
        date opened_date
        bigint current_balance "net liq, whole USD, Type 1"
        string balance_band "Type 1"
        date valid_from "SCD2"
        date valid_to "SCD2"
        boolean is_current "SCD2"
    }
    DIM_CUSTOMER {
        int customer_key PK
        bigint customer_id "natural key"
        string citizenship_country "nationality"
        string birth_country
        string usa_citizenship_type
        string age_band "derived, no DOB"
        string country
        string state_region
        string employment_status
        string stock_experience
        string options_experience
        string net_worth_band
        int customer_since_year
        date valid_from "SCD2"
        date valid_to "SCD2"
        boolean is_current "SCD2"
    }
    DIM_INSTRUMENT {
        int instrument_key PK
        string symbol
        string instrument_type "Equity, Equity Option, Future..."
        string underlying_symbol
        string description
        string listing_exchange "listed_market"
        boolean is_etf
        boolean is_index
        string option_type "C or P"
        decimal strike
        date expiration_date
        string sector "external enrichment"
        string industry "external enrichment"
    }
    DIM_ROUTE {
        int route_key PK "-1 = Not routed"
        string router_name
        string data_center "CH2, NY5"
        string venue_name
        string venue_type "Equity, Future, Crypto"
        string venue_mpid
        boolean venue_extended_hours
    }
    DIM_ORDER_PROFILE {
        int order_profile_key PK
        string order_type
        string time_in_force
        string price_effect "Debit or Credit"
        string source "client app"
        string complex_type "None, OTO, OCO, OTOCO..."
        string complex_role "trigger, oco-1, oco-2"
        string leg_shape "1 leg, 2 legs, 4 legs, stock+option"
        boolean is_edit "replaces another order"
        boolean is_automated
    }
    DIM_ORDER_OUTCOME {
        int outcome_key PK
        string final_status "raw status"
        string outcome "Filled, Partially filled, ..."
        string outcome_group "Executed, Not executed, ..."
        string reject_stage "Preflight, Venue, n/a"
        boolean is_terminal
    }
```

---

## 5. What each table does

### 5.1 `fact_order`: the core

One row per order. The row is inserted when the order is first seen and updated until the order is terminal.
After that it can still change if the order is later busted (see §6).

| Measure | Derived from | Additive? |
|---|---|---|
| `order_count` | constant 1 | yes. Use `SUM` and avoid `COUNT(DISTINCT …)` |
| `leg_count` | count of `order_legs` | yes |
| `ordered_size` | `orders.size` (spread units) | yes, within one instrument type |
| `filled_size` | per leg: `(quantity - remaining_quantity) / leg ratio` (same for every leg of a spread); for dollar-based orders: sum of fills | yes, within one instrument type |
| `cancelled_size` | `orders.cancelled_size` | yes |
| `limit_price`, `avg_fill_price` | `orders.price`, fill-weighted average | **no**: average them, never sum |
| `filled_notional` | Σ \|fill qty × fill price × multiplier\| | yes |
| `commission` | `orders.commission` | yes |
| `secs_to_live` | `live_at - created_at` | yes. Average it for latency |
| `secs_to_first_fill` | `min(filled_at) - created_at` | yes |
| `secs_to_full_fill` | `max(filled_at) - created_at`, only when the order ended Filled | yes |
| `secs_to_terminal` | `terminal_at - created_at` | yes |

Ratios such as fill rate are **never stored**. Compute them at query time as `SUM(filled_size) / SUM(ordered_size)`, so they roll up correctly.

**Degenerate dimensions** (ids kept on the fact with no dimension table): `order_id`, `replaces_order_id`.
`replaces_order_id` lets you walk edit chains ("this order was edited 3 times before it filled").

### 5.1a `fact_fill`: how orders fill (phase 3)

One row per fill leg (`order_fill_legs`). It answers how fast orders fill and in what chunks, which is also a
proxy for instrument liquidity. Three columns are computed in ETL; none of them changes after the row is inserted:

| Column | Derived from | Answers |
|---|---|---|
| `fill_seq` | order of `filled_at` within the order (1, 2, 3…) | first chunk vs the rest; the last fill is `fill_seq = fact_order.fill_count` |
| `fill_pct_of_order` | fill quantity / order quantity (per leg ratio) | how big the chunks are relative to the order |
| `secs_since_prev_fill` | `filled_at` - previous `filled_at` of the same order | gaps between chunks |

The number of chunks per order is already `fact_order.fill_count`. For spreads, one execution creates one row per leg,
so "chunks" must count executions (legs sharing the same execution / `filled_at`), not legs.

### 5.2 `dim_order_outcome`: where "partially filled" lives

A small static table (about 10 rows). ETL assigns each order one row using this rule, applied in order:

```
status in working/pending states          -> 'Working'           (group: Open)
status = 'Filled'                         -> 'Filled'            (group: Executed)
status in ('Removed','Partially Removed') -> 'Busted / removed'  (group: Corrected)
status = 'Rejected'                       -> 'Rejected'          (group: Not executed)
                                             reject_stage = preflight_reject ? 'Preflight' : 'Venue'
filled_size > 0  (Cancelled or Expired)   -> 'Partially filled'  (group: Executed)
replacing_order_id IS NOT NULL            -> 'Replaced by edit'  (group: Replaced)
status = 'Expired'                        -> 'Expired'           (group: Not executed)
otherwise                                 -> 'Cancelled'         (group: Not executed)
```

This one table fixes both traps in the source: the missing partial-fill status, and edits being counted as cancels.
`reject_stage` separates "tastytrade's own checks rejected it" (preflight: buying power, permissions…)
from "the venue rejected it".

### 5.3 `dim_account` and `dim_customer`: who placed it (customer-account-api)

- **Separate dimensions, both keyed directly on the fact.** Kimball would not snowflake customer behind account.
  Putting both keys on the fact keeps every query a simple star join.
- **Account ↔ customer is really many-to-many** (joint accounts, entity accounts, authorised users). For v1, store the
  **primary owner** as `customer_key`. A bridge table for joint owners can come later if it matters.
- **SCD Type 2** (keep history: a new row whenever a tracked attribute changes) on things that change and matter at the
  time of the order: options level, margin/cash, day-trader status, address, trading experience.
  The fact points at the version that was valid *when the order was placed*. That lets you ask
  "orders placed by Level 2 accounts", meaning accounts that were Level 2 at that moment, not today.
- **Balance: `current_balance` + `balance_band` (Type 1).** `current_balance` is today's `net_liquidating_value`
  from account-positions-api, rounded to whole USD and stored as `bigint` (it can be negative, and large firm accounts
  can exceed 32-bit `int`). Net liq is used rather than `cash_balance` because it is the account's total value, positions
  included. `balance_band` is `<2k / 2k-25k / 25k-100k / 100k-1M / 1M+`; 2k is the margin minimum and 25k is the
  pattern-day-trader threshold.
  These are **Type 1** columns inside an SCD2 dimension: refreshed daily and overwritten on *every* version row of the
  account, without creating new history rows. If a balance change created a new SCD2 row, every account would get a
  new row every day.
  **This is the balance *today*.** Use it for "accounts as they are now". For the balance *at order time*, use
  `fact_start_of_day_balance_snapshot` (§5.8). If having two balances causes confusion, `current_balance` can be dropped.
- **Nationality** is `citizenship_country`. `birth_country` and `usa_citizenship_type` are also available.
- **Address** is kept only to `country` / `state_region` (optionally a 3-digit ZIP prefix).
- **PII: deliberately excluded.** Names, email, phone, tax numbers, exact DOB (stored as `age_band` instead), street
  address, plus `orders.username`, `remote_ip` and `request_body`. Clear the customer extract with data governance before
  pulling it, even for internal use.

Available attributes worth considering (from the customer-accounts gem decorators): `account_type_name`, `margin_or_cash`,
`suitable_options_level`, `day_trader_status`, `investment_objective`, `risk_tolerance`, `is_firm_proprietary`,
`is_firm_error`, `regulatory_domain`, `opened_at`. Customer suitability adds `employment_status`,
`stock_trading_experience`, `covered/uncovered_options_trading_experience`, `net_worth`, `annual_net_income`. Store the
dollar amounts as bands.

### 5.4 `dim_instrument`: what was traded (instruments service)

- **One conformed dimension, used in two roles.** `fact_order.underlying_key` points at the underlying (e.g. the AAPL
  equity row). `fact_fill.instrument_key` points at the exact contract (e.g. AAPL 2026-12-18 200 C). Every row
  carries its `underlying_symbol`, so options roll up to their underlying for free.
- **Ticker** = `symbol`. **Listing exchange** = `listed_market` (NASDAQ, NYSE, OTC…). Also `is_etf` and `is_index`.
- **Industry / sector** is not in our systems for equities (futures do have `market_sector`). Options:
  - *SEC EDGAR SIC codes*: free and public (ticker → CIK → SIC code). Good enough for a project. ETFs get an "ETF" bucket.
  - *GICS*: the industry standard, but licensed. Worth asking whether market data already has a sector feed.
  - Options inherit the industry of their underlying.
- Watch out for **ticker changes and reuse** (FB → META, recycled tickers). Key on symbol plus valid dates, or on CUSIP.

### 5.5 `dim_route`: where it was sent (routers + venues)

"Venue" is overloaded. Pin down the three meanings early:

| Term | Lives in | Meaning | Goes in |
|---|---|---|---|
| Listing exchange | instruments `listed_market` | Where the stock is *listed* | `dim_instrument` |
| Destination venue | order-api `destination_venues` | Who tastytrade *sent* the order to: a market maker, an exchange, a crypto liquidity provider | `dim_route` |
| Execution exchange | `order_fill_legs.exchange` | Where the fill actually *printed* | `fact_fill` |

**How to explain order routers:**

> An **order router** is the gateway that carries an order out of tastytrade. Each router is a running process holding
> a live **FIX connection to exactly one destination venue**, running in one of our data centers (CH2 or NY5). Each one
> is configured for the asset classes it carries (equities, equity options, futures, futures options, crypto).
>
> When an order arrives, order-api:
> 1. keeps routers that are **enabled, reachable and carry this asset class**;
> 2. keeps venues whose **rules accept this order**: order type, time in force, number of legs, size, OTC or not,
>    and which trading session it is (`destination_venue_rules`);
> 3. for equities and equity options, **picks one at random, weighted** by the venues' leg-count and size weights.
>    This is how order flow is spread across execution partners.
>
> Analogy: routers are the phone lines, venues are who answers, and the selection rules are the switchboard operator.

In the warehouse, router and venue are **collapsed into one `dim_route`**. This is Kimball's advice for hierarchies:
denormalise them, don't snowflake. Business users group by `venue_name` / `venue_type`. Ops groups by `router_name` /
`data_center`. Orders that never left tastytrade (preflight rejects) point to a special **"Not routed" row (key -1)**,
so the fact never has NULL foreign keys.

### 5.6 `dim_order_profile`: how it was placed (junk dimension)

A **junk dimension** gathers the low-cardinality flags and codes of an order into one table, instead of putting ten
columns on the fact or creating ten tiny dimensions. ETL builds it from the distinct combinations it sees.
Contents: order type, TIF, price effect, `source` (which client submitted it), complex order type
and role (`complex_order_tag`), leg shape, is-edit, is-automated.

### 5.7 `dim_date` and `dim_time_of_day`

- `dim_date` is **role-played** three times: placed date (calendar date, ET), **trade date** (`effective_trade_date`;
  overnight-session orders belong to the next trading day), and terminal date. Add trading calendar flags:
  `is_trading_day`, and `is_monthly_opex` because option volume spikes on expiration Fridays.
- `dim_time_of_day` is minute-grained in US/Eastern, with a `market_session` bucket (Overnight / Pre-market / Regular /
  After-hours). This makes "how much trades outside regular hours" a single group-by.

### 5.8 `fact_start_of_day_balance_snapshot`: what the account had that morning

- **Grain:** one row per account per trade date. The source is account-positions-api `account_balance_snapshots`
  with `time_of_day = 'BOD'`. Use start of day because the EOD snapshot already includes the effect of that day's trades.
- **Currency:** the source has one row per account **per currency** (CAD, EUR, GBP, USD). v1 keeps **USD only**. If
  non-USD balances matter, add `currency` to the grain; never add amounts in different currencies together.
- **Which accounts:** start **sparse**, meaning only accounts that placed at least one order on that trade date.
  That covers every orders question and keeps the table small. Switch to **dense** (every open account, every day)
  only if you want account-level trends independent of trading.
- **Extract:** bulk-read one day at a time (`snapshot_date, time_of_day` is indexed) from an account-positions-api
  **read replica**, if access is granted. Per-account API calls (`/accounts/{n}/balance-snapshots`) are the fallback.
- **History:** no cleanup job deletes balance snapshots, so past trade dates can be backfilled.
- **Keys:** `account_key` + `snapshot_date_key` (the PK), plus `customer_key`, so customer attributes slice balances too.
- **Measures:** whole USD as `bigint`, like `current_balance`. They are **semi-additive**: `SUM` across accounts on one
  day is fine (total net liq of all small accounts), but never `SUM` across days; use the last day or `AVG`.
  `balance_band` uses the same bands as `dim_account`, and `in_margin_call` is true when any maintenance, Reg T or
  day-trading call value is > 0.
- **Joining to orders (drill-across):**
  `fact_order.account_key = snapshot.account_key AND fact_order.trade_date_key = snapshot.snapshot_date_key`.
  This works because both facts resolve `account_key` to the account version valid **on the trade date** (see §6).
  Use a `LEFT JOIN`: an order can lack a snapshot (account opened that day, or older than snapshot retention).
- **Fan-out trap:** after joining at order grain, each balance row repeats once per order. Group *by* balance columns
  (band, margin-call flag), but don't `SUM` them in that query.

### 5.9 `fact_start_of_day_position_snapshot`: what the account already held

- **Grain:** one row per account per contract per trade date. The source is account-positions-api `position_snapshots`
  with `time_of_day = 'BOD'` (unique on snapshot date, time of day, account, instrument type, symbol). Skip the intraday
  batches and EOD rows.
- **Why not `current_positions`:** it is overwritten on every fill and has no history. A warehouse needs "what was held
  on date D". A "current holdings" view is simply the latest `snapshot_date_key`.
- **Capture from day one.** The source deletes snapshots after about 2 weeks, so anything not collected is gone. Even
  if the fact is modelled in phase 2, **land the raw BOD rows daily starting in phase 1**.
- **Which accounts:** same rule as balances. Start **sparse** (accounts with at least one order that trade date) and
  keep every position those accounts held, not just positions in the traded underlying.
- **Keys:** `account_key`, `instrument_key` (the exact contract) and `snapshot_date_key` form the PK. Also
  `underlying_key` and `customer_key`. Every contract held must exist in `dim_instrument`, including contracts that
  were never traded through order-api in the warehouse window.
- **Measures**, all semi-additive (fine across positions or accounts on one day, never across days):
  - `signed_quantity`: the source stores unsigned `quantity` plus a direction, so make it negative for shorts.
    Only add it up within the same instrument.
  - `market_value`: the source `mark` (= mid × quantity × multiplier), signed, whole USD.
  - `cost_basis`: `average_open_price × quantity × multiplier`, signed, whole USD.
  - `delta`, `gamma`, `theta`, `vega`: the source already makes these **position-level and signed** (quote Greek ×
    quantity × multiplier, negative for shorts), so they add up to portfolio Greeks. They are only filled for options;
    for stock set `delta = signed shares` in ETL.
  - `average_open_price` and `mark_price` are per-unit prices and **non-additive**.
- **Joining to orders (drill-across):** `fact_order` is at underlying grain and positions are at contract grain, so
  **aggregate positions to account + date + underlying first**, then join. Otherwise each order repeats once per
  contract held. `fact_fill` (contract grain) can join on `instrument_key` directly.
- `order_legs.action` already says *to Open* / *to Close*, so positions aren't needed for that. They add **how much**
  was held, the exposure (delta) before the trade, and concentration (position value relative to net liq).

---

## 6. What is important to get right

1. **Grain is sacred.** One row per `orders.id`, enforced with a unique key.
2. **Accumulating snapshot loads.** Each run (against a **read replica**, never the primary):
   new orders (`created_at` > watermark, indexed) + orders that became terminal (`terminal_at` > watermark, indexed)
   + **re-pull every order still open** in the warehouse + orders with new `administrative_actions` (busts and moves
   change finished orders).
3. **Derive outcomes in exactly one place** (the rule in §5.2). Dollar-based orders have no `remaining_quantity`,
   so their fills must be summed instead.
4. **Edits are not cancels.** Without `Replaced by edit`, every cancel-rate chart is wrong.
5. **Complex orders cancel siblings automatically.** When one leg of an OCO fills, the other is cancelled by the system.
   Use `complex_role` to filter or explain these cancels.
6. **SCD2 for account and customer.** customer-account-api has no history, so take a daily snapshot, compare row hashes,
   close the old version and open a new one. Leave the Type 1 columns (`current_balance`, `balance_band`) **out of the
   hash** and overwrite them separately, otherwise every balance change creates a new version.
7. **Time zones.** Source timestamps are UTC. Convert to US/Eastern before deriving date and time keys, and use
   `effective_trade_date` for the trade date.
8. **Exclude non-customer flow.** The simulator venue (`OrderRouter.simulator`) and firm/error accounts should be
   filtered out by default (flag them in the dimensions rather than deleting rows).
9. **Unknown members.** Every dimension gets a `-1` "Unknown / Not applicable" row, for instruments not found,
   orders not routed, and so on.
10. **PII minimisation** (see §5.3).
11. **One rule for resolving `account_key`.** In `fact_order` *and* both snapshot facts, look up the account version
    valid on the **trade date**. SCD2 versions change at most once a day (daily load), so the keys line up and the
    drill-across join is a plain equality.
12. **Snapshots: confirm with the account-positions-api team** that `snapshot_date` matches `effective_trade_date`.
    Overnight-session orders belong to the next trade date.
13. **Position snapshots disappear after about 2 weeks.** Start the daily raw capture first, before anything else is
    modelled. Note that `ReconciliationCleanupService::EXPIRATION = 2.weeks.ago` is a constant, evaluated once when the
    class loads. In a long-running process the real cutoff is older than 2 weeks, so don't rely on rows beyond that.
14. **Balance, position and customer data are sensitive.** The same data-governance check applies to all of them.

---

## 7. Questions it can answer

**Customer behaviour**
- Orders per day/week by client app (`source`), order type and TIF, and the trend.
- Outcome mix: what share fill, partially fill, are cancelled, are edited, expire or are rejected, month over month?
- How many edits happen before an order fills? How long are edit chains?
- Do customers with less options experience cancel, edit or get rejected more?
- Which states and countries trade most? What do non-US citizens trade?
- Age band × instrument type: who trades stocks vs options vs futures vs crypto?
- How much trading happens in pre-market, after-hours and overnight sessions, and by whom?
- Cash vs margin, and options level vs strategy shape (single leg vs spreads).
- By the account's balance band **that morning**: order volume, outcome mix, and how options and spread usage grow
  with account size.
- Do small accounts get rejected more often, especially by our own preflight checks? Is low buying power the reason?
- Do accounts in a margin call keep placing orders, and what happens to those orders?
- Turnover: daily filled notional relative to start-of-day net liq, by customer segment.

**Holdings (position snapshots)**
- When customers trade an underlying, do they already hold it? Adding to, reducing or flipping a position?
- How much of an existing position does a closing order close: all of it, or part?
- Portfolio delta before the trade: do customers trade to reduce exposure or add to it?
- Concentration: share of net liq held in a single underlying or industry, and how it relates to order behaviour.
- What do active traders hold that morning by industry, ETF vs single stock, and options vs stock?

**Products and instruments**
- Top underlyings by order count and by filled notional. ETFs vs single stocks vs index products.
- Industry mix of order flow (after the SIC/GICS enrichment). Does it shift around market events?
- Complex orders: how many brackets (OTOCO), and how often the profit-target side fires vs the stop side.
- Activity on monthly expiration days vs other days.

**Routing and execution**
- Share of order flow per venue over time, by asset class. Does it match the configured weights?
- Fill rate, partial-fill rate and time to fill by venue, comparing like with like (same order type, size, session).
- Reject rate by venue vs our own preflight checks, and the top reject reasons.
- Internal latency (received → live) by router and data center.
- Which venues receive large or multi-leg orders?

**Risk and operations**
- Busted or removed orders by venue and instrument.
- Order activity of pattern-day-trader accounts (`orders.day_trade_count` is a ready-made measure).
- Rejection hot-spots after a deploy or market event (by trade date and time of day).

### Example queries

```sql
-- Outcome mix by order type and market session, Q3 2026
SELECT p.order_type,
       t.market_session,
       o.outcome,
       SUM(f.order_count)                                      AS orders,
       SUM(f.filled_size) / NULLIF(SUM(f.ordered_size), 0)     AS fill_ratio
FROM fact_order f
JOIN dim_date          d ON d.date_key          = f.trade_date_key
JOIN dim_time_of_day   t ON t.time_key          = f.placed_time_key
JOIN dim_order_profile p ON p.order_profile_key = f.order_profile_key
JOIN dim_order_outcome o ON o.outcome_key       = f.outcome_key
WHERE d.year = 2026 AND d.quarter = 3
GROUP BY 1, 2, 3
ORDER BY 1, 2, orders DESC;
```

```sql
-- Venue share and execution quality for single-leg equity option limit orders
SELECT r.venue_name,
       SUM(f.order_count)                                           AS orders,
       SUM(f.order_count) * 1.0 / SUM(SUM(f.order_count)) OVER ()   AS share_of_flow,
       SUM(f.filled_size) / NULLIF(SUM(f.ordered_size), 0)          AS fill_ratio,
       AVG(f.secs_to_first_fill)                                    AS avg_secs_to_fill
FROM fact_order f
JOIN dim_route         r ON r.route_key         = f.route_key
JOIN dim_order_profile p ON p.order_profile_key = f.order_profile_key
JOIN dim_instrument    i ON i.instrument_key    = f.underlying_key
WHERE p.order_type = 'Limit'
  AND p.leg_shape  = '1 leg'
  AND r.route_key <> -1
GROUP BY r.venue_name
ORDER BY orders DESC;
```

```sql
-- Outcome mix by the account's balance band at the start of the trade date (drill-across)
SELECT COALESCE(b.balance_band, 'Unknown')                  AS balance_band_that_morning,
       COALESCE(b.in_margin_call, FALSE)                    AS in_margin_call,
       o.outcome,
       SUM(f.order_count)                                   AS orders,
       SUM(f.filled_size) / NULLIF(SUM(f.ordered_size), 0)  AS fill_ratio
FROM fact_order f
LEFT JOIN fact_start_of_day_balance_snapshot b
       ON b.account_key       = f.account_key
      AND b.snapshot_date_key = f.trade_date_key
JOIN dim_order_outcome o ON o.outcome_key = f.outcome_key
GROUP BY 1, 2, 3
ORDER BY 1, 2, orders DESC;
-- Don't SUM b.* columns here: each balance row repeats once per order (fan-out).
```

```sql
-- Did the account already hold the underlying it traded? Aggregate positions to underlying grain FIRST.
WITH held AS (
    SELECT account_key, snapshot_date_key, underlying_key,
           SUM(market_value) AS held_market_value,
           SUM(delta)        AS held_delta
    FROM fact_start_of_day_position_snapshot
    GROUP BY 1, 2, 3
)
SELECT CASE WHEN h.underlying_key IS NULL THEN 'New underlying' ELSE 'Already held' END AS position_before,
       o.outcome_group,
       SUM(f.order_count)                                   AS orders,
       SUM(f.filled_notional)                               AS filled_notional
FROM fact_order f
LEFT JOIN held h
       ON h.account_key       = f.account_key
      AND h.snapshot_date_key = f.trade_date_key
      AND h.underlying_key    = f.underlying_key
JOIN dim_order_outcome o ON o.outcome_key = f.outcome_key
GROUP BY 1, 2
ORDER BY 1, orders DESC;
```

---

## 8. Suggested phasing

| Phase | Build | Sources | Unlocks |
|---|---|---|---|
| 1 | `fact_order`, `dim_date`, `dim_time_of_day`, `dim_order_profile`, `dim_order_outcome`, `dim_route`, plus **daily raw landing of BOD `position_snapshots`** (no modelling yet) | order-api, account-positions-api | outcome mix, routing share, latency, edits vs cancels; position history starts accumulating |
| 2 | `dim_instrument` (no industry yet), `dim_account` (SCD2 + current balance), `dim_customer` (SCD2), `fact_start_of_day_balance_snapshot` (backfilled), `fact_start_of_day_position_snapshot` (from the landed rows) | instruments, customer-account-api, account-positions-api | who trades what, by account size and holdings at order time |
| 3 | industry enrichment, `fact_fill` | SEC EDGAR / GICS, `order_fill_legs` | industry analysis, execution-exchange analysis, contract-level detail |