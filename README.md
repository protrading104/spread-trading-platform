# Cross-Exchange Spread Trading Platform — Showcase

> **This is a public showcase of a private production system.** The trading
> core, strategy parameters, and all credentials are deliberately excluded.
> What you see here: what the system does, how it is engineered, real
> screenshots, and a fragment of the repository structure.

## What it does

A fully automated cross-exchange arbitrage (spread trading) platform for
crypto spot and futures markets. It watches price spreads for the same coin
across **9 exchanges** (Gate, Bitget, BingX, OKX, Binance, Hyperliquid,
Aster, LBank, Lighter), enters a market-neutral long/short pair when the
spread is wide enough to cover costs plus a profit target, and exits when
the legs converge.

The pipeline, end to end:

```
scanner (external feed)           autotrader (Linux, systemd)
┌───────────────────┐    ┌──────────────────────────────────────────┐
│ spread rows,       │    │ orchestrator: filters → entry bar →      │
│ order-book checks  ├───▶│ live re-quote → launches one bot process │
│ every few seconds  │    │ per pair, supervises & stops them        │
└───────────────────┘    └───────────────┬──────────────────────────┘
                                          │ per-pair bot process
                              ┌───────────▼───────────┐
                              │ two exchange legs, WS  │
                              │ order books, chunked   │
                              │ entries, trailing exit,│
                              │ hedge-integrity guards │
                              └───────────┬───────────┘
                 Windows operator client  │ REST/SSE over pinned TLS
                              ┌───────────▼───────────┐
                              │ Qt (PySide6) control   │
                              │ panel: positions, P&L, │
                              │ decision journal, logs │
                              └───────────────────────┘
```

Scale, measured on the live system (not estimates):

- **~480,000 decision verdicts per 24h** recorded in the shadow journal
  (every candidate is also judged by a challenger rule set, for offline A/B).
- **Thousands of entry decisions per day** in the append-only decision
  journal, each with the exact numeric reason it was taken or refused.
- Signal-to-order latency budget tracked per pipeline stage (frame receive →
  queue → assessment → order), with p50/p90 monitors and alert thresholds.

## Engineering highlights

