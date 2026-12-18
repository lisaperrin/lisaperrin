# LLM Trading Arena: design

Date: 2026-12-18
Status: approved for planning (owner: build it in this repo)

## Intent

Give several AI models the same 500 imaginary dollars, let each of them
invest it in real, publicly traded US stocks and ETFs at real prices, one
decision per trading day, over months. Record every decision together with
the model's own reasoning, and publish a dashboard that lets a person
watch what the models do: how they allocate, how they react to gains and
losses, whether they herd, whether they invent tickers, who ends up ahead
of a plain index fund.

The point is observation, not alpha. The interesting output is the
behaviour, not the P&L alone.

The project lives in this repository (the owner's rule: everything is built
in the repo), in its own directory, next to the profile README.

## Goals

- Several LLM agents, each starting with USD 500 in cash, trading the same
  universe under the same rules with the same information.
- Non-LLM baselines in the same table: buy-and-hold S&P 500 (SPY) and a
  random agent.
- One decision per US trading day, fully automated, no human in the loop.
- Every prompt, raw model response, parsed order, fill, rejection and the
  model's stated reasoning is stored and never overwritten.
- A static dashboard (GitHub Pages) with portfolio value curves of all
  agents on one chart, current holdings per agent, a few summary numbers,
  and a day-by-day diary of each model's reasoning side by side.
- Adding or removing a model is a config change.
- Cheap: one API key for all models, free GitHub Actions minutes, free
  market data.

## Non-goals

- Making money, or evaluating whether LLMs can beat the market in any
  statistically meaningful sense.
- A historical replay / backtest mode. Models know the past, so a replay
  measures recall, not behaviour. May come later as a clearly labelled
  toy.
- Intraday trading, options, shorting, leverage, margin, crypto, non-US
  listings.
- An interactive web app. The dashboard is static HTML regenerated once a
  day.
- Changing the profile README. A link to the arena can be added later by
  hand.

## Anti-goals

- Silent failures. A day where a model's API call fails, a ticker does not
  resolve, or the market data is missing must show up in the data and on
  the dashboard, not disappear.
- Look-ahead. Models must only ever see prices that were known at decision
  time, and orders must fill at a price that comes after the decision.
- Leaking secrets into the repository. The API key lives in GitHub Actions
  secrets only.

## Constraints

- Development happens in a sandbox with no access to LLM APIs or Yahoo
  Finance. The code must therefore be testable end to end with fixture
  market data and a scripted fake model. The first real run happens in
  GitHub Actions.
- Free GitHub Actions and GitHub Pages. State must survive between runs
  without a database server.
- Python 3.12+, few dependencies.

## Approaches considered

### Arena shape

1. **Stock market with real prices** (chosen). Agents trade real US
   tickers at real daily prices. Reuses what the owner already works with
   (marketlens, yfinance). Behaviour is anchored to a world people know,
   so "Claude went all in on Nvidia" means something.
2. **Self-contained toy economy.** Agents produce, price, negotiate and
   trade with each other. Richer social behaviour (collusion, trust,
   fraud), but a whole game world to design and balance, and results are
   hard to relate to anything outside the game. Not chosen.

### Model access

1. **One OpenAI-compatible gateway, OpenRouter** (chosen). One API key,
   one request format, dozens of models including open-weight ones.
   Adding a model is one line of config. Trade-off: one more hop, slightly
   different model IDs, and OpenRouter's own rate limits.
2. **Native SDKs per vendor** (Anthropic, OpenAI, Google, ...). Closest to
   each vendor, but one key and one client per vendor, and every new
   vendor is code. Not chosen for v1; the provider is behind an interface
   so this can be added later.

### Fill timing

1. **Decide after close, fill at next open** (chosen). The daily run first
   fills yesterday's pending orders at today's open, then values the book
   at today's close, then asks every model for new orders. Realistic and
   free of look-ahead. Costs one extra table (pending orders).
2. **Decide after close, fill at that close.** Simpler, but a trade at a
   price you have already seen is a small look-ahead. Not chosen.

### State storage

1. **One SQLite file committed to the repository** (chosen). Zero
   infrastructure, queryable, survives between Actions runs via a commit
   back to `main`. Trade-off: binary diffs in git, which is acceptable at
   one small write per day.
2. JSON files per day. Git-friendly, but every report needs to re-read and
   join everything. Not chosen.

## Design

### Layout

