# App speed pass (ordered, step by step)

Use when someone wants a whole app made fast in one pass ("my app is slow, fix everything", a checklist of 30 speed tips, an app generated quickly with AI tools that nobody has profiled yet). The tips people paste are usually right one by one and wrong as a list: no order, no measurement, and a few that hurt when applied blindly. This file gives the order, the check for each step, and when **not** to do it. Tags as in `SKILL.md`: **[C]** consensus, **[W]** weak (practice, vendor blogs), **[M]** measured in this project. Deep facts live in the files named per step. To audit a repository against this pass with evidence and then fix, the user types `/perf-audit` (the `perf-audit` command).

## Rules for the pass

- Step 0 is not optional. Without a baseline you cannot tell which of the next steps mattered, and you cannot stop.
- Work top-down. Earlier steps are cheaper and remove whole classes of later problems (a page that is static needs no Redis).
- One change per measurement inside a step when the step is large; small mechanical fixes in the same step can ship together.
- Stop a step when its check passes. Do not do a step because it is on the list.
- Every step ends with a guard (test, budget, assertion) or the gain decays at the next feature.

## Step 0. Baseline (half a day)

- Pick the 3 routes that matter (highest traffic, the one that earns money, the slowest complaint) and the 3 API endpoints they call.
- Field: CrUX or own RUM at p75 per route (`core-web-vitals.md`, `observability-frontend.md`). None yet: add `web-vitals` with release tag now; everything until it has data is lab.
- Lab: production build, phone profile (4x CPU slowdown, slow 4G or the audience p75), median of 3-5 runs. Test on one real mid-range phone at least once; desktop on office Wi-Fi proves nothing for phone users. **[C]**
- Backend: p50/p95/p99 per endpoint and query count per request from logs or traces; costly statements from `pg_stat_statements` (`playbooks.md` section 8, item 1).
- Write the numbers in the report template (`playbooks.md` section 9). This is the "before".

## Step 1. Database and query shape (biggest wins on data apps)

Check: query count per request, `EXPLAIN (ANALYZE, BUFFERS)` on the slow ones with realistic volume.
- N+1 → one query with a join or `= ANY($1)`; assert the count in a test.
- Missing index on the filter + sort columns → index in that order; confirm the plan uses it.
- No `LIMIT`, or deep `OFFSET` pagination on a growing list → `LIMIT` always, keyset pagination once it grows, a server-side max the client cannot raise.
- `SELECT *` on wide rows or ORM loading whole graphs → only the columns the screen uses.
- Row-level security (Supabase and similar): policies that call a per-row function (`auth.uid()` without wrapping it in a subselect) and unindexed policy or foreign-key columns make every query slower (`postgres-performance.md`, RLS section).
Guard: query-count assertion, LIMIT in the query test. Depth: `playbooks.md` section 8, `postgres-performance.md`.

## Step 2. Server, network and outbound calls

Check: per-stage timings for one slow request (network, app, database, external).
- Server and database in different regions → same region; each cross-region round trip multiplies with chatty code. **[C]**
- New connection per request on serverless → a pooler (transaction mode, which breaks session features such as named prepared statements unless the driver is configured for it) and a bounded pool (`postgres-performance.md`).
- Auth or session check on every request (middleware or a server helper that calls the auth provider over the network) → verify the token locally where the provider allows it, call the network only where you need fresh user data, and keep the auth service in the same region. Common hidden TTFB cost in generated apps. **[W]**
- External API without a timeout → timeout on every outbound call plus a retry ceiling; one slow vendor must not hold a request or a worker forever. Browser and Node: `fetch(url, { signal: AbortSignal.timeout(ms) })` aborts with a `TimeoutError`; the timer counts active time, so it pauses while the page sits in the back/forward cache **[C]** (MDN, entry 45). To also let the user cancel, combine signals with `AbortSignal.any([userSignal, AbortSignal.timeout(ms)])`. Checking for both `TimeoutError` and `AbortError` is a cheap safety net for older runtimes **[W]** (not verified).
- Independent awaits in sequence (`await a(); await b();`) → run them in parallel (`Promise.all` or `allSettled` when one may fail). Mind fan-out tail risk: N parallel calls are as slow as the slowest. **[C]**
- Slow work in the request (email, PDF, image processing, AI batch, webhooks to third parties) → enqueue and answer at once; idempotency key on the job; show status to the user. Depth: `backend-latency.md`.
Guard: p95 assertion in a load test on seed data.

## Step 3. Render less on the client

