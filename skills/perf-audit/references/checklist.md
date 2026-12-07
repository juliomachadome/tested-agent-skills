# Checklist with detection steps

For each item: **Detect** (what to search and read; patterns are examples, adapt them to the stack found in phase 1), **Done when** (the evidence that counts), and **Fix** (where the knowledge lives; paths are inside the web-performance skill's `references/` folder unless another skill is named). The safety rules in `SKILL.md` apply to every command below. A grep hit is a lead, not evidence: open the file and confirm. Prefer the project's own search tool; the patterns below are written for `grep -rnE` or ripgrep.

## Frontend and app

**1. Skeleton or placeholder while loading**
Detect: loading components and states (`loading.tsx`, `Suspense fallback`, `isLoading`, `isPending`, `Skeleton`, `placeholder`) on the most used routes; screens that render nothing or a lone spinner while fetching.
Done when: the main data screens show a placeholder shaped like the content, with reserved size (no jump when data lands).
Fix: `app-speed-pass.md` step 6; `ux-design` for the pattern.

**2. Images in WebP or AVIF, compressed before or at upload**
Detect: image files in `public/`, `assets/`, `static/` by extension and size (`find ... -size +200k`); image component use (`next/image`, `<picture>`, an image CDN with `format=auto`); upload handlers (resize or convert step, or none).
Done when: shipped images are modern formats or served through a converting pipeline, and uploads are resized or converted server-side.
Fix: `playbooks.md` section 3.

**3. Lazy loading of offscreen images**
Detect: `loading="lazy"` or the framework default; **also check the LCP image is not lazy** (hero, first product image) and has priority.
Done when: below-the-fold images are lazy and the LCP image is eager with high priority. A lazy LCP image makes this item `partial` at best.
Fix: `playbooks.md` section 3.

**4. Debounce and cancel on search and autocomplete**
Detect: search inputs (`onChange` near `fetch`, `useQuery` keyed by the input, `search`, `autocomplete`, `combobox`); look for `debounce`, `useDeferredValue`, `setTimeout` clearing, `AbortController`, `signal`.
Done when: requests wait for a pause and stale responses are cancelled or ignored.
Fix: `playbooks.md` section 10.

**5. Long lists virtualized**
Detect: `.map(` rendering rows from API data with no limit; list libraries (`react-window`, `@tanstack/react-virtual`, `FlashList`, `FlatList` props). Compare to the real maximum count (size from phase 1).
Done when: unbounded lists are paginated on the server and virtualized when one screen can hold hundreds of rows; `n/a` when the count is bounded small (say so with the bound).
Fix: `assets-js-images-fonts.md` section 6.

**6. No unnecessary re-renders**
Detect: context providers holding fast-changing values at the root; objects or functions created inline and passed to memoized children; state lifted far above where it is used; effects that set state from props (`useEffect` + `setState` derived data). Use the React Profiler only if you can run the app.
Done when: a profile shows no hot re-render on the main screens. Never `done` without a profile; with clean code but no profile, `partial` or `not verified`.
Fix: `diagnosis-playbook.md` (INP), `engineering-playbook` frontend reference.

**7. Optimistic UI updates**
Detect: mutations (`useMutation`, `onMutate`, `useOptimistic`, `mutate(` with optimistic data) on frequent small actions (toggle, like, check-in, rename).
Done when: frequent small reversible actions update immediately with rollback on error. Payments or irreversible actions must **not** be optimistic.
Fix: `app-speed-pass.md` step 6.

**8. JS split per route (web)**
Detect: framework with route-level splitting (Next.js, Remix, SvelteKit, Nuxt do it by default); `"use client"` at the top of layouts or whole pages; heavy libraries imported at top level (charts, editors, maps, date libraries); `dynamic(`, `React.lazy`, `import(`. Build output route sizes if a build runs.
Done when: routes are split and heavy, interaction-only modules are loaded on demand.
Fix: `playbooks.md` section 5.

**9. Third-party scripts loaded late (web)**
Detect: `<script src=` to other origins in the document head or root layout; `next/script` `strategy`; tag managers, chat widgets, pixels, replay tools.
Done when: third-party scripts are `async`/`defer`, after load or interaction, or behind a facade.
Fix: `playbooks.md` section 7.

**10. SSR or SSG where it makes sense (web)**
Detect: marketing and content pages that fetch on the client; pages made dynamic by accident (cookies or headers read in a shared layout, force-dynamic settings); revalidation settings. Build output marks static vs dynamic routes.
Done when: public pages are static or server-rendered; per-user pages are server-rendered or justified as client.
Fix: `app-speed-pass.md` step 3.

**11. Fonts self-hosted, few weights**
Detect: links to font CDNs (`fonts.googleapis.com`), `@font-face`, `next/font`, number of families and weights declared.
Done when: self-hosted WOFF2 (or framework font loader), 1-2 families, only the weights used.
Fix: `playbooks.md` section 4.

**12. Unused dependencies removed; bundle or app size known**
Detect: compare `package.json` dependencies against imports, config files (eslint, postcss, tailwind, babel, jest) and `scripts`; run `npx knip --dependencies` only if the user approves (it downloads code and loads project config), never with `--fix`, and treat its output as leads; duplicates of one job (two date, HTTP or icon libraries); heavy imports for one helper.
Done when: no unused or duplicate runtime dependencies and route JS (or app binary size) is measured. Before proposing a removal, grep config files and scripts for the name; removal itself needs the user's ok (SKILL.md phase 5).
Fix: `assets-js-images-fonts.md` section 1.

## Network

**13. Brotli or gzip compression**
Detect: host or CDN config (Vercel, Netlify, Cloudflare compress by default; nginx `gzip`/`brotli`; Express `compression`). If the user gave or confirmed a deployed URL in this session: `curl -s -o /dev/null -D - -H 'Accept-Encoding: br,gzip' <url of a JS or HTML file over 1 KB>` (a GET; HEAD requests and tiny files can omit compression) and read `content-encoding`.
Done when: the header shows compression, or the compressing platform and its config are shown in the repo with nothing disabling it. Platform default with no header seen: `not verified`.
Fix: `playbooks.md` section 8b.

**14. Static files via CDN**
Detect: host type (platforms with a built-in CDN), asset URLs, CDN config files. Server-only hosting with assets served by the app process is `missing`.
Done when: static assets are served from a CDN edge. Settings outside the repo: `not verified` unless shown.
Fix: `caching-cdn-sw.md`.

**15. Client cache for static files**
Detect: `Cache-Control` set in config or middleware (`headers()` in framework config, nginx `expires`, Express `static` options); hashed filenames in the build.
Done when: hashed assets get a long `immutable` cache and HTML revalidates; per-user responses are not publicly cacheable. Framework or platform defaults count when the framework and version are identified and the config does not override them (say which default).
Fix: `playbooks.md` section 6.

## API

**16. No duplicate calls**
Detect: the same endpoint fetched by several components on one screen; `fetch` inside `useEffect` without a server-state library; refetch on every focus or mount without need. Ignore development-only Strict Mode double effects.
Done when: one source per resource per screen (shared query key, server-side fetch, or per-render memoization).
Fix: `app-speed-pass.md` step 6.

**17. Pagination**
Detect: list endpoints and queries without `LIMIT`/`take`/`range`/`limit(`; `OFFSET` with large page numbers; client fetching all rows and slicing.
Done when: every list endpoint has a server-side limit with a maximum, keyset where lists grow large. Never `n/a` for an endpoint with no limit.
Fix: `playbooks.md` section 8, `postgres-performance.md`.

**18. Timeout and retry on external APIs**
Detect: outbound calls (`fetch(`, `axios`, SDK clients for payments, email, AI, maps) and their options (`timeout`, `signal`, `AbortSignal.timeout`, client `maxRetries`).
Done when: every outbound call has a timeout and a bounded retry with backoff (retries only for idempotent requests or with an idempotency key).
Fix: `app-speed-pass.md` step 2, `backend-latency.md`.

**19. Independent requests in parallel**
Detect: consecutive `await` of independent calls in handlers, loaders and server components; client screens firing requests one after another in effects.
Done when: independent calls use `Promise.all`/`allSettled` or are combined into one server fetch.
Fix: `app-speed-pass.md` step 2.

**20. Streaming AI responses (only if the wait is visible)**
Detect: AI SDK calls and whether they stream (`stream: true`, `streamText`, SSE responses, `ReadableStream`); the UI waiting for a full answer.
Done when: user-visible AI answers stream end to end with cancel on leave; `n/a` for background AI jobs.
Fix: `playbooks.md` section 11, `llm-engineering`.

## Backend and database

**21. N+1 queries** (audit first, in depth)
Detect: database calls inside loops or per-item maps (`for`/`.map(`/`forEach` containing `await db.`, `prisma.`, `supabase.from(`, `.query(`), including `Promise.all(ids.map(id => db...))` and `.map(async ...)`; search multi-line (`rg -U`), since the loop and the query are usually on different lines; ORM lazy relations accessed in a loop; GraphQL resolvers without a batching loader. Trace the most used endpoints end to end.
Done when: each main endpoint runs a bounded number of queries independent of row count, ideally asserted in a test.
Fix: `playbooks.md` section 8 item 5.

**22. Indexes covering the most frequent queries** (audit first, in depth)
Detect: list the frequent queries (main endpoints) with their `WHERE`, `JOIN` and `ORDER BY` columns; compare with indexes in migrations or schema (`CREATE INDEX`, `@@index`, `index: true`); foreign keys without an index; RLS policy columns. If a local database is available (SKILL.md safety rules), run `EXPLAIN (ANALYZE, BUFFERS)` on the `SELECT`s.
Done when: each frequent query has an index matching filter then sort order. Judge by the index definition against the predicate; a seed database with few rows often picks a sequential scan even with the right index, so a seed-data plan neither proves nor disproves the item (record the plan as not verified at real volume).
Fix: `playbooks.md` section 8, `postgres-performance.md`.

**23. Only needed columns and relations** (audit first)
Detect: `SELECT *`, `.select('*')`, ORM calls without `select`, `include` of relations the screen does not use, large JSON or text columns returned in lists.
Done when: list and hot endpoints select only what the screen uses.
Fix: `app-speed-pass.md` step 1.

**24. Connection pool**
Detect: database client creation per request vs module level; pooler URL (transaction-mode port, pgbouncer or the provider's pooler) in env examples for serverless; pool size settings.
Done when: one pooled client per process (or a pooler on serverless) with a bounded size.
Fix: `postgres-performance.md`.

**25. Slow tasks in a queue**
Detect: email, PDF, image processing, AI batches, third-party webhooks or exports done inside request handlers; queue libraries or services (BullMQ, Inngest, QStash, SQS, Sidekiq, Celery, cron jobs).
Done when: work that can exceed about a second runs in a job with retry and idempotency, and the request returns quickly.
Fix: `backend-latency.md`, `engineering-playbook`.

**26. Cache of the most read data**
Detect: Redis or KV clients, framework data cache, HTTP cache headers on public API routes; which hot reads repeat identical queries.
Done when: hot shared reads are cached with TTL and invalidation, **or** `n/a` at the current size because queries are measured fast (an estimate gives `not verified`). Missing cache is rarely a top-3 fix for a small app.
Fix: `app-speed-pass.md` step 8.

**27. Server in the same region as the database**
Detect: region in deploy config (`regions`, `primary_region`, function region settings) and database region (host name pattern or provider config; record only host and region, never the connection string). Mismatch is a common default.
Done when: both regions are found and match. One of them not found: `not verified`.
Fix: `app-speed-pass.md` step 2.

**28. More than one instance or load balancing**
Detect: platform autoscaling (serverless scales by default), instance count in config, state kept in process memory (sessions, rate limits, uploads on local disk) that would break with several instances.
Done when: the app is stateless and can run more than one instance; `n/a` only with a measured or configured size, with the trigger (saturation) recorded.
Fix: `app-speed-pass.md` step 8, `software-architecture`.

## Measurement

**29. Tracing of slow requests**
Detect: OpenTelemetry setup (`instrumentation.ts`, `@opentelemetry/*`), APM or Sentry performance, request timing logs with IDs.
Done when: slow requests can be traced per stage with a trace or request ID in logs.
Fix: `observability-frontend.md`, `backend-latency.md`.

**30. Real-user metrics**
Detect: `web-vitals`, platform analytics with Web Vitals, Sentry or similar RUM; for mobile, startup and screen timing reporting.
Done when: field data per route (or screen) and release is collected.
Fix: `playbooks.md` section 1, `observability-frontend.md`.

**31. Tested on a weak phone and slow network**
Detect: Lighthouse CI config, performance budgets, test scripts with throttling, docs of a device test.
Done when: a repeatable test on a phone profile exists (CI or documented routine). Otherwise `missing` (or `not verified` if done outside the repo and not shown).
Fix: `playbooks.md` sections 1-2.

## Mobile apps only

**32. Cold start time**
Detect: work at app start (synchronous storage reads, large JSON, SDK initialization in the root), splash handling, any startup measurement.
Done when: startup work is deferred and a cold-start number exists.
Fix: `clients-mobile-offline.md`, `mobile-app-engineering`.

**33. Image cache**
Detect: image component with disk cache (`expo-image`, `FastImage`, platform caches), remote image sizes.
Done when: remote images are cached and requested at display size.
Fix: `mobile-app-engineering`.

**34. Real offline behaviour**
Detect: offline storage (SQLite, MMKV, query persistence), queue of offline writes with idempotency keys, conflict rule, network state handling.
Done when: what works offline is defined and implemented, writes replay safely, or offline is declared out of scope.
Fix: `clients-mobile-offline.md`.

**35. Animations off the UI thread**
Detect: animation libraries running on the UI thread (Reanimated worklets, native driver) vs JS-driven `setState` animations; layout-property animations.
Done when: animations run on the UI or compositor thread and animate transform and opacity.
Fix: `mobile-app-engineering`.
