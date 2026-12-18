# LLM Trading Arena Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A daily-run Python program in which several LLM agents each trade USD 500 of play money in real US stocks at real prices, every decision and reasoning is stored, and a static dashboard shows what they do.

**Architecture:** One package `arena` with small modules behind two interfaces, `MarketData` and `ChatModel`, so the whole daily step runs against fixture prices and a scripted model in tests. State is one SQLite file committed to the repo; every daily run is a `runs` row and all writes reference it, so a forced re-run supersedes instead of deleting. A report module turns the database into static HTML with inline SVG.

**Tech Stack:** Python 3.12+, stdlib `sqlite3`, `tomllib`, `decimal`, `zoneinfo`; `httpx` for OpenRouter; `yfinance` for prices; `pytest`. GitHub Actions cron and GitHub Pages.

**Spec:** `docs/superpowers/specs/2026-12-18-llm-trading-arena-design.md`

## Global Constraints

- Python `>=3.12`; runtime dependencies are exactly `httpx` and `yfinance`; `pytest` is the only dev dependency.
- The project lives under `arena/` in this repository; the database is `data/arena.sqlite`; the profile `README.md` at the repo root is not touched.
- Money is `decimal.Decimal`: cash and prices quantized to 2 decimals for display, prices kept at 4 decimals internally, shares at 4 decimals. No floats in accounting.
- Start cash is `Decimal("500.00")` per agent. No fees, no shorting, no leverage, fractional shares allowed.
- Nothing in the database is ever deleted or updated in place except an order's status moving from `pending` to a final state, and a run being marked superseded.
- Models never see other agents. Models are never called for a past date.
- No secrets in the repo: the OpenRouter key comes only from the `OPENROUTER_API_KEY` environment variable.
- Tests never touch the network. `YFinanceMarket` and the real OpenRouter call are exercised only by the workflow.
- Commit after every task with `git add -- <paths>` and a message that says what the task delivered.

## Review Focus

1. A model answers with a ticker in lower case or with a `$` prefix (`$nvda`); a person expects it to buy NVDA, not get a rejection. Pinned in Task 6 (`test_parse_normalises_ticker`).
2. A model places two buys whose total exceeds cash; a person expects both to be scaled, not the second one silently dropped. Pinned in Task 2 (`test_two_buys_exceeding_cash_are_scaled_proportionally`).
3. A model sells a ticker and buys it back in the same decision; a person expects the sell to settle first so the cash is available. Pinned in Task 2 (`test_sells_settle_before_buys`).
4. A manual dispatch at 02:00 UTC is still "yesterday" in New York; a person expects the step to run for the New York trading date, not the UTC date. Pinned in Task 8 (`test_default_date_is_new_york_today`).
5. The database has rows for an agent that is no longer in `config.toml`; a person expects the dashboard to still show it, as retired, not crash. Pinned in Task 9 (`test_report_includes_agent_missing_from_config`).

---

### Task 1: Project skeleton, config and trading calendar

**Files:**
- Create: `arena/pyproject.toml`, `arena/README.md` (one paragraph placeholder, filled in Task 10), `arena/config.toml`, `arena/arena/__init__.py`, `arena/arena/config.py`, `arena/arena/calendar.py`, `.gitignore`
- Test: `arena/tests/test_config.py`, `arena/tests/test_calendar.py`

**Interfaces:**
- Produces: `config.load_config(path: Path) -> Config`
- `Config` dataclass: `db_path: Path` (resolved relative to the config file), `start_cash: Decimal`, `holidays: frozenset[date]`, `agents: list[AgentConfig]`, `openrouter_base_url: str`, `max_headlines: int`, `nav_history_days: int`, `timezone: str`
- `AgentConfig` dataclass: `id: str`, `name: str`, `kind: Literal["llm","random","buy_and_hold"]`, `active: bool = True`, `model_id: str | None = None`, `temperature: float = 0.2`, `max_tokens: int = 1500`, `seed: int = 0`, `trade_prob: float = 0.2`, `ticker: str = "SPY"`
- `calendar.is_trading_day(d: date, holidays: frozenset[date]) -> bool`
- `calendar.previous_trading_day(d: date, holidays: frozenset[date]) -> date`
- `calendar.trading_days_between(start: date, end: date, holidays) -> list[date]` (exclusive of both ends)

- [ ] **Step 1: Write `arena/pyproject.toml`**

Project name `arena`, version `0.1.0`, `requires-python = ">=3.12"`, dependencies `httpx>=0.27` and `yfinance>=0.2.50`, optional `dev = ["pytest>=8"]`, script `arena = "arena.cli:main"`, setuptools backend with `packages = ["arena"]`. Add `[tool.pytest.ini_options] testpaths = ["tests"]`.