Check: JS per route on the production build (analyzer), LCP breakdown, INP breakdown.
- Client-rendered pages that could be static or server-rendered → server or build-time rendering by default, client code only at interactive leaves (`playbooks.md` section 5).
- Pages that turned dynamic by accident (reading cookies or headers, or a force-dynamic setting, in a shared root layout) → the marketing page can no longer be cached or prerendered. Check the build output, which marks each route static or dynamic, and keep per-user reads out of shared layouts. Use time-based revalidation for content that changes rarely. Exact APIs differ by framework version.
- Route loading states (a loading file or Suspense boundary) so the shell paints while data streams; keep link prefetching for likely next pages.
- One big bundle → split per route; dynamic import for modals, editors, charts, maps.
- Heavy or duplicate libraries that *are* imported (two date libraries, a large utility package for one helper) → consolidate on one or a native API, then re-measure route JS. Packages that are never imported do not reach the bundle: remove them for install time, build time and supply-chain surface, not for speed (`assets-js-images-fonts.md` section 1, "Dead and duplicate dependencies").
- Third-party scripts in `<head>` → after load or interaction, facade for embeds, or remove (`playbooks.md` section 7).
Guard: JS budget per route in CI.

## Step 4. Images and fonts

Check: LCP element and its bytes; total image bytes per page.
- AVIF or WebP, sized to the display x 2, `srcset` + `sizes`, dimensions set (`playbooks.md` section 3).
- `loading="lazy"` only below the fold. **Never on the LCP image** (the most common harm from applying the tip list blindly). **[C]**
- Self-hosted WOFF2, 1-2 families, few weights, one preload at most (`playbooks.md` section 4).
Guard: image bytes ceiling, Lighthouse CI LCP assertion.

## Step 5. Delivery and caching

- Static files from a CDN; Brotli (else gzip) for text; HTTP/2 or 3 (`playbooks.md` section 8b).
- Hashed assets `max-age=31536000, immutable`; HTML revalidates; per-user responses `private` or `no-store` (`playbooks.md` section 6).
Guard: a test that fetches one hashed asset and one HTML page and asserts the headers.

## Step 6. Perceived speed (after real speed, not instead of it)

- Skeleton shaped like the content for waits of roughly 1-10 s, no layout jump when data lands; under about 1 s a skeleton flashes, so show nothing or keep the old content. Over 10 s: progress with steps or move the work to a job. **[W]** (NN/g guidance; see `ux-design`).
- Optimistic update for small, likely-to-succeed actions (like, toggle, rename, reorder): update the screen, send, roll back with a visible message on failure. Not for payments, irreversible or permission-dependent actions. **[W]**
- Search and autocomplete: debounce, cancel stale requests, cache results (`playbooks.md` section 10).
- Duplicate API calls (the same fetch from several components, refetch on every focus or mount) → on the client, one server-state library with request dedup and cache (TanStack Query or SWR); on the server, per-render memoization (`React.cache` or the framework's fetch memoization within one request). React Strict Mode runs effects twice only in development: do not count those requests or remove Strict Mode. Count requests per screen on a production build, before and after. **[W]**
- AI answers: stream tokens end to end (`playbooks.md` section 11); on serverless, set the function region next to the model provider or database it waits on and a maximum duration that covers the longest answer (check the platform's current limits).

## Step 7. Interaction cost (INP)

Check: INP attribution, React Profiler.
- Long lists → server limit first, then virtualize (`assets-js-images-fonts.md` section 6).
- Re-renders on every keystroke → move state down, split components, memoize only what the profile shows; `useDeferredValue` or a transition for heavy updates. Depth: `diagnosis-playbook.md` (INP), `engineering-playbook`.

## Step 8. Only if the measurement still asks for it

- **Redis or another cache** for hot, shared, read-heavy data after steps 1-2: TTL, complete key, invalidation on write, behaviour when the cache is down, same region as the app (a remote cache can be slower than an indexed query). **[W]**
- **More instances behind a load balancer** when CPU or concurrency saturates (above roughly 70-80% utilization queues grow) and the app is stateless (sessions, uploads, rate limits not in process memory). Before that, it adds cost and moving parts. Deploy mechanics: `cloud-deploy-ops`; design: `software-architecture`.

## Step 9. Lock the gains and keep watching

- Budgets in CI (JS per route, Lighthouse assertions, query count, p95 in a load test).
- RUM per release with alert on p75 regression; traces (OpenTelemetry or the platform's tracing) on the slow endpoints with the trace ID in logs and error screens (`observability-frontend.md`).
- Re-run step 0 on the same routes and profiles; report before and after per step. A step with no measured change is reported as such, not as a win.

## Traps when the pass comes from a pasted tip list

| Tip as pasted | What goes wrong | Do instead |
|---|---|---|
| "Lazy-load the images" | LCP image lazy, LCP gets worse | Lazy only below the fold; LCP image eager with high priority |
| "Cache in Redis" first | Stale or cross-user data, extra hop, bill per command | Fix query and index first; cache only measured hot reads |
| "Several instances" early | Cost, in-memory state breaks | Stateless first, scale on measured saturation |
| "Skeleton everywhere" | Flashing on fast loads, hides real slowness | Only for 1-10 s waits; fix the wait itself first |
| "Optimistic UI" everywhere | Lies on payments or permission errors | Only small reversible actions with rollback |
| "Streaming AI" | Buffered by proxy or compression, user sees nothing until the end | Check headers end to end (`playbooks.md` section 11) |
| No measurement step | Nobody knows what helped; regressions return | Step 0 and step 9 |