**Every refusal is a number, not a shrug.** Each skipped candidate lands in
the decision journal with the measured values that killed it ("live book
gives +1.39% < required +1.67%"). A standing design rule: *every background
monitor must have a numeric threshold and an alert addressee — otherwise
it's a log nobody reads*.

**Nightly replay verification (decision parity).** The entry rule is a pure
function `(tick, state) → decision`, shared between the live bot and an
offline replay harness. Every night a systemd timer replays yesterday's
decisions against the journal and alerts on any divergence outside known,
individually counted classes (e.g. the ±600s snapshot-rebuild phase gap).
Current parity: **100% of comparable rows net of classified gaps**; the one
genuinely unexplained divergence found so far was traced to the second,
mirrored end of the rebuild gap and became its own counted class the same day.

**Shadow A/B for rule changes.** Before any entry-rule change ships, it runs
as a "challenger" in shadow mode against the live "champion" on every real
decision. A walk-forward study over **160,747 shadow rounds / 51.8 days**
is what justified the latest change (removing a dynamic entry floor), and
the morning review watches pre-agreed kill-triggers that auto-revert it.

**Exchange failure taxonomy.** Order rejections are classified by substring
markers into *permanent for this run* (delisting, region bans, margin
ceilings, open-interest caps) vs *transient*, each with its own block
duration handed back to the supervisor — because a blind retry on a
two-leg entry opens one leg, fails the other, and pays fees to unwind.
A consecutive-failure ladder (10 → 30 min pauses) breaks retry storms.

**Durability and safety plumbing.**
- SQLite in WAL mode; idempotent command inbox (separate idempotency keys
  for commands and client order IDs), transactional execution events.
- Fenced, versioned worker leases so a stale process can never mutate state
  after a restart or partition.
- Explicit state machines (process and trading state) with an allowed-edge
  table; order creation requires both to be in the right state,
  checked independently at two layers.
- TLS with a **pinned certificate fingerprint verified inside the
  handshake** — before the API key leaves the client.
- Deploys go through a script that uploads, backs up, installs, verifies
  hashes, and writes a hash etalon that a server-side watchdog continuously
  re-checks (manual `scp` drift triggers an operator alert).

**Qt operator client, performance-engineered.** Single-window PySide6 panel
for many concurrent bots: page build cut **442 → 106 ms** (widgets born
under their final parents), burst events coalesced instead of triggering
full rebuilds (408 config bursts used to cost 7.6 s of GUI thread), no
blocking HTTP on the poller thread, GC pauses surfaced by a resource
watchdog, chart live-edge moves in whole device pixels to stop label
jitter. Each of those numbers is guarded by a test.

**Browser-driven exchange integration.** One exchange has no usable API, so
the server drives the operator's Chrome over CDP through an outbound,
TLS-pinned relay agent (the home machine has no public address). The agent
relays bytes only and dials only its configured port — the server cannot
redirect it to arbitrary local ports.

**Testing culture.** Plain `unittest` + property-based tests for the
decision math, mutation testing for test-suite quality (with survivors
triaged into "equivalent" vs "real hole", never papered over with
source-text asserts), perf gates with millisecond budgets, and tests that
run a real FastAPI/Qt instance rather than mocking internals.

## Screenshots

*(production UI is in Russian — captions translate)*

**Main window** — one tab per live pair; left: position/chunk parameters and
controls; center: both legs' live quotes with order-book liquidity and
liquidation distance, the spread chart (entry/exit levels, add-on bar), and
the filterable event log; right: open position and the P&L decomposition:

![Main window](images/main-window.png)

**Decision journal** — why each pair was taken or refused, with the numbers:

![Decision journal](images/decision-journal.png)

**Per-position P&L card** — net P&L decomposed into legs, realized parts,
funding, close-fee estimate; add-on ladder and exit level below:

![P&L card](images/pnl-card.png)

**Scanner alert** (Telegram) — a candidate spread with order-book
confirmation, effective spread at order size, and all alternative routes:

![Scanner alert](images/scanner-alert.png)

## Repository structure (fragment)

A trimmed, annotated view of the private repository:

```
├── apc_autotrader/
│   └── autotrader/
│       ├── orchestrator.py        # candidate filtering, entry bar, bot lifecycle
│       ├── entry_bar.py           # pure (tick, state) → decision; shared with replay
│       ├── shadow_rules.py        # champion-vs-challenger shadow journal (+rotation)
│       ├── latency_budget.py      # per-stage p50/p90 signal→order monitor
│       ├── entry_outcome.py       # "arrived but spread gone" / slippage monitor
│       ├── delist_ban.py          # cross-process permanent instrument bans
│       └── adaptive_settings.py   # typed, bounded, operator-editable knobs
├── apc_core/
│   ├── main.py                    # per-pair bot: entry/exit loop, failure taxonomy
│   └── bot/
│       ├── executor.py            # two-leg order execution, hedge integrity
│       ├── entry_hold.py          # retry-storm pause ladder
│       └── lbank_cdp/             # Chrome/CDP driving for the API-less exchange
├── apc_server/                    # FastAPI control plane (behind Caddy, TLS-pinned)
├── apc_qt/                        # PySide6 operator client (+ its perf-guard tests)
├── sim/
│   ├── replay_harness.py          # as-of state reconstruction, decision replay
│   └── nightly_decision_check.py  # nightly parity check, classified gap classes
├── deploy/
│   └── deploy_files.py            # upload → backup → install → hash etalon
├── ops/                           # watchdog, daily monitor reports, cron glue
└── tests/ (per package)           # unit, property, mutation-checked, perf gates
```

## What is intentionally **not** here

- Strategy parameters, thresholds, and the entry/exit math.
- Exchange connectors and credentials of any kind.
- The server infrastructure configuration.

---

*All numbers above come from the system's own measurements (decision
journals, perf tests, walk-forward studies) — the project runs under a
standing rule that every published figure must be a measured one.*