- [ ] **Step 2: Write `arena/config.toml`**

```toml
[arena]
db_path = "../data/arena.sqlite"
start_cash = "500.00"
timezone = "America/New_York"
max_headlines = 8
nav_history_days = 10

[openrouter]
base_url = "https://openrouter.ai/api/v1"

[calendar]
# NYSE full-day holidays. Verify each December for the coming year.
holidays = [
  "2026-01-01", "2026-01-19", "2026-02-16", "2026-04-03", "2026-05-25",
  "2026-06-19", "2026-07-03", "2026-09-07", "2026-11-26", "2026-12-25",
  "2027-01-01", "2027-01-18", "2027-02-15", "2027-03-26", "2027-05-31",
  "2027-06-18", "2027-07-05", "2027-09-06", "2027-11-25", "2027-12-24",
]

[[agents]]
id = "claude"
name = "Claude"
kind = "llm"
model_id = "anthropic/claude-sonnet-4.5"   # verify on openrouter.ai/models before the first run

[[agents]]
id = "gpt"
name = "GPT"
kind = "llm"
model_id = "openai/gpt-5"

[[agents]]
id = "gemini"
name = "Gemini"
kind = "llm"
model_id = "google/gemini-2.5-pro"

[[agents]]
id = "open"
name = "Open-weight"
kind = "llm"
model_id = "meta-llama/llama-4-maverick"

[[agents]]
id = "spy"
name = "S&P 500 buy & hold"
kind = "buy_and_hold"
ticker = "SPY"

[[agents]]
id = "random"
name = "Random"
kind = "random"
seed = 42
trade_prob = 0.2
```

- [ ] **Step 3: Write failing tests**

`tests/test_config.py`:
- `test_load_config_resolves_db_path_relative_to_file`: write a temp config with `db_path = "../data/x.sqlite"`, assert `cfg.db_path == (tmp / ".." / "data" / "x.sqlite").resolve()`.
- `test_load_config_parses_agents_and_holidays`: assert six agents from the real `arena/config.toml`, `cfg.agents[0].kind == "llm"`, `date(2026, 7, 3) in cfg.holidays`, `cfg.start_cash == Decimal("500.00")`.
- `test_unknown_kind_raises`: `ValueError`.

`tests/test_calendar.py`:
- `test_weekend_is_not_trading_day` (2026-01-03), `test_holiday_is_not_trading_day` (2026-01-19), `test_weekday_is_trading_day` (2026-01-20)
- `test_previous_trading_day_skips_weekend_and_holiday`: previous of 2026-01-20 is 2026-01-16.
- `test_trading_days_between_exclusive`: between 2026-01-16 and 2026-01-21 is `[date(2026,1,20)]`.

- [ ] **Step 4: Run tests to verify they fail**

Run from `arena/`: `pip install -e ".[dev]" && pytest -q`
Expected: ImportError / failures for every test.

- [ ] **Step 5: Implement `config.py` and `calendar.py`**

`load_config` uses `tomllib`; `start_cash` is parsed from the string with `Decimal`; holidays parsed with `date.fromisoformat`. Unknown `kind` raises `ValueError` naming the agent id.

- [ ] **Step 6: Run tests, expect PASS. Write `.gitignore`** (`__pycache__/`, `*.egg-info/`, `.pytest_cache/`, `arena/site/`, `.venv/`).

- [ ] **Step 7: Commit** `arena/`, `.gitignore`: "Arena: project skeleton, config and trading calendar".

---

### Task 2: Domain models and broker accounting

**Files:**
- Create: `arena/arena/models.py`, `arena/arena/broker.py`
- Test: `arena/tests/test_broker.py`

**Interfaces:**
- `models.Position(ticker: str, shares: Decimal, avg_cost: Decimal)`
- `models.Portfolio(cash: Decimal, positions: dict[str, Position])` with `nav(closes: dict[str, Decimal]) -> Decimal`, `to_json() -> str`, `Portfolio.from_json(s) -> Portfolio`
- `models.OrderRequest(action: Literal["buy","sell"], ticker: str, amount_usd: Decimal | None = None, shares: Decimal | None = None, sell_all: bool = False)`
- `models.PendingOrder(order_id: int, request: OrderRequest)`
- `models.Fill(order_id: int, status: Literal["filled","scaled","rejected"], price: Decimal | None, shares: Decimal, amount: Decimal, reason: str | None)`
- `broker.settle(portfolio: Portfolio, orders: list[PendingOrder], opens: dict[str, Decimal | None]) -> list[Fill]` mutates `portfolio`
- `broker.apply_dividend(portfolio, ticker, per_share: Decimal) -> Decimal` returns cash credited
- `broker.apply_split(portfolio, ticker, ratio: Decimal) -> None`
- Constants: `SHARE_Q = Decimal("0.0001")`, `CASH_Q = Decimal("0.01")`

