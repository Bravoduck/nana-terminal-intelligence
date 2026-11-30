# Architecture

Nana Terminal Intelligence is built as four cooperating layers. The design
rule that holds the system together: **analysis proposes, deterministic code
decides, and every decision is recorded.**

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

## Layers

### 1. Collection and analysis pipeline

A scheduled pipeline collects prices, fundamentals, positioning and news
from primary public sources, then runs a multi-stage analysis: analyst
views per instrument, a bull versus bear debate, a trader proposal and a
risk review. The output is a set of candidate trade plans and, ahead of
major releases, event outlooks.

Event outlooks are written before the release and **frozen one hour before
publication of the data**. After the freeze, a call can no longer be edited;
revisions before the freeze are append-only, so the reasoning history is
preserved.

### 2. Deterministic risk engine

No plan reaches the terminal directly from the analysis layer. Every
candidate plan is validated by a separate deterministic engine that checks,
among other things:

- the entry sits on the correct side of the live price for its plan type;
- the stop is anchored to thesis invalidation, not to a round distance;
- position size follows a fixed percentage of account equity;
- open risk across all live plans stays within a hard aggregate cap;
- a plan whose entry condition has already been invalidated by price
  action is rejected rather than published.

A rejected plan is logged with its rejection reason. The log is append-only.

### 3. Authenticated state service

A single state service holds the terminal's current state: live plans,
outlooks, levels, track record and system status. It issues authenticated
sessions, enforces per-account access to plans and settings, rate-limits
sign-in attempts, and records authentication events. All data routes
require a valid session; the public front-end shell contains no data.

### 4. Terminal front end

A static, single-page terminal served over HTTPS with strict security
headers (HSTS, content security policy framing restrictions, frame
denial). It renders state pushed by the service, provides charting for
manual plans, and hosts the in-terminal assistant, which answers from the
same state the terminal renders.

## Scoring and track record

Outcomes are measured, not narrated:

- **Signals** are followed from issuance to close and reported against the
  original entry, stop and targets.
- **Event outlooks** are scored on the first five-minute market reaction
  after the release, by a deterministic classifier. Direction and fill
  quality are measured separately.
- The scorebook is append-only. Scored results are never edited; a
  correction is a new, dated entry that names what it replaces.

## Data policy

The system runs entirely on public data sources, collected from the
primary publisher wherever one exists (statistical agencies, exchanges,
regulator filings). There are no paid data subscriptions. When a source is
unavailable, the terminal displays the gap honestly rather than filling it
with an estimate presented as fact.

## Deployment model

The front end is deployed as static files on a global CDN. The state
service and the pipeline run as separate, independently deployable units,
each with its own rollback snapshot. A release is verified against the
live artifact (content hash and rendered behaviour) before it is reported
as live.
