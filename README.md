# SentinelOps

**AI-assisted revenue & operations observability for Stripe.**

Stripe webhook events come in, get verified and stored idempotently, are checked by rule-based anomaly detection, surface in Slack, and end the day as a single ops summary — with an optional AI paragraph that never makes the call.

```
Stripe ──webhook──▶ POST /api/v1/stripe/webhook
                        │ verify signature (Stripe-Signature)
                        │ insert once (provider_event_id UNIQUE)
                        ▼
                 events (verified | invalid)
                        │
      run_rules (batch, every 5 min)              run_daily_summary (batch, 1/day)
                        │                                      │
          anomaly rules on 30m / 5m windows          aggregate last 24 hours
                        ▼                                      ▼
              anomalies (JSONB evidence) ─────▶ compose (Overall / Highlights / Watch)
                        │                          │ optional AI insight (fail-safe)
                        └──▶ Slack alert           ▼
                                            Slack daily summary
```

- **Stack:** Python 3.11+ · FastAPI · SQLAlchemy 2 · Alembic · PostgreSQL 16 · Stripe SDK · Slack Incoming Webhook · OpenAI (optional)
- **Idea:** keep ingestion, analysis and reporting separate — the webhook stays fast, the rule engine can be re-run safely, and the AI layer only turns already-computed signals into prose.

---

## Features

### 1. Stripe webhook ingestion
- Verifies the `Stripe-Signature` header before trusting the payload.
- Stores each event once: `events.provider_event_id` is `UNIQUE`, duplicate deliveries return `{"ok": true, "deduped": true}` instead of failing.
- **Invalid deliveries are recorded too** (`events.status = 'invalid'`, reason and raw payload kept), so signature failures and malformed requests become observable instead of disappearing.
- Recording an invalid delivery is best-effort: if that write fails, the handler still returns a response instead of raising.

### 2. Rule-based anomaly engine
Rules run as a batch job (`python -m sentinelops.scripts.run_rules`), separate from the webhook. Each rule is evaluated inside a time bucket, and an `open` anomaly with the same rule and window is never created twice, so re-running is safe.

| Rule code | Severity | Window | Condition | Runner |
|---|---|---|---|---|
| `payment_failure_spike` | high | 30 min | ≥ 3 verified `payment_intent.payment_failed` / `charge.failed` events | implemented |
| `rapid_retry_failure` | high | 5 min | ≥ 2 verified payment failures in the same bucket | implemented |
| `webhook_integrity` | low | 30 min | any `invalid` event received | implemented |
| `refund_spike` | high | — | refund volume spike | definition only |
| `churn_spike` | high | — | subscription cancellations / invoice failures spike | definition only |
| `amount_spike` | medium | — | single payment far above the 30-day average | definition only |

Every anomaly stores its evidence as JSONB (counts, thresholds, sample event ids), so an operator can see why it fired.

### 3. Slack alerts
Anomalies are pushed to `SLACK_WEBHOOK_URL` as they are created (rule, severity, status, window, evidence). If the webhook is missing or Slack is unreachable, the alert is skipped silently — notification failure must not break detection.

### 4. Daily operations summary
A once-a-day batch over the last 24 hours, delivered to Slack as one compact message (example):

```
🗓 Daily Ops Summary – 2026-12-11

Overall: System was mostly stable with minor anomalies.

Highlights:
• Open anomalies: 2
• Total events: 148
• Invalid event rate: 1.35%
• Top event types: charge.succeeded(96), invoice.paid(31)
• payment_failure_spike: 1 hits
Watch:
• webhook_integrity: monitor trend (hits 3)
```

- Deterministic parts (Overall / Highlights / Watch) are computed from **aggregated metrics and rule signals only** — raw Stripe payloads never reach the summary or the AI.
- "Overall" is chosen by fixed rules based on the highest severity in the window; the AI does not decide it.
- At most one delivery per day: `daily_summary_deliveries` has a unique `(kind, summary_date)` constraint, so a second run is skipped (`FORCE_RESEND_DAILY_SUMMARY=true` overrides it).
- `used_ai` and `ai_error` are persisted per delivery for auditability.