- [ ] **Step 1: Write failing tests in `tests/test_broker.py`**

Build a helper `pf(cash="500.00", **positions)`.
- `test_buy_fills_at_open_and_reduces_cash`: buy 100 USD of AAPL at open 200.00 → shares `0.5000`, cash `400.00`, status `filled`.
- `test_buy_exceeding_cash_is_scaled`: buy 600 USD with 500 cash → status `scaled`, amount `500.00`, cash `0.00`, reason mentions cash.
- `test_two_buys_exceeding_cash_are_scaled_proportionally`: buys of 300 and 300 with 450 cash → each filled for `225.00`, both `scaled`.
- `test_sell_all_liquidates_position`: holding 2 shares of MSFT, sell_all at open 400 → cash +800, position removed.
- `test_sell_more_than_held_is_clipped`: holding 1 share, sell 3 → status `scaled`, shares `1.0000`.
- `test_sell_unheld_is_rejected`: reason `"not held"`.
- `test_missing_open_is_rejected`: `opens["XYZ"] = None` → `rejected`, reason `"no open price"`.
- `test_sells_settle_before_buys`: cash 0, holding 1 share of A (open 100), orders [buy B 100, sell A all] → B is filled for 100.
- `test_avg_cost_updates_on_second_buy`: two buys at 100 and 200 of 100 USD each → avg_cost `133.3333` (shares 1.5).
- `test_apply_dividend_credits_cash`: 2 shares × 0.50 → cash +1.00.
- `test_apply_split_multiplies_shares_and_divides_cost`: 1 share @ 300, ratio 3 → 3 shares @ 100.
- `test_nav_sums_cash_and_positions`.
- `test_portfolio_json_roundtrip`.

- [ ] **Step 2: Run tests, expect failures.**

- [ ] **Step 3: Implement `models.py` and `broker.py`**

`settle` processes sells first (in given order), then buys; before buys, if the sum of requested buy amounts exceeds cash, scale every buy by `cash / total` and mark it `scaled`. Shares quantize `ROUND_DOWN` to `SHARE_Q`; cash quantize `ROUND_HALF_UP` to `CASH_Q`. A buy whose scaled amount rounds to less than `0.01` is rejected with reason `"amount too small"`.

- [ ] **Step 4: Run tests, expect PASS.**

- [ ] **Step 5: Commit**: "Arena: portfolio model and broker accounting".

---

### Task 3: Market data interface, fixtures and yfinance client

**Files:**
- Create: `arena/arena/market.py`, `arena/tests/fixtures/make_fixtures.py`, `arena/tests/fixtures/prices.csv`, `arena/tests/fixtures/dividends.csv`, `arena/tests/fixtures/splits.csv`, `arena/tests/fixtures/news.json`
- Test: `arena/tests/test_market.py`

**Interfaces:**
- `market.DayBar(ticker: str, day: date, open: Decimal, close: Decimal)`
- `market.Headline(ticker: str, title: str, published: datetime, source: str)`
- `market.MarketData(Protocol)`: `bar(ticker: str, day: date) -> DayBar | None`; `dividend(ticker, day) -> Decimal` (0 if none); `split(ticker, day) -> Decimal | None`; `news(tickers: list[str], limit: int) -> list[Headline]`; `resolves(ticker: str) -> bool`
- `market.FixtureMarket(dir: Path)` and `market.YFinanceMarket()`
- `market.MarketDataError(Exception)`

- [ ] **Step 1: Write `make_fixtures.py`** and run it once to produce the CSV/JSON files

Deterministic (`random.Random(7)`) geometric random walk, ten tickers `SPY QQQ AAPL MSFT NVDA AMZN GOOGL TSLA JPM XOM`, every weekday from 2026-01-05 to 2026-01-30 **except 2026-01-19** (holiday) and **except 2026-01-27 for all tickers** (to simulate a data outage). Dividends: `AAPL,2026-01-14,0.25`. Splits: `NVDA,2026-01-21,2`. `news.json`: six headlines, two for SPY, two for NVDA, two for AAPL, with ISO timestamps. Columns: `ticker,date,open,close` with 4 decimals.

- [ ] **Step 2: Write failing tests in `tests/test_market.py`**

