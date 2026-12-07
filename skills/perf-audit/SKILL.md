---
name: perf-audit
description: "Performance audit command. Audits the current project against a 35-item checklist (frontend, network, API, database, measurement, mobile) and marks an item done only with evidence in the code, then applies the fixes the user picks, one commit each, measured before and after. Uses the web-performance skill for the knowledge."
disable-model-invocation: true
argument-hint: "[audit | fix <items> | recheck] [route, folder or app]"
license: CC-BY-SA-4.0
metadata:
  author: Júlio Machado
  source: https://github.com/juliomachadome/tested-agent-skills
---

# /perf-audit

No new knowledge here: this command runs a fixed procedure and loads `web-performance` (and `engineering-playbook` for queries and migrations, `mobile-app-engineering` for native apps) for the facts. Paths such as `playbooks.md section 10` are inside the web-performance skill's own `references/` folder (open them through the skill, not the project); `references/checklist.md` sits next to this file.

The rule that matters most: **an item is "done" only with evidence found in this session** (file:line, config value, command output). Memory, git history, docs that describe intent, or "it is probably there" do not count.

## Modes

| Typed | Does |
|---|---|
| `/perf-audit` or `/perf-audit audit [scope]` | Phases 1-4. Changes no code. Ends by offering the fixes. |
| `/perf-audit fix 21 22 3` (item numbers) or `fix top` | Phase 5 on those items. The typed list replaces phase 4 for in-code changes only; the "ask separately" rules still apply. No `docs/perf-audit.md`: run the audit first. Report written at another commit: recheck the chosen items before changing them. |
| `/perf-audit recheck` | Re-audits items changed in phase 5 plus every `partial` and `missing`, and updates the report. |

`$ARGUMENTS` holds the mode and scope. No scope: the whole repository, deepest on the most used routes or screens.

## Safety rules (all phases)

- **Secrets:** read `.env.example` and config, never the values in `.env*`. Never copy keys, passwords or full connection strings into the report, chat or commits; record only host, region and variable names.
- **Databases:** run `EXPLAIN` only after confirming the host is localhost, a container or a throwaway database (read the host, never print credentials). `EXPLAIN ANALYZE` executes the statement: use it only on `SELECT`; for writes use plain `EXPLAIN` or wrap in `BEGIN; ... ROLLBACK;`. Otherwise mark the item "not measured".
- **Builds and tests:** before running a build or test suite, check which database and API keys the environment points to (a build can pre-render pages against a real database; tests can send email or charge a sandbox). Not local or test: ask first. Never load `.env.production`.
- **Network:** no `npx`, package installs or downloads without asking. Request a deployed URL only if the user gave or confirmed it in this session, one request per URL, never behind auth.
- **Git:** never `git stash` (bare), `reset --hard`, `checkout .` or `add -A` in the user's project.

## Phase 1. Context (before auditing)

