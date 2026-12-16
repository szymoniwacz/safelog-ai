# Engineering reference

Commands and paths below are relative to the repository root unless stated otherwise.

- [Product requirements](../context/foundation/prd.md)
- [Certification readiness and technical evidence](../context/certification/certification-readiness.md)
- [Architecture report](../context/certification/architecture-report.md)
- [Deployment plan](../context/deployment/deploy-plan.md)

## Code review agent (M5L2 + M5L3)

TypeScript agent in `packages/code-reviewer/` — local CLI (M5L2) and GitHub Actions on pull requests (M5L3).

### Local review

Environment load order:

1. repo root `.env` (fallback — same `OPENAI_API_KEY` as SafeLog analyze)
2. `packages/code-reviewer/.env` (optional; overrides only keys defined there)

See `packages/code-reviewer/.env.example`. No package-local `.env` is required when root `.env` is set.

```bash
cd packages/code-reviewer && npm install
git diff | npm run review
```

### CI review (M5L3)

Workflow: `.github/workflows/ai-code-review.yml` — runs on same-repository PRs to `main` on opening, synchronization or reopening, and when label `ai-cr:review` is added.

| Secret | Required |
|--------|----------|
| `OPENAI_API_KEY` | yes |
| `CODE_REVIEWER_MODEL` | no (defaults to `OPENAI_MODEL` / `gpt-4o-mini`) |

Create labels once in the repo: `ai-cr:passed` (green), `ai-cr:failed` (red), `ai-cr:review` (manual re-run trigger).

Fork PRs are skipped (no secrets on untrusted code). Reviews are **advisory** — labels only, no merge gate in v1.

Requirements: [archived CI/CD code review requirements](../context/archive/2026-06-18-ci-cd-code-review/requirements.md).