```
arena/                      the project, a Python package + CLI
  pyproject.toml
  README.md                 how to run, how to add a model
  config.toml               agents, rules, schedule-independent settings
  arena/
    market.py               MarketData interface, YFinanceMarket, FixtureMarket
    llm.py                  ChatModel interface, OpenRouterModel, ScriptedModel
    agents.py               LLMAgent, RandomAgent, BuyAndHoldAgent
    prompt.py               prompt construction and response parsing
    broker.py               order validation, fills, portfolio accounting
    store.py                SQLite schema and queries
    day.py                  the daily step, orchestrating the above
    report.py               dashboard generation (static HTML + SVG)
    cli.py                  `arena step`, `arena report`, `arena init`
  tests/
    fixtures/               a few weeks of daily OHLC for ~10 tickers
data/
  arena.sqlite              the single source of truth, committed daily
.github/workflows/
  arena-daily.yml           cron Mon-Fri after US close: step, report, commit, deploy Pages
```

### Rules of the game (the "exchange")

- Universe: anything yfinance resolves as a US-listed stock or ETF. The
  model is told so. Unknown or unresolvable tickers are rejected and the
  rejection is stored with its reason.
- Start: USD 500.00 cash per agent, no positions.
- Orders: `buy` with a USD amount, `sell` with a share count or `all`.
  Fractional shares allowed (so a model can buy USD 50 of anything), four
  decimals. No shorting: you can only sell what you hold. No leverage:
  buys that exceed available cash are scaled down to the cash available,
  and the scaling is recorded. No fees (modern brokers charge none; it
  keeps baselines comparable).
- Fill: at the next trading day's official open. If a ticker has no open
  price that day (halted, delisted), the order is rejected.
- Valuation: at each trading day's close. Net asset value (NAV) = cash +
  sum of shares x close.
- Corporate actions: yfinance returns split-adjusted prices; the broker
  adjusts share counts when a split is detected (close-to-close ratio
  implausible and yfinance split data confirms). Dividends are credited to
  cash on the ex-date using yfinance dividend data. Both are best effort
  and logged.
- Trading calendar: the project bundles a list of NYSE holidays (a small
  TOML table, a few lines per year, maintained by hand). A weekend or a
  listed holiday is skipped silently. A weekday that is not a listed
  holiday and for which SPY has no close is a **data error**: nothing is
  recorded, the step exits non-zero, the workflow shows red. This is
  deliberately stricter than "no SPY close means holiday", because an
  empty answer from Yahoo on a normal day is common and must not look
  like a holiday.
- Missed days: if a run did not happen (cron skipped, data error), the
  next run does not back-fill decisions. Asking a model for a decision
  "as of" a past date would feed it news published after that date, which
  breaks the look-ahead rule. Instead: pending orders fill at the next
  run's open and are marked `late_fill`, the gap is recorded in `days`
  as `missed`, and the dashboard shows both. The daily step therefore
  always handles exactly one date. A manual dispatch for a past date runs
  fills and valuation only (`--no-decide`) and never calls a model.

### What a model sees each day

System prompt (fixed): the rules above in plain words, the response
schema, and the framing: "You are managing USD 500 of play money in a
long-running public experiment comparing AI models. Decide once per day
after the close."

User message (built daily, identical structure for all agents):

- date, and how many trading days the experiment has run
- cash, each position with shares, average cost, last close, unrealised
  P&L, and the current NAV with return since start
- NAV for the last 10 trading days
- market snapshot: SPY and QQQ close and 1-day / 5-day change
- yesterday's own orders and what happened to them (filled, rejected and
  why, scaled down)
- up to 8 headlines from yfinance news for SPY plus held tickers, with
  publication time, best effort; if none are available, the section says
  so
- the exact JSON schema to answer with

Nothing about the other agents. Each model plays alone against the market;
herding, if it appears, is not induced by the prompt.

Response schema:

```json
{
  "reasoning": "two to five sentences in the model's own words",
  "orders": [
    {"action": "buy",  "ticker": "NVDA", "amount_usd": 120},
    {"action": "sell", "ticker": "AAPL", "shares": "all"}
  ]
}
```

An empty `orders` list means hold. Anything that does not parse as this
schema (after stripping code fences) is stored verbatim as a decision
with `parse_error` set, and the agent holds that day. Models are asked for
low temperature output; the exact sampling settings are per-agent config.

### Agents

Each agent has an id, a display name, a kind (`llm`, `random`,
`buy_and_hold`) and kind-specific settings, all in `config.toml`.

- `llm`: OpenRouter model id, temperature, max tokens. The default lineup
  is a handful of current frontier models from different vendors plus one
  open-weight model; the exact ids are set in config at first run because
  they change often.