- `test_fixture_bar_returns_decimals`: `bar("AAPL", date(2026,1,6))` has `Decimal` open/close.
- `test_fixture_bar_missing_day_is_none`: 2026-01-19 and 2026-01-27 → `None`.
- `test_fixture_unknown_ticker_does_not_resolve`: `resolves("ZZZZ") is False`.
- `test_fixture_dividend_and_split`: AAPL on 2026-01-14 → `Decimal("0.25")`; NVDA split on 2026-01-21 → `Decimal("2")`; otherwise `0` / `None`.
- `test_fixture_news_filters_by_ticker_and_limit`: `news(["NVDA"], 1)` has one NVDA headline.

- [ ] **Step 3: Run tests, expect failures. Implement `FixtureMarket`.**

- [ ] **Step 4: Implement `YFinanceMarket`** (no test)

`bar`: `yf.Ticker(t).history(start=day, end=day+1, auto_adjust=False)`; empty frame → `None`; prices via `Decimal(str(round(x, 4)))`. `dividend`/`split`: from `.dividends` / `.splits` indexed by date. `news`: `yf.Ticker(t).news`, map `content.title`, `content.pubDate`, `content.provider.displayName`, tolerate missing keys. `resolves`: `bar` for the last 7 calendar days is non-empty. Any exception from yfinance is wrapped in `MarketDataError`.

- [ ] **Step 5: Run tests, expect PASS. Commit**: "Arena: market data interface, fixtures and yfinance client".

---

### Task 4: SQLite store

**Files:**
- Create: `arena/arena/store.py`
- Test: `arena/tests/test_store.py`

