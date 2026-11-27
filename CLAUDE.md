# Humperdinck downloads - instructions for Claude and other coding agents

Keep this file and `AGENTS.md` consistent.

## Merge and deploy authorization (owner decision, November 27, 2026)

Standing permission from the owner (Brian) for Claude, including scheduled routine runs with nobody watching. Claude may merge **its own** branches into `main` and run this repository's production deploy workflow (for example `deploy.yml`) without asking first, but only when **all** of these hold:

1. **Tests pass:** every test suite the repository defines passes on the exact commit being merged, after it has been brought up to date with the latest `main`.
2. **No new migrations:** the change adds no database migrations or schema changes. Changes that need a migration still need the owner. Claude may answer "migrations applied" in a deploy workflow only when the change adds none and the workflow's own preflight schema check passes.
3. **Production checked first:** Claude inspects the currently deployed production version before deploying and does not deploy over production code that is newer than `main` or not in `main`.
4. **No gates bypassed:** the deploy workflow's checks, rollback-target recording and any GitHub environment approvals stay in place. No force-pushes to `main`, and no disabled or skipped tests.
5. **Verify and roll back:** after deploying, Claude verifies the change live. If production is broken, Claude rolls back using the repository's rollback process and records what happened.

This does **not** cover: branches or PRs by ChatGPT or people, pricing/legal/payment-policy decisions, secrets or credentials, or deleting data. Those still need the owner. Record the merge commit, the deployed version and the live verification in the portfolio tracker task.