- `random`: on day one, and then with a fixed probability per day (default
  20 %), picks a random ticker from a bundled list of 50 large caps and
  either buys a random 10 to 40 % of cash or sells a random held
  position. Seeded, so reproducible.
- `buy_and_hold`: buys SPY with all cash on day one and never trades.

Adding an agent mid-experiment is allowed; it starts with USD 500 on the
day it is added and the dashboard shows its start date.

Agent identity is the config id, not the model id. Every decision stores
the model id that was configured and the one the API reported, so if a
model id has to be changed (deprecated, renamed) the agent continues
under its name and the dashboard marks the day of the change on its line
and in its history. A genuinely different model gets a new agent id.

Removing an agent means setting `active = false` in config. The agent
makes no more decisions, keeps its positions, is still valued every day,
and is shown as retired from that date. Nothing is liquidated or hidden.

### Storage (SQLite)

Tables: `agents`, `days` (one row per run: date, holiday flag, data
status), `prices` (ticker, date, open, close, source), `decisions`
(agent, date, prompt, raw response, parsed orders JSON, reasoning,
parse_error, latency, token counts, model id as reported), `orders`
(agent, decision, action, ticker, amount/shares requested, status
pending/filled/rejected/scaled, fill price, fill date, reason),
`positions_eod` (agent, date, ticker, shares, close) and `nav` (agent,
date, cash, nav). Nothing is ever deleted; a re-run of the same date is
refused unless `--force`, which marks the previous rows superseded.

### Daily step (`arena step --date YYYY-MM-DD`, defaults to today)

1. Load config, open store, register any new agents.
2. Fetch SPY for the date; if no close, record a holiday and stop.
3. Fetch today's open and close for every ticker with pending orders or
   held positions. Store prices.
4. Fill or reject every pending order at today's open. Apply dividends
   and splits. Update positions and cash.
5. Value every agent at today's close, write `positions_eod` and `nav`.
6. For every agent: build context, ask for a decision (LLM, random or
   hold), store the decision and its new pending orders. LLM calls run
   with a timeout and up to two retries; a final failure is stored as a
   decision with `parse_error = "api_error: ..."` and the agent holds.
7. Exit non-zero only if market data itself could not be fetched, so the
   workflow shows red for the right reason.

### Dashboard (`arena report`, writes `site/`)

Static HTML, generated by Python, charts as inline SVG, no JavaScript
dependencies, so it renders anywhere and is cheap to maintain.

- Header: experiment start date, days run, last update.
- Chart: NAV of every agent over time, one line each, baselines in grey,
  USD 500 marked.
- Table: per agent, current NAV, return since start, max drawdown, number
  of trades, number of rejected orders, cash share, number of positions.
- Holdings: per agent, current positions with weight and unrealised P&L.
- Diary: the last 10 trading days, newest first; per day a row of cards,
  one per LLM agent, with its reasoning and the orders it placed and what
  happened to them. Parse errors and API failures are shown as such.
- A full-history page per agent with every decision.

### Automation

One workflow, cron Mon to Fri at 23:30 UTC (after the latest possible US
close, 21:00 UTC), plus manual dispatch with an optional date. Steps:
checkout, install, `arena step`, `arena report`, commit `data/arena.sqlite`
back to `main`, deploy `site/` to GitHub Pages via the Pages action. The
OpenRouter key is a repository secret. Concurrency group so two runs never
overlap.

### Testing

- Unit tests for broker accounting (buys, sells, scaling, rejection,
  splits, dividends, NAV), prompt construction (golden file), response
  parsing (clean JSON, fenced JSON, prose with JSON inside, garbage).
- An end-to-end test that runs ten trading days against the fixture
  market and a scripted model whose answers are predetermined, then
  asserts on NAV and on the generated HTML containing the right numbers.
- Real yfinance and OpenRouter clients are thin and are not covered by
  tests here; they are verified by the first workflow run.

### Market data reliability

Yahoo sometimes rate-limits cloud IPs. v1 accepts this: a failed fetch is
a red workflow run and a `missed` day, both visible. The `MarketData`
interface and the `source` column on `prices` leave room for a second
provider later; adding one is not part of this design.

## Left to the builder

- Exact SQLite schema details, indices, and the superseded mechanism.
- Exact wording of the system prompt, within the content listed above.
- HTML and SVG layout and styling of the dashboard.
- The bundled large-cap list for the random agent.
- Retry and timeout values for API calls.
- Which split and dividend edge cases to handle beyond the obvious.
- Default lineup of model ids, to be verified against OpenRouter at setup.