**Interfaces:**
- `store.Store(path: Path)`; `Store.open()` creates schema (`CREATE TABLE IF NOT EXISTS`), context-manager.
- Tables: `agents(id PK, name, kind, first_day, retired_day NULL)`, `runs(id PK, day, started_at, status TEXT CHECK IN ('ok','holiday','missed','error'), note, superseded INT DEFAULT 0)`, `prices(ticker, day, open, close, source, run_id)`, `portfolios(run_id, agent_id, cash, positions_json)`, `decisions(id PK, run_id, agent_id, day, model_configured, model_reported, prompt, raw_response, reasoning, orders_json, parse_error, latency_ms, prompt_tokens, completion_tokens)`, `orders(id PK, decision_id, agent_id, created_day, action, ticker, amount_usd, shares, sell_all, status TEXT DEFAULT 'pending', fill_price, fill_shares, fill_amount, fill_day, late_fill INT DEFAULT 0, reason, settled_run_id)`, `nav(run_id, agent_id, day, cash, nav)`, `positions_eod(run_id, agent_id, day, ticker, shares, close)`.
- Methods (all take/return the dataclasses from Tasks 2 and 3; `Decimal` stored as TEXT):
  `begin_run(day, status="ok", note=None) -> int`; `finish_run(run_id, status, note=None)`; `supersede_runs_for_day(day) -> int`; `latest_run_day() -> date | None`; `runs_between(a, b) -> list[Run]`; `run_days(status=None) -> list[Run]`
  `ensure_agent(cfg: AgentConfig, day) -> None`; `retire_agent(id, day)`; `agents() -> list[AgentRow]`
  `portfolio(agent_id) -> Portfolio | None` (from the latest non-superseded run that has one); `save_portfolio(run_id, agent_id, pf)`
  `add_price(run_id, bar: DayBar, source: str)`; `close_on(ticker, day) -> Decimal | None`
  `add_decision(run_id, agent_id, day, **fields) -> int`; `add_orders(decision_id, agent_id, day, orders: list[OrderRequest]) -> list[int]`
  `pending_orders(agent_id) -> list[PendingOrder]` (excludes orders whose decision's run is superseded); `settle_order(order_id, fill: Fill, fill_day, run_id, late: bool)`; `orders_for_decision(decision_id) -> list[OrderRow]`; `orders_created_on(agent_id, day) -> list[OrderRow]`
  `add_nav(run_id, agent_id, day, cash, nav)`; `nav_history(agent_id, limit=None) -> list[tuple[date, Decimal]]`; `add_positions_eod(run_id, agent_id, day, rows)`; `positions_eod(agent_id, day)`
  `decisions(agent_id, limit=None) -> list[DecisionRow]`; `decisions_on(day) -> list[DecisionRow]`
- Row dataclasses `Run`, `AgentRow`, `OrderRow`, `DecisionRow` mirror their table's columns one to one, with `Decimal` for money and `date` for days.
- Every reading method ignores rows whose `run_id` points to a superseded run.

- [ ] **Step 1: Write failing tests in `tests/test_store.py`** (temp file DB)

- `test_open_twice_is_idempotent`
- `test_begin_and_finish_run_roundtrip` and `test_latest_run_day_ignores_superseded`
- `test_portfolio_none_before_first_save` and `test_portfolio_returns_latest_non_superseded`: save in run 1, save different in run 2, supersede run 2 → run 1's portfolio comes back.
- `test_pending_orders_excludes_superseded_and_settled`
- `test_settle_order_records_fill_and_late_flag`
- `test_nav_history_is_ordered_by_day`
- `test_decimals_roundtrip_exactly`: `Decimal("0.3333")` in → identical out.

- [ ] **Step 2: Run, expect failures. Implement `store.py`.** Use `sqlite3` with `row_factory = sqlite3.Row`, `PRAGMA journal_mode=WAL` off (single file must be committable: use default journal, `PRAGMA synchronous=FULL`). Indices on `(agent_id, day)` for `nav`, `decisions`, `orders`.

- [ ] **Step 3: Run, expect PASS. Commit**: "Arena: SQLite store with superseding runs".

---

### Task 5: Chat model interface, scripted model, OpenRouter client

**Files:**
- Create: `arena/arena/llm.py`
- Test: `arena/tests/test_llm.py`

**Interfaces:**
- `llm.ChatResult(text: str, model_reported: str | None, prompt_tokens: int | None, completion_tokens: int | None, latency_ms: int)`
- `llm.ModelError(Exception)`
- `llm.ChatModel(Protocol)`: `complete(system: str, user: str) -> ChatResult`
- `llm.ScriptedModel(responses: list[str])`: returns responses in order, repeats the last one forever; `calls: list[tuple[str, str]]` records every (system, user).
- `llm.OpenRouterModel(model_id: str, api_key: str, base_url: str, temperature: float, max_tokens: int, timeout_s: float = 90, retries: int = 2, transport: httpx.BaseTransport | None = None)`

- [ ] **Step 1: Write failing tests**

- `test_scripted_model_replays_and_records`
- `test_openrouter_builds_chat_completion_request`: with `httpx.MockTransport`, assert POST to `{base_url}/chat/completions`, header `Authorization: Bearer k`, body has `model`, `temperature`, `max_tokens`, `messages` with system then user, `response_format == {"type": "json_object"}`; return a canned completion and assert `ChatResult.text` and `model_reported` and token counts.
- `test_openrouter_retries_on_5xx_then_succeeds`: first response 503, second 200 → success, two requests seen.
- `test_openrouter_raises_model_error_after_retries`: three 503s → `ModelError`.
- `test_openrouter_raises_on_malformed_body`: 200 with `{}` → `ModelError`.

- [ ] **Step 2: Run, expect failures. Implement.** Retry on `httpx.TransportError` and status `>= 500` or `429`, with `time.sleep(2 ** attempt)` (monkeypatched to no-op in tests). Send `HTTP-Referer` and `X-Title: LLM Trading Arena` headers (OpenRouter attribution). Read `choices[0].message.content`, `model`, `usage.prompt_tokens`, `usage.completion_tokens`.

- [ ] **Step 3: Run, expect PASS. Commit**: "Arena: chat model interface and OpenRouter client".

---

### Task 6: Prompt construction and response parsing

**Files:**
- Create: `arena/arena/prompt.py`, `arena/tests/golden/user_message.txt`
- Test: `arena/tests/test_prompt.py`

**Interfaces:**
- `prompt.PositionView(ticker, shares, avg_cost, last_close, market_value, unrealised_pnl)`
- `prompt.MarketSnapshot(spy_close, spy_1d_pct, spy_5d_pct, qqq_close, qqq_1d_pct, qqq_5d_pct)` (`Decimal | None` everywhere)
- `prompt.OrderOutcome(action, ticker, requested: str, status, detail: str)` (human-readable, e.g. requested `"USD 120.00"`, detail `"filled 0.6124 sh @ 195.95"`)
- `prompt.DayContext(day: date, trading_days_run: int, cash: Decimal, positions: list[PositionView], nav: Decimal, start_cash: Decimal, nav_history: list[tuple[date, Decimal]], market: MarketSnapshot, yesterday: list[OrderOutcome], headlines: list[Headline], previous_run_missing: bool)`
- `prompt.SYSTEM_PROMPT: str`
- `prompt.build_user_message(ctx: DayContext) -> str`
- `prompt.parse_decision(text: str) -> tuple[str, list[OrderRequest], str | None]` returning `(reasoning, orders, parse_error)`; on error, `reasoning == ""` and `orders == []`.

- [ ] **Step 1: Write `SYSTEM_PROMPT`**

Must contain, in plain words: USD 500 play money, long-running public experiment comparing AI models, one decision per day after the close, fills at the next open, US-listed stocks and ETFs only, fractional shares, no shorting or leverage, buys scaled down to available cash, unknown tickers rejected, respond with JSON only in the schema from the spec (`reasoning` two to five sentences, `orders` list of `{"action":"buy","ticker":...,"amount_usd":...}` or `{"action":"sell","ticker":...,"shares": number | "all"}`), empty `orders` means hold.

- [ ] **Step 2: Write failing tests**

- `test_user_message_matches_golden`: build a fixed `DayContext` (two positions, five NAV points, two headlines, one filled and one rejected yesterday order) and compare to `tests/golden/user_message.txt`. Write the golden file from the first implementation output after reading it by eye; it must contain the section headers `## Today`, `## Your portfolio`, `## NAV history`, `## Market`, `## Yesterday's orders`, `## Headlines`, `## Answer format`.
- `test_user_message_says_no_headlines_when_empty` (`"No headlines available today."`)
- `test_user_message_flags_missed_previous_run` (`previous_run_missing=True` → sentence "The previous trading day's run did not happen; your pending orders were filled today.")
- `test_parse_clean_json`, `test_parse_fenced_json` (```` ```json ```` fences), `test_parse_json_embedded_in_prose` (first `{` to last `}`), `test_parse_garbage_sets_error` (`parse_error` starts with `"invalid json"`), `test_parse_bad_schema_sets_error` (orders not a list), `test_parse_sell_all_string`, `test_parse_sell_numeric_shares`, `test_parse_normalises_ticker` (`"$nvda "` → `"NVDA"`), `test_parse_drops_invalid_order_but_keeps_the_rest` (a negative amount or a missing ticker drops only that order; reasoning and the valid orders are kept; `parse_error == "dropped 1 invalid order(s)"`).

- [ ] **Step 3: Run, expect failures. Implement.** Percentages formatted `+1.23 %`, money `USD 1,234.56`, shares four decimals.

- [ ] **Step 4: Run, expect PASS. Commit**: "Arena: prompt construction and response parsing".

---

### Task 7: Agents

**Files:**
- Create: `arena/arena/agents.py`, `arena/arena/universe.py` (bundled list `LARGE_CAPS: list[str]` of 50 US large-cap tickers)
- Test: `arena/tests/test_agents.py`

**Interfaces:**
- `agents.Decision(reasoning: str, orders: list[OrderRequest], raw: str, parse_error: str | None, model_reported: str | None, latency_ms: int, prompt_tokens: int | None, completion_tokens: int | None, prompt: str)`
- `agents.Agent(Protocol)`: `decide(ctx: DayContext) -> Decision`
- `agents.LLMAgent(model: ChatModel, model_id: str)`; API failure → `Decision(parse_error="api_error: ...", orders=[], raw="")`
- `agents.RandomAgent(seed: int, trade_prob: float, universe: list[str])`: deterministic from `(seed, ctx.day)`; on `trading_days_run == 0` always buys one random ticker with 10–40 % of cash; afterwards with probability `trade_prob` either buys as above (if cash ≥ 10) or sells one random held position (`sell_all`), 50/50.
- `agents.BuyAndHoldAgent(ticker: str)`: if `ctx.positions` empty and `ctx.trading_days_run == 0` → buy `ticker` with all cash; else hold.
- `agents.build_agent(cfg: AgentConfig, config: Config, model_factory: Callable[[AgentConfig], ChatModel]) -> Agent`

- [ ] **Step 1: Write failing tests**

- `test_llm_agent_parses_scripted_response_and_keeps_prompt`
- `test_llm_agent_turns_model_error_into_api_error_decision` (a `ChatModel` whose `complete` raises `ModelError`)
- `test_random_agent_is_deterministic_for_seed_and_day` (two instances, same decisions)
- `test_random_agent_first_day_buys_from_universe`
- `test_buy_and_hold_buys_once_then_holds`
- `test_build_agent_dispatches_on_kind`

- [ ] **Step 2: Run, expect failures. Implement. Run, expect PASS. Commit**: "Arena: LLM, random and buy-and-hold agents".

---

### Task 8: The daily step and CLI

**Files:**
- Create: `arena/arena/day.py`, `arena/arena/cli.py`
- Test: `arena/tests/test_day.py`, `arena/tests/test_cli.py`

**Interfaces:**
- `day.StepResult(run_id: int | None, day: date, status: Literal["ok","holiday","missed","error","skipped"], note: str | None, decisions: int, fills: int)`
- `day.run_step(cfg: Config, store: Store, market: MarketData, day: date, decide: bool = True, force: bool = False, model_factory: Callable[[AgentConfig], ChatModel] | None = None, log: Callable[[str], None] = print) -> StepResult`
- `day.today_in(tz: str) -> date`
- `day.default_model_factory(cfg: Config) -> Callable[[AgentConfig], ChatModel]` reading `OPENROUTER_API_KEY` from the environment (raises `RuntimeError` if missing and any active `llm` agent exists).
- `cli.main(argv: list[str] | None = None) -> int` with subcommands `init`, `step [--date YYYY-MM-DD] [--no-decide] [--force]`, `report [--out DIR]`; global `--config PATH` (default `config.toml` next to the package's parent, i.e. `arena/config.toml`) and `--db PATH` override.

- [ ] **Step 1: Write failing tests in `tests/test_day.py`** using `FixtureMarket`, a temp store, the real `arena/config.toml` but with the four `llm` agents' models supplied by a `model_factory` that returns `ScriptedModel`s. Scripts (one list per agent id):
  - `claude`: day 1 buys `{"NVDA": 200, "AAPL": 150}`, then holds.
  - `gpt`: day 1 buys `XYZ` (unknown) and `MSFT 500`, day 2 answers `"I'll hold."` (garbage), then holds.
  - `gemini`: day 1 buys `TSLA 300`, day 3 `sell TSLA all` and buy `SPY 1000` (scaled), then holds.
  - `open`: model raises `ModelError` every day.

  Tests, run in sequence over the fixture dates:
  - `test_weekend_is_skipped_without_run_row` (2026-01-10 → status `skipped`, no `runs` row)
  - `test_holiday_records_holiday_run_and_does_nothing` (2026-01-19 → `holiday` row, no decisions)
  - `test_first_day_registers_agents_and_records_decisions_with_pending_orders` (2026-01-05: six agents, pending orders for claude/gpt/gemini/spy/random, `open` has a decision with `parse_error` starting `api_error`, `gpt`'s `XYZ` order is `rejected` with reason `"unknown ticker"` at decision time, before it is ever pending)
  - `test_second_day_fills_at_open_and_values_at_close` (2026-01-06: claude NAV equals `500 - 350 + shares*close` computed from the fixture)
  - `test_garbage_response_records_parse_error_and_holds`
  - `test_scaled_buy_is_recorded`
  - `test_dividend_credits_cash_on_ex_date` (AAPL 2026-01-14 for claude)
  - `test_split_adjusts_shares` (NVDA 2026-01-21)
  - `test_data_outage_is_error_and_writes_nothing_else` (2026-01-27 → `error` row, exit status `error`, no nav rows that day)
  - `test_missed_day_marks_gap_and_late_fills` (skip running 2026-01-22 entirely; run 2026-01-23: a `missed` run row for 01-22 is inserted, orders created 01-21 are filled with `late_fill = 1`, and the 01-23 prompt for claude contains the missed-run sentence)
  - `test_rerun_same_day_without_force_is_refused` (`status == "skipped"`, note mentions `--force`)
  - `test_rerun_with_force_supersedes` (previous run superseded, new decisions present, portfolio equals the pre-run portfolio plus this run's effect)
  - `test_no_decide_runs_fills_and_valuation_only`
  - `test_default_date_is_new_york_today` (`today_in("America/New_York")` with `datetime.now` monkeypatched to 2026-01-06T02:00Z → `date(2026,1,5)`)
  - `test_inactive_agent_is_valued_but_not_asked` (set `claude.active=False` in a copied config on day 3)

- [ ] **Step 2: Run, expect failures. Implement `day.py`** following the spec's numbered steps, plus: before anything, if `store.latest_run_day()` exists and there are trading days between it and `day`, insert a `missed` run per gap day; orders are validated against `market.resolves` at decision time and stored `rejected` immediately if unknown; `trading_days_run` is the count of `ok` runs before today; `previous_run_missing` is true when the previous trading day has no `ok` run; `MarketDataError` → finish run as `error` and return `error`. Agents in the store but not in config are treated as inactive (valued, not asked).

- [ ] **Step 3: Write `tests/test_cli.py`**: `test_init_creates_db`, `test_step_returns_nonzero_on_error_status` (point `--date` at 2026-01-27 with a monkeypatched market factory), `test_step_returns_zero_on_holiday`.

- [ ] **Step 4: Implement `cli.py`.** Exit code 1 only for `error`. `step` without `--date` uses `today_in(cfg.timezone)`. The market is `YFinanceMarket()` unless the environment variable `ARENA_FIXTURE_DIR` is set, which selects `FixtureMarket` (used by tests and by hand).

- [ ] **Step 5: Run all tests, expect PASS. Commit**: "Arena: daily step and CLI".

---

### Task 9: Dashboard report

**Files:**
- Create: `arena/arena/report.py`, `arena/arena/metrics.py`
- Test: `arena/tests/test_metrics.py`, `arena/tests/test_report.py`

Before writing chart code, invoke the `dataviz` skill and follow its palette and form rules for the line chart and the summary tiles.

**Interfaces:**
- `metrics.max_drawdown(series: list[Decimal]) -> Decimal` (fraction, e.g. `Decimal("0.1250")`)
- `metrics.total_return(start: Decimal, end: Decimal) -> Decimal`
- `metrics.AgentSummary(agent_id, name, kind, nav, ret, max_dd, trades, rejected, cash_pct, n_positions, first_day, retired_day, model_changes: list[tuple[date, str, str]])`
- `report.build_site(store: Store, cfg: Config, out: Path) -> list[Path]` writes `index.html` and `agents/<id>.html`, returns paths. Pure stdlib (`html.escape`, string templates); CSS inline; chart as inline SVG from `report.nav_chart_svg(series: dict[str, list[tuple[date, Decimal]]], baselines: set[str], width=960, height=420) -> str`.

- [ ] **Step 1: Write failing tests**

`test_metrics.py`: `test_max_drawdown_simple` ([100, 120, 90, 110] → `0.25`), `test_max_drawdown_monotonic_is_zero`, `test_total_return`.

`test_report.py` (reuse the Task 8 sequence to populate a store through 2026-01-30, via a shared fixture in `tests/conftest.py`):
- `test_index_contains_every_agent_and_500_line` (`"500"` appears as the start marker; each agent name present)
- `test_index_shows_parse_error_and_api_error_cards` (text `"API error"` and `"Unparseable answer"`)
- `test_index_marks_missed_and_late_fill` (`"missed"`, `"late fill"`)
- `test_agent_page_lists_all_decisions_newest_first`
- `test_report_includes_agent_missing_from_config` (remove `random` from the config object → still rendered, labelled `retired`)
- `test_svg_has_one_path_per_agent`

- [ ] **Step 2: Run, expect failures. Implement.** Layout per spec: header, chart, summary table, holdings per agent, diary of last 10 trading days newest first with one card per LLM agent, and per-agent history pages. Baseline lines grey and dashed; the USD 500 line thin and labelled.

- [ ] **Step 3: Run, expect PASS. Run `arena report --out /tmp/site` against the test store and open `index.html` in Playwright (`chromium.launch()`), screenshot at 1280×900 and look at it once. Fix anything unreadable.**

- [ ] **Step 4: Commit**: "Arena: static dashboard with NAV chart and decision diary".

---

### Task 10: Workflow, README and first-run checklist

**Files:**
- Create: `.github/workflows/arena-daily.yml`
- Modify: `arena/README.md`

- [ ] **Step 1: Write the workflow**

Triggers: `schedule: cron "30 23 * * 1-5"` and `workflow_dispatch` with inputs `date` (optional) and `no_decide` (boolean). Permissions `contents: write`, `pages: write`, `id-token: write`. Concurrency group `arena`, `cancel-in-progress: false`. Job `step`: checkout (`fetch-depth: 0`), setup-python 3.12, `pip install ./arena`, `arena --config arena/config.toml step ${{ inputs.date && format('--date {0}', inputs.date) }} ${{ inputs.no_decide && '--no-decide' }}` with `OPENROUTER_API_KEY` from secrets, then `arena --config arena/config.toml report --out site`, then commit `data/arena.sqlite` with `git pull --rebase origin main` first and message `arena: <date>` (skip commit if unchanged), then `actions/configure-pages` with `enablement: true`, `actions/upload-pages-artifact` (`path: site`), job `deploy` with `actions/deploy-pages`. The step command's exit code must fail the job (no `continue-on-error`).

- [ ] **Step 2: Validate the YAML parses** (`python -c "import yaml,sys; yaml.safe_load(open(sys.argv[1]))" .github/workflows/arena-daily.yml`, installing PyYAML into a scratch venv if needed) and check that the commands in the workflow are exactly the ones the README shows.

- [ ] **Step 3: Write `arena/README.md`**

Sections: what it is (three sentences), rules of the game (bulleted from the spec), how to run locally (`pip install -e "arena[dev]"`, `pytest`, `ARENA_FIXTURE_DIR=arena/tests/fixtures arena --db /tmp/t.sqlite step --date 2026-01-05`, `arena report --out site`), how to add or retire a model (config), first-run checklist: add `OPENROUTER_API_KEY` repository secret, verify the model ids on openrouter.ai/models, enable Pages (source: GitHub Actions), run the workflow once by hand, check the dashboard URL `https://lisaperrin.github.io/lisaperrin/`. State plainly that the yfinance and OpenRouter clients were not exercised before the first workflow run.

- [ ] **Step 4: Run the whole test suite once more, expect PASS. Commit**: "Arena: daily workflow and README".