### 5. Optional, fail-safe AI insight
- One OpenAI call per day (`AI_SUMMARY_MODEL`, default is whatever you configure), fed only the bounded, already-aggregated snapshot.
- The prompt forbids computing numbers, diagnosing causes, recommending actions, or adding urgency; tone is chosen from the window's max severity.
- The response is sanitized (directive words such as "must", "should", "urgent", "recommend" are stripped, capped at 650 characters, 3–5 sentences).
- Rate-limit, timeout and connection errors are retried up to 3 times with exponential backoff; any remaining failure is classified (`ai_not_configured`, `ai_rate_limited`, `ai_billing_or_quota`, `ai_auth_or_permission`, `ai_failed:*`) and stored as a short code.
- **If AI fails, the rule-based summary is still delivered.**

### 6. Anomaly lifecycle & dashboard API
`open → acknowledged → resolved`, with `acknowledged → open` and `resolved → open` also allowed. No-op changes and invalid transitions are rejected with `409`; `acknowledged_at` / `resolved_at` are stamped automatically. The API supports open-only views, severity sorting and a demo-only filter for clean demonstrations.

---

## API

All routes are under `/api/v1`.

| Method | Path | Description |
|---|---|---|
| GET | `/health` | Liveness — `{"status": "ok"}` |
| GET | `/db-ping` | Runs `SELECT 1` against PostgreSQL |
| POST | `/stripe/webhook` | Stripe webhook receiver (signature verified, idempotent) |
| GET | `/anomalies` | List anomalies — `status`, `only_open`, `demo_only`, `sort=recent\|severity_desc`, `limit` (1–200) |
| GET | `/anomalies/open` | Open anomalies, highest severity first |
| GET | `/anomalies/{id}` | Single anomaly |
| PATCH | `/anomalies/{id}` | Change status — body `{"status": "acknowledged"}` |
| POST | `/anomalies/{id}/ack` | Acknowledge |
| POST | `/anomalies/{id}/resolve` | Resolve |

```bash
curl "http://127.0.0.1:8000/api/v1/anomalies?only_open=true&sort=severity_desc&limit=5"
curl -X PATCH "http://127.0.0.1:8000/api/v1/anomalies/9" \
     -H "Content-Type: application/json" -d '{"status":"acknowledged"}'
```

Interactive docs come with FastAPI at `/docs` while the server runs.

---

## Data model

| Table | One row is | Key columns |
|---|---|---|
| `events` | one received Stripe delivery | `source`, `provider_event_id` (unique), `event_type`, `status` (`verified`/`invalid`), `signature`, `livemode`, `created_at_provider`, `raw` (JSONB) |
| `anomalies` | one rule hit | `rule_code`, `severity`, `title`, `status`, `window_start`, `window_end`, `detected_at`, `evidence` (JSONB), `acknowledged_at`, `resolved_at` |
| `daily_summary_deliveries` | one summary attempt per day | `kind`, `summary_date`, `status`, `window_start`, `window_end`, `delivered_at`, `used_ai`, `ai_error`, `slack_response` — unique `(kind, summary_date)` |

Schema changes are versioned with Alembic (10 revisions, single head): `alembic upgrade head`.

---

## Getting started

Prerequisites: Python 3.11+, PostgreSQL 16 (or Docker), a Stripe test account, and a Slack Incoming Webhook if you want alerts.

### 1. Environment

```bash
cp .env.example .env
```

| Variable | Purpose |
|---|---|
| `ENV` | `local` enables the startup check for a DB password |
| `DB_HOST` / `DB_PORT` / `DB_NAME` / `DB_USER` / `DB_PASSWORD` | PostgreSQL connection, assembled into a psycopg URL |
| `DATABASE_URL_OVERRIDE` | Full SQLAlchemy URL; takes precedence over the parts above |
| `STRIPE_WEBHOOK_SECRET` | `whsec_...` — used to verify signatures |
| `SLACK_WEBHOOK_URL` | Incoming webhook for anomaly alerts and the daily summary (omit to disable) |
| `OPENAI_API_KEY` | Optional — enables the AI insight paragraph |
| `AI_SUMMARY_MODEL` | Optional — model name used for the insight (unset means AI is off) |
| `AI_SUMMARY_TIMEOUT_SEC` | Per-call timeout, default 12 |
| `FORCE_RESEND_DAILY_SUMMARY` | `true` re-sends today's summary even if already delivered |
| `SHOW_AI_UNAVAILABLE_NOTE` | `true` appends one line to the Slack message when AI was unavailable |