Read CLAUDE.md or AGENTS.md, README, `package.json` (or the language's manifest), framework config, deploy config (Vercel, Railway, Fly, Docker, serverless YAML), `.env.example`, ORM schema and migrations. Record in 6 lines:
- **Type:** web SSR, web SPA, static site, mobile app, backend/API, or a combination.
- **Stack** and versions; **host and region** of app and database (from config; if not found, "not verified").
- **Database** and access layer (ORM, query builder, raw SQL, Supabase client).
- **Size now:** users, requests per second, rows in the biggest tables, from config, docs, analytics or seed data. Nothing found: "assumed small, not verified".
- **Most used routes or screens:** from analytics, logs or router order if available; otherwise name the entry route, the main authenticated screen, and the one that earns money.
- **Items that do not apply** to this type (SSR for a native app, cold start for a static site).

## Phase 2. Audit

Open `references/checklist.md`. For each of the 35 items run its detection steps, read the hits, and decide a status.
- **Order:** first, in depth, items 21 (N+1), 22 (indexes), 23 (columns) and the most used routes; then the rest.
- **Statuses:** `done` (evidence that it is in place where it matters), `partial` (in place somewhere, missing on a route that matters), `missing` (evidence it is absent, such as a list endpoint with no limit), `n/a` (does not apply, with the reason), `not verified` (no evidence either way, or it lives outside the repo such as host settings).
- No evidence means `not verified`, never `done`. A search with no hits is evidence of `missing` only when the search would have found the thing (say which search).
- An `n/a` that depends on size needs a measured or configured bound; an assumed size gives `not verified`.
- Measurement: run what exists without new tooling and within the safety rules (build output with route sizes, the project's bundle analyzer, `EXPLAIN` on a local database, Lighthouse CLI if installed). Anything not run is "not measured".

## Phase 3. Report

Write `docs/perf-audit.md` in the project (or where the project keeps reports) and show the summary in the chat. Always list all 35 rows; mobile rows on a web project and web rows on a native app are `n/a` with the reason.

```
# Performance audit - <project> - <date> - commit <sha>
Context: <the 6 lines from phase 1>

| # | Item | Status | Evidence (file:line, config or command) | Suggested fix |
|---|------|--------|------------------------------------------|---------------|

Count: done N, partial N, missing N, n/a N, not verified N = 35

## Top 3 fixes for the current size
1. <fix> - why it matters now - how to measure before and after (tool, route, profile, metric)

## Only worth it at a larger size
- <item> - trigger (for example "when p95 of /api/x passes 500 ms at peak", "above N req/s", "when the table passes N rows")

## Seen on the way (not fixed here)
- <security or correctness issue> - file:line - which skill owns it
```

Check the count sums to 35 before showing it. Rank the top 3 by expected effect at the **current** size, cheap structural fixes first (`app-speed-pass.md` gives the order). Redis, more instances and region moves go to the larger-size list unless the evidence shows the need today.

## Phase 4. Offer the fixes

Ask with AskUserQuestion (or in plain text if it is not available): multi-select, at most 4 options, the top 3 as separate options plus "all missing items that are safe to change in code". Stop if the user picks none. Never start phase 5 without this answer or a typed `fix` list.

## Phase 5. Fix

1. **Branch:** run `git status`. Dirty tree or detached HEAD: stop and ask. Create `perf/<short-name>` from the current HEAD unless the user names a branch.
2. **Baseline:** run the project's lint, type check and tests (within the safety rules); record what already fails so it is not blamed on the fix.
3. **One item per commit,** smallest diff that closes it, following the project's patterns. Stage only that item's files (`git add <paths>`). Test-first where a test can express it: a query-count assertion for N+1, a LIMIT test for pagination, a header test for cache, a bundle-size budget for splitting.
4. **Measure** the item before and after with the same method as the report. If it cannot be measured here, write "expected, not measured" in the commit body and in the report.
5. **Ask separately before:** installing or removing any package or editing a lockfile; database migrations (write the migration file, never run it against a non-local database; for large tables use the non-blocking form such as `CREATE INDEX CONCURRENTLY`, which cannot run inside a transaction, so check the migration tool does not wrap it); dropping an index or column; `Cache-Control`, CDN or CORS changes on any route that can carry user data; connection-pool or pooler-mode changes; retries or timeouts on payment, email or other non-idempotent calls; re-encoding or deleting stored user files; region, host or new infrastructure (Redis, queue service, CDN); scaling instances; CI or workflow changes; env vars or secrets; any change in auth, payment or data-deletion paths.
6. After each commit run the checks again; a new failure is fixed or the commit is undone with `git revert`.
7. **Update the report:** new status, new evidence (file:line of the fix, test name, before and after numbers).
8. Do not push or open a pull request unless the user asks.

## Final message

Five lines at most: what changed (items and commits), measured gains, what is "expected, not measured", what still needs the user (infra, migrations, decisions), and where the report is.

## Boundaries

- Knowledge and thresholds: `web-performance`. Query and migration design: `engineering-playbook`. Native app specifics: `mobile-app-engineering`. Security findings go to "Seen on the way" (`software-security`), not fixed here.
- Large repositories: an Explore subagent may inventory one area (for example "all database calls in loops"); the audit decisions and fixes stay in the main session.
