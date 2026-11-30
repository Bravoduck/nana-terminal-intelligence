# Nana Terminal Intelligence

A secure trading terminal for Gold, Bitcoin and Oil. Live market data, graded signals, event outlooks and a measured track record, available wherever you sign in.

Nana Terminal Intelligence is a private, login-gated market terminal that covers three instruments only: XAUUSD (Gold), BTC (Bitcoin) and OIL (WTI crude). It combines live market monitoring, a structured signal workflow with deterministic risk validation, and a pre-release event outlook system whose calls are frozen before each release and scored against the market's actual first reaction.

![Nana Terminal Intelligence sign-in](assets/sign-in.png)

*The terminal opens on a private sign-in. Accounts are provisioned by the owner, and every data route sits behind the session. The public demo linked below runs the same interface on a frozen snapshot, no sign-in needed.*

## Features

- **Market overview**: live prices, session context and the day's dominant price drivers for Gold, Bitcoin and Oil in a single view.
- **What Moves the Price**: a cause detector that links significant price moves to the headlines and data releases behind them, measured after the fact rather than guessed in advance.
- **Release Radar**: the economic calendar that matters for these three instruments, with release history and measured surprise context.
- **Event Outlook**: directional calls written and frozen before major releases (nonfarm payrolls, CPI, FOMC, ISM, EIA and others), then scored on the market's first five-minute reaction. Every scored call stays on the record, hits and misses alike.
- **Live Signals**: graded trade plans with a precise entry, stop and targets. A plan is published only after it passes a separate deterministic risk engine; the analysis proposes, the engine decides.
- **Key Levels**: the levels that matter per instrument, with live distance from price.
- **Performance Intelligence**: a complete, append-only scorebook of issued signals and outlook calls, with outcomes reported against the original plan.
- **Manual Plans**: a planning workspace for discretionary trades, with live charting and position sizing from account equity and a fixed risk percentage.
- **Analysis Engine**: a multi-stage analysis pipeline (analyst views, bull versus bear debate, trader proposal, risk review, final decision) that feeds the signal workflow.
- **First-Source Data**: market, fundamental and positioning data collected from primary public sources. The system runs with no paid data subscriptions.
- **Ask Nana**: an in-terminal assistant that answers questions from the terminal's own live state: open plans, outlooks, levels, track record and system status.

## Live demo

**[Open the public demo](https://bravoduck.github.io/nana-terminal-intelligence/)**

The demo is the production interface running on a frozen snapshot: every section, panel and control works exactly as in the terminal, but the data behind it was captured once and never updates. The header is marked DEMO, it requires no account, and it is not connected to the production service.

## Access

The production terminal is private. Every data route requires an authenticated session, sign-in is rate-limited, and accounts are provisioned by the owner. There is no public sign-up.

A public demo is available in the [`demo/`](demo/) directory and hosted via the link above. The demo runs the real interface on snapshot data: it is not connected to the production service and its data never updates.

## Architecture

Nana Terminal Intelligence is built as four cooperating layers. The design rule that holds the system together: **analysis proposes, deterministic code decides, and every decision is recorded.**

```mermaid
flowchart LR
    A[Public data sources] --> B[Collection and analysis pipeline]
    B --> C[Deterministic risk engine]
    C -->|approved plans and state| D[Authenticated state service]
    B -->|frozen outlooks| D
    D --> E[Terminal front end]
    F[Market reaction recorder] --> G[Scoring]
    G --> D
```

**1. Collection and analysis pipeline.** A scheduled pipeline collects prices, fundamentals, positioning and news from primary public sources, then runs a multi-stage analysis: analyst views per instrument, a bull versus bear debate, a trader proposal and a risk review. Event outlooks are written before each major release and frozen one hour before publication of the data; after the freeze a call can no longer be edited, and revisions before the freeze are append-only.

**2. Deterministic risk engine.** No plan reaches the terminal directly from the analysis layer. Every candidate plan is validated by a separate deterministic engine: the entry must sit on the correct side of the live price for its plan type, the stop is anchored to thesis invalidation, position size follows a fixed percentage of account equity, and aggregate open risk stays within a hard cap. A rejected plan is logged with its reason, and the log is append-only.

**3. Authenticated state service.** A single state service holds the terminal's current state: live plans, outlooks, levels, track record and system status. It issues authenticated sessions, enforces per-account access to plans and settings, rate-limits sign-in attempts, and records authentication events. All data routes require a valid session; the public front-end shell contains no data.

**4. Terminal front end.** A static, single-page terminal served over HTTPS with strict security headers. It renders the state the service publishes, provides charting for manual plans, and hosts the in-terminal assistant, which answers from the same state the terminal renders.

Outcomes are measured, not narrated: signals are followed from issuance to close against the original entry, stop and targets, event outlooks are scored on the first five-minute market reaction by a deterministic classifier, and the scorebook is append-only.

The full design notes are in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Repository structure

```
.
├── README.md               Product overview (this file)
├── docs/
│   └── ARCHITECTURE.md     High-level system design
├── demo/                   Public demo (frozen snapshot of the interface)
├── assets/                 Screenshots and walkthrough media
├── SECURITY.md             Security model and disclosure
└── LICENSE
```

The production services behind the terminal (state service, analysis pipeline and risk engine) are operated privately and are not part of this repository.

## Security

Authentication is required for all terminal data. Sessions are issued by the state service, sign-in attempts are rate-limited, and the front end is served with strict transport and framing headers. See [SECURITY.md](SECURITY.md).

## License

Released under the MIT License. See [LICENSE](LICENSE).