### 2. Run

**Docker (API + PostgreSQL)**

```bash
docker compose up -d --build
docker compose exec api python -m sentinelops.scripts.init_db
# API → http://127.0.0.1:8000
```

**Local Python**

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .\.venv\Scripts\Activate.ps1
pip install -e .
pip install requests openai      # imported in code but not yet listed in pyproject.toml
alembic upgrade head             # versioned schema (recommended)
# or, for a throwaway local DB: python -m sentinelops.scripts.init_db
uvicorn sentinelops.main:app --reload --app-dir src
```

`init_db` creates tables straight from the model metadata and leaves no Alembic version row, so use either `alembic upgrade head` or `init_db` on a fresh database — not both.

Check it:

```bash
curl http://127.0.0.1:8000/api/v1/health    # {"status":"ok"}
curl http://127.0.0.1:8000/api/v1/db-ping   # {"db":"ok"}
```

### 3. Send real test events

```bash
stripe listen --forward-to localhost:8000/api/v1/stripe/webhook
# in another shell
stripe trigger payment_intent.payment_failed
```

### 4. Run the batch jobs

```bash
python -m sentinelops.scripts.run_rules           # detect anomalies (schedule every 5 min)
python -m sentinelops.scripts.run_daily_summary   # build + deliver the daily summary (once a day)
```

In production the same entry points run from EventBridge Scheduler, a cron-based ECS task or a Kubernetes CronJob. The rule runner is idempotent per time window, so duplicate executions are harmless.

### 5. Demo without Stripe

```bash
python -m sentinelops.scripts.seed_demo_anomalies
curl "http://127.0.0.1:8000/api/v1/anomalies?only_open=true&demo_only=true&sort=severity_desc"
```

Seeded anomalies carry a `[demo]` title prefix and `evidence.demo = true`; they are reused instead of duplicated on re-runs, and `demo_only=true` keeps them apart from real traffic.

---

## Repository layout

```
src/sentinelops
├─ api/v1/routers/         health, stripe_webhook, anomalies
├─ api/v1/schemas/         Pydantic response models
├─ core/                   config (pydantic-settings), rule definitions, status constants
├─ db/                     engine/session, Base, create_all helper
├─ integrations/stripe/    signature verification + event parsing
├─ models/                 Event, Anomaly, DailySummaryDelivery
├─ services/
│  ├─ events_ingest        idempotent save (verified / invalid)
│  ├─ rules_runner         window bucketing, dedupe, Slack alert
│  ├─ anomaly_lifecycle    allowed transitions + timestamps
│  ├─ notifications/       Slack sender and message template
│  └─ reporting/           aggregation → compose → AI insight → Slack delivery
└─ scripts/                init_db, run_rules, run_daily_summary, seed_demo_anomalies
alembic/versions/          schema revisions
```

- `PROJECT_NOTES.md` — the development log behind v0.1–v0.5 (what changed and why).
- `deployment_readiness.md` — local quickstart and the demo scenario checklist.
- Root files `check_alembic_version.py`, `check_table.py`, `rollback_version.py`, `seed_one_event.py` are ad-hoc debugging helpers, not part of the application.

---

## Design principles

1. **Ingestion stays dumb and fast.** Verification and storage only; analysis happens later, in a batch.
2. **Analysis is idempotent.** Same rule + same window = one open anomaly, no matter how often the runner executes.
3. **AI never decides.** It receives aggregated signals and writes 3–5 neutral sentences. Numbers, thresholds, severity and the overall status are computed in code.
4. **AI is optional and bounded.** One call per day, fixed input, classified failures, and a summary that ships regardless.

## Linting

```bash
ruff check src
```

Ruff is configured in `pyproject.toml` (line length 100, `E`, `F`, `I`, `B`). There is no automated test suite in the repository yet.
