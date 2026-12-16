# SafeLog AI

SafeLog AI is a Rails application for investigating multi-source incident logs without sending raw sensitive data to an AI provider. Paste application, infrastructure and browser logs into one debugging case, redact sensitive values deterministically, correlate the sanitized evidence and generate a hypothesis-framed report.

**Stack:** Ruby on Rails 8.1 · SQLite · Devise · Active Record Encryption · optional OpenAI adapter.

- Investigate multiple sources in one authenticated case; inspect redaction findings and shared correlation signals.
- Persist sanitized evidence only; keep raw-to-placeholder mappings in memory for the request.
- Produce structured hypotheses with uncertainty, and copy or export the Markdown report.

**Try it:** [Local setup](#getting-started) · [Demo walkthrough](#demo-flow) · [Hosted demo](https://safelog-ai.fly.dev/) (use synthetic inputs only; no live AI output is required).

![SafeLog AI dashboard with case intake actions](context/certification/screenshots/builder/03-dashboard.png)

*Historical Playwright capture, June 26, 2026, using a synthetic certification account. The screenshot shows the optional reviewer demo loader; it is disabled by default in production.*

[Sanitized case and redaction findings](context/certification/screenshots/builder/05-case-redaction-summary.png) · [Correlation and hypothesis report](context/certification/screenshots/builder/06-hypothesis-report.png) · [All capture evidence](context/certification/screenshots/builder/README.md)

## Data flow

```mermaid
flowchart TD
    A["Multi-source log intake"] --> B["Deterministic redaction in memory"]
    B --> C["Persist sanitized evidence (encrypted text)"]
    C --> D["Extract correlation signals on Analyze"]
    D --> E["AI adapter: fake or configured OpenAI"]
    E --> F["Validate hypothesis-framed report"]
    F --> G["Display and Markdown export"]
```

The AI step receives sanitized input and correlation signals, never raw logs or the raw-to-placeholder mapping. The application cannot guarantee detection of every possible sensitive value; test redaction rules with representative synthetic inputs before changing them.

See the [product requirements](context/foundation/prd.md), [architecture](#architecture-brief), and [limitations](#mvp-limitations).

## Security principles

- **No raw log persistence** — pasted log text exists only transiently during the current request/process. The database stores sanitized content and redaction metadata, never raw input.
- **In-memory redaction** — raw-to-placeholder mappings stay in memory only and are never persisted, logged, or sent to AI.
- **Sanitized evidence to AI** — the AI adapter receives redacted log text and correlation signals only.
- **Hypothesis-framed reports** — AI output is structured as hypotheses, not definitive root-cause conclusions.
- **Encryption at rest** — `customer_reference`, `sanitized_content`, correlation payloads, and AI report bodies use Active Record Encryption.

## Getting started

Use [mise](https://mise.jdx.dev/) for Ruby and Node (see [`.mise.toml`](.mise.toml)). Install gems into `vendor/bundle` via Bundler:

```bash
git clone https://github.com/szymoniwacz/safelog-ai.git
cd safelog-ai
mise install
mise exec -- bundle config set --local path vendor/bundle
mise exec -- bundle install
```

Before running setup or creating cases, configure your own local credentials as described below. No private workflow or production credentials are required.

### First-time credentials / encryption setup

The checked-in encrypted credentials cannot be read without their matching master key. For an independent local clone, use your own development credentials; never ask for or reuse a production master key.

In a clean development shell without a production `RAILS_MASTER_KEY` or `OPENAI_API_KEY`, generate development-specific credentials and encryption keys:

```bash
mise exec -- bin/rails credentials:edit --environment development
mise exec -- bin/rails db:encryption:init
mise exec -- bin/rails credentials:edit --environment development
```

Merge the generated `active_record_encryption` block into the development credentials in the editor. Rails creates the environment-specific key if needed. The new environment-specific key is ignored by Git; keep it private, and do not commit local encrypted credentials changes for this demo. For a test run, configure test credentials separately or supply the three CI-style encryption variables below with independent test values.

In `test` and `production`, the code also supports `RAILS_ACTIVE_RECORD_ENCRYPTION_PRIMARY_KEY`, `RAILS_ACTIVE_RECORD_ENCRYPTION_DETERMINISTIC_KEY`, and `RAILS_ACTIVE_RECORD_ENCRYPTION_KEY_DERIVATION_SALT`. Development reads encryption keys from Rails credentials. CI supplies its own test-only values and `RAILS_MASTER_KEY` when configured; see [CI](.github/workflows/ci.yml), [encryption initializer](config/initializers/active_record_encryption.rb) and [deployment plan](context/deployment/deploy-plan.md).

```bash
mise exec -- bin/setup --skip-server
mise exec -- bin/dev
```

Open http://localhost:3000, then register or sign in (Devise). All case flows require authentication. Leave `OPENAI_API_KEY` empty to use the deterministic demo client.

## Demo flow

1. Open the dashboard at `/`.
2. **Load demo case** (development and test by default; optional on production via `SAFELOG_ENABLE_DEMO_LOADER`) — one-click checkout/payment-timeout fixture with three sources (Rails, CloudWatch, browser console). Same intake pipeline as manual submission; raw fixture values are redacted before persistence.
3. Or choose **New debugging case** and paste multiple log sources manually.
4. On the case page, review sanitized sources, redaction findings, and correlation signals.
5. Click **Analyze case** to run correlation extraction and AI analysis.
6. Copy or **download** the Markdown report when analysis succeeds.
7. **Edit** case metadata (title, description, customer reference, environment) from the case page or the cases index. Log sources cannot be changed after create.
8. **Delete** cases permanently from the index or case page (browser confirmation required). **Archive** is a separate soft-hide action; archived cases remain in the database and appear under the **Archived** filter.

The demo loader is off in production by default (`POST /debugging_cases/load_demo` returns 404). The deployment operator can enable it on Fly with `fly secrets set SAFELOG_ENABLE_DEMO_LOADER=true --app safelog-ai`. See [certification readiness](context/certification/certification-readiness.md) § **Public demo vs local load_demo** for reviewer guidance on https://safelog-ai.fly.dev/.

## AI client

| Environment | `OPENAI_API_KEY` | Client |
|-------------|------------------|--------|
| `test` | any | `Ai::FakeClient` (or deliberate invalid-response test double; no real providers) |
| `development` / `production` | unset | `Ai::FakeClient` (deterministic canned report) |
| `development` / `production` | set | `Ai::OpenAiClient` (OpenAI Chat Completions) |

When the fake client is active outside test, the dashboard and case page show a short **demo AI** notice. Analyze still runs end-to-end but returns deterministic sample hypotheses — not live OpenAI output.

**Fly reviewers:** https://safelog-ai.fly.dev/ ships without `OPENAI_API_KEY` by design. Sign in, create a case, click **Analyze case**, and expect the notice plus canned report text. That is the intended certification demo; set `OPENAI_API_KEY` in Fly secrets only when you want real provider output (`fly secrets set OPENAI_API_KEY="..." --app safelog-ai`).

Copy [`.env.example`](.env.example) to `.env` at the repo root; keep the API key blank for the fake client. In **development** and **test**, `dotenv-rails` loads `.env` on boot. Restart the server after changing keys.

```bash
mise exec -- bin/dev                   # http://localhost:3000
```

You can still export manually if you prefer:

```bash
set -a && source .env && set +a
mise exec -- bin/dev
```

## Code review agent (M5L2 + M5L3)

A separate TypeScript review tool lives in [`packages/code-reviewer/`](packages/code-reviewer/). It is not the SafeLog incident-analysis client.

### Local review

See the [local review setup](docs/engineering-reference.md#local-review).

### CI review (M5L3)

PR reviews are advisory, not a merge gate. See the [CI review setup and archived requirements](docs/engineering-reference.md#ci-review-m5l3).

## Production (Fly.io)

**URL:** https://safelog-ai.fly.dev/

GitHub Actions auto deploys on push to `main` (see `.github/workflows/fly-deploy.yml`); manual `fly deploy --app safelog-ai` remains available as a fallback. SQLite persists on a Fly volume at `/rails/storage`. Health check: `GET /up` (200).

**Public demo (reviewers):** sign up or sign in, then use **New debugging case** and paste multiple log sources manually. **Load demo case** is off on Fly by default; set `SAFELOG_ENABLE_DEMO_LOADER=true` as a Fly secret to show the one-click fixture for certification review. After case creation, redaction, analyze, export, and archive behave the same as locally. Full comparison: `context/certification/certification-readiness.md` § Public demo vs local `load_demo`.

## Quality gates

### Test layers

The counts below reflect the recorded certification evidence (June 26, 2026), not a newly executed test run. The current [CI workflow](.github/workflows/ci.yml) and [test plan](context/foundation/test-plan.md) define the gates.

| Layer | Command | Covers |
|-------|---------|--------|
| **RSpec (full)** | `mise exec -- bundle exec rspec spec/` | 280 examples — services, request specs, models, system; 100% line + branch coverage in full suite / CI |
| **Capybara system** | `mise exec -- bundle exec rspec spec/system` | 10 examples — server-rendered user flows via rack_test (in `bin/ci`) |
| **Playwright E2E** | `mise exec -- bin/e2e` | 23 total (19 functional + 4 opt-in capture) in real Chromium; optional before release — not in `bin/ci` |
| **Playwright a11y** | `mise exec -- bin/e2e e2e/accessibility.spec.ts` | axe WCAG A/AA spot-check (serious/critical) on dashboard, new-case form, cases index, and edit form; optional |

Partial `rspec` runs (single file or subdirectory) skip the SimpleCov minimum threshold; `bin/ci` and CI enforce 100% line + branch coverage on the full suite.

Playwright boots a **test** Rails server (`bin/e2e-server`) with the same CI encryption env vars as GitHub Actions.

Run individual gates:

```bash
mise exec -- bundle exec rspec spec/
mise exec -- bundle exec rspec spec/system   # Capybara user-flow specs
mise exec -- bin/e2e                        # Playwright browser E2E (installs Chromium on first run)
mise exec -- bin/rubocop
mise exec -- bin/brakeman --quiet --no-pager --exit-on-warn --exit-on-error
mise exec -- bin/bundler-audit
mise exec -- bin/importmap audit
```

Or run the full CI script (setup, RuboCop, bundler-audit, importmap audit, Brakeman, RSpec):

```bash
mise exec -- bin/ci
```

Tests use a fake AI client and assert that raw log values never persist or reach AI prompts.

**Dependency audit:** `Gemfile` pins transitive gems with known CVEs (`faraday`, `concurrent-ruby`); `bin/bundler-audit` runs in `bin/ci`.

## MVP limitations

- **Paste only** — no file uploads or external log integrations (CloudWatch, New Relic, etc.); source-type dropdown values are labels for pasted text only.
- **No production observability stack** — Rails default logging and `/up` health check only; Sentry/metrics/OTel parked in the [roadmap](context/foundation/roadmap.md).
- **Create-time intake** — log sources are submitted with the case; no adding sources after create (metadata can still be edited).
- **Synchronous analyze** — no background jobs; analysis runs in the request.
- **SQLite** — single-node MVP store; PostgreSQL is a future scale option.
- **Archive only** — cases can be archived but not unarchived (conscious post-MVP scope; see [roadmap](context/foundation/roadmap.md), Parked, and [test plan](context/foundation/test-plan.md) §7).
- **Server-rendered UI** — no React/Vite front end.

## Architecture (brief)

HTTP stays thin in `app/controllers/`. Domain logic lives in `app/services/`:

| Namespace | Role |
|-----------|------|
| `Redaction::` | In-memory redaction engine and placeholder registry |
| `Intake::` | Case submission validation and persistence pipeline |
| `Correlation::` | Cross-source signal extraction from sanitized content |
| `Analysis::` | Prompt building, AI orchestration, report parsing |
| `Ai::` | Client contract, fake/OpenAI adapters, response validation |
| `Demo::` | Environment-gated demo fixture loader |

Models: `DebuggingCase`, `LogSource`, `RedactionFinding`, `CorrelationSignal`, `AiReport`, `User`.

## Engineering evidence

[Architecture report](context/certification/architecture-report.md) · [Certification and test evidence](context/certification/certification-readiness.md) · [Engineering reference](docs/engineering-reference.md) · [Agent guidelines](AGENTS.md).
