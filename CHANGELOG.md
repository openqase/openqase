# Changelog

All notable changes to OpenQase will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- **Case study drafts from the scraper**: `POST /api/case-studies/drafts` lets the openqase-scraper review UI create an unpublished case study draft when a maintainer approves a candidate; the team finishes and publishes it in the admin CMS. Authenticated with a bearer token, and disabled unless `SCRAPER_API_TOKEN` is set. Slugs are generated from the title, with `-2`, `-3` on a clash.
- **Admin CMS browser smoke test**: `npm run test:e2e` runs a Playwright test against a local Supabase covering sign-in, a no-op save on all nine editors, linking/unlinking, draft preview, publish, unpublish, delete, restore and permanent delete. It runs in the CI `db` job (#264).
- **Keyboard navigation in the header search**: arrow keys move through results (wrapping at either end), Enter opens the highlighted result, and Escape closes the list while keeping focus in the search box. The input and results now follow the WAI-ARIA combobox pattern, so screen readers announce the active result (#265).
- **Listing page search**: the case study, algorithm, industry and persona listings show a live result count and, when nothing matches, a "no results" panel with suggestions and clear-search / clear-filters actions. Results update instantly as you type.
- **Static page-count guard**: Vercel production builds run `npm run verify:build`, which fails the deploy if the prerendered route count drops below a floor.
- **Search loading and empty states** on the homepage search palette and every listing page (#251).
- **Trash for every content type**: Algorithms, industries, personas, blog posts, quantum hardware, software, companies and partner companies now have an admin trash page (`/admin/<type>/trash`, linked from each admin list) to restore or permanently delete soft-deleted items, like case studies already had. Each type gets `POST /api/<type>/restore` and `POST /api/<type>/permanent-delete` (admin-only).
- **Draft preview for every content type**: Quantum hardware, software, companies and partner company pages now render drafts in preview mode, and every admin editor has a Preview button (previously only case studies).

### Changed
- **`develop` branch retired**: every PR now targets `main` directly; CI no longer triggers on `develop`.
- **Integration tests run in CI**: the `db` job now starts a local Supabase (database, API, PostgREST, auth), seeds it and runs `npm run test:integration`, including a new check that anonymous users cannot call the soft-delete/recover functions. The integration setup no longer reads `.env.local` and refuses any non-local database URL, so it can never touch the shared dev project (#263).
- **Relationship architecture doc rewritten**: `docs/api-relationships-architecture.md` now describes the current registry, the two relationship-fetching patterns, draft/deleted filtering and the API routes that actually exist (down from 439 to 131 lines). Removed the unused `src/cms/parse-form-data.ts` and `getContentTypeByTableName`, and corrected the `published_at` comment in `publishContent` (#267).
- **Supabase CLI pinned** to one exact version in CI and `package.json` (2.117.0); `src/__tests__/ci-config.test.ts` fails if they drift. `.local-handover/` is now git-ignored from a fresh clone.
- **Middleware migrated to the Next.js 16 proxy convention** (`src/middleware.ts` → `src/proxy.ts`); matcher and auth checks unchanged (#241).
- **Next.js and eslint-config-next bumped to 16.3.6** (#245).
- **Lint cleanup across the codebase**: unused variables and imports removed, JSX entities escaped, explicit `any` replaced with typed or `unknown` signatures; no behaviour changes intended (#242, #244).
- **Case study structured data** now includes persona names in JSON-LD `keywords` (side effect of the CVE/cleanup PR, #240).
- **Migration history squashed to a single baseline.** The 15 legacy migration files were moved to `supabase/migrations_archive/` (reference only, never applied) and replaced by one baseline, `20260905023326_remote_schema.sql`, captured with `supabase db pull` from the new OpenQase-owned Supabase projects. The migration ledger on `openqase-prod` and `openqase-dev` now contains exactly that one entry. Every schema change from here on is a new numbered migration applied to dev first, then promoted to prod.
- **Hardware spec preset vocabulary moved to `supabase/seed.sql`.** The 28 `hardware_spec_definitions` rows were previously inserted by a migration; fresh local databases now get them from the seed.
- **Security regression tests for the A1 findings** now assert against the baseline's effective grants and policies instead of the archived migration files.

### Fixed
- **Admin dashboard counts include drafts**: the dashboard counted under the logged-in user's database permissions, which hide drafts for every type except case studies. It now counts with the server key like the admin lists (published and drafts, excluding trash) and renders on every request (#285).
- **Weekly link check runs again**: the `--exclude-path` patterns in `.github/workflows/link-check.yml` were globs, which newer lychee versions reject as invalid regexes, so every run since September failed before checking a link. They are now regexes with the same coverage.
- **Admin editors show the real save error**: all nine content editors now return the same result as case studies, so an editor sees the actual reason a save, publish or unpublish failed (or a warning when links were not updated) instead of a generic error. A new item keeps its id when links fail, so retrying no longer hits a slug collision (#261).
- **Saving an algorithm deleted its persona links**: the algorithm editor loaded an empty persona list, so every save removed all `persona_algorithm_relations` rows for that algorithm. It now loads the existing links. Found by the new admin smoke test (#264).
- **Database errors on detail pages no longer cached as 404s**: a failed query in the single-item and paged CMS fetchers now follows the same policy as the build (#256), instead of being treated as "not found" or an empty list that ISR could cache for 24 hours. In production it throws, so the previous page keeps being served; elsewhere it is reported to Sentry. Admin API routes now return a 500 on a database error instead of a 404 (#260).
- **Trashed items in the admin dashboard and relationship pickers**: dashboard counts no longer include soft-deleted items, and edit pages no longer offer trashed items to link. Existing links to a trashed item are kept, so it comes back with its relationships if restored (#259).
- **Publish date triggers (migration `20261002025045_published_at_triggers_insert_and_idempotent.sql`)**: the triggers now also fire on INSERT, so a row created already published gets a `published_at`, and the migration can be re-applied safely (every trigger is dropped-if-exists first). Supersedes the September trigger migration; apply to dev, then prod, after the three September migrations. If `db push` fails on the September migration with `trigger ... already exists`, mark it applied with `supabase migration repair --status applied 20260923161000` and push again.
- **Header search** no longer opens an empty dropdown for whitespace-only input.
- **Silent empty builds**: A database error while listing content for static generation, the sitemap or a public list now fails the Vercel production build (or, during ISR regeneration, keeps the previous page) instead of producing a green build with no pages. Errors are also reported to Sentry on a best-effort basis. Local and CI builds keep the empty fallback.
- **Detail page sidebars** share one structure and show explicit "None specified" placeholders instead of disappearing sections (#246).
- **Grid cards** no longer reserve empty space below short descriptions (#247).
- **/paths hub** has an eighth "All Case Studies" card and a 1/2/4-column responsive grid (#249).
- **Reference links** in the case study sidebar show a readable title or `domain — filename` instead of the raw URL (#250).
- **Sentry in development**: Sentry is disabled outside production unless `SENTRY_DEV` / `NEXT_PUBLIC_SENTRY_DEV=true`; debug logging and traces are off in dev; the server DSN falls back to `NEXT_PUBLIC_SENTRY_DSN`; the CSP `connect-src` was widened to `*.ingest.us.sentry.io` / `*.ingest.sentry.io` (#252).
- **Sentry server config**: The server and edge Sentry configuration files are now actually loaded by the instrumentation hook, so their settings apply: browser-only noise (`ChunkLoadError`, ResizeObserver) is filtered and server transactions under 50 ms are dropped. The duplicate inline configuration in `src/instrumentation.ts` was removed.
- **Sentry environment**: Events are tagged with the Vercel deployment environment (production / preview / development) instead of reporting every preview as production (client events need the Vercel project setting "Automatically expose System Environment Variables", which provides NEXT_PUBLIC_VERCEL_ENV).
- **Rate limiting**: Client identification now prefers the platform-set IP header, and requests with no IP headers are no longer pooled into one shared limit.
- **Admin trash**: Soft-deleted items no longer appear in the main admin lists for algorithms, blog posts, industries, personas, partner companies, quantum companies, hardware and software (they were already hidden for case studies).
- **CMS create**: When an item saves but one of its relationship links fails, every content type's editor now shows a "Saved, but some links were not updated" warning instead of a failed save (which led to duplicate-slug errors on retry); on create the editor is taken to the new item.
- **Bulk publish**: Bulk publish/unpublish of case studies now goes through the same publish path as single items, so trashed rows are refused and `published_at` is stamped consistently, and the editor is told which items were refused.
- **Detail pages**: Related case studies without a publish date no longer show 01/01/1970 on hardware, software and company pages.
- **Static generation**: Trashed rows are excluded from build-time slug lists.
- **Slug rename**: Renaming an item's slug now also refreshes the page at the old slug.
- **Hardware specs**: Saving hardware specs now refreshes the public hardware page immediately.
- **Preview**: A malformed preview secret returns 401 instead of a server error.
- **Reference links**: Case study reference links no longer crash the page when the stored link JSON has a non-string title.
- **CMS saves failing validation**: Case study (resource links), algorithm (use cases), quantum hardware/software/company, partner company and blog saves no longer fail. The CMS schema gained `json` and `tags` field types, blank optional fields save as empty instead of failing URL/number/date checks, and numbers typed into text inputs are accepted.
- **Edits that silently never saved**: Persona expertise, blog tags, quantum company funding stage and partner company "Quantum Initiatives" (previously bound to a non-existent column) now persist.
- **Removing the last link on a case study** (industry, algorithm, persona, company) now clears it instead of leaving the old link in place.
- **Relationship save errors are reported**: A failed link write now shows an error in the editor instead of reporting success, and saves only add/remove the links that changed.
- **Draft or deleted related items on public pages**: Unpublished or soft-deleted algorithms, industries, personas, hardware, software and companies no longer appear as links on published detail pages, case study listing chips or the homepage.
- **Deleted content lingering on the site**: Every content type now deletes through one soft-delete path that unpublishes the item and immediately refreshes the admin list, public list and detail page. Hardware, software and company deletes previously left items listed for up to 24 hours; public API `DELETE` and bulk delete no longer hard-delete.
- **Trash and publish safety**: Restoring from the trash refreshes the site and keeps the item as a draft; soft-deleted items can no longer be published.
- **Admin preview button**: The case study "Preview" button works for signed-in admins (it previously always returned 401 because it had no preview secret).
- **Quantum company editor**: Removed the "Quantum Focus" and "Employee Count" inputs, which had no database columns and never saved.
- **Blog featured toggle** in the admin blog list now saves (it previously always failed validation).
- **Site search** now covers blog posts, quantum hardware, software, companies and partner companies, and excludes soft-deleted items.
- **README** now states the actual 24-hour ISR safety net.
- **Sitemap**: Quantum company and partner company URLs pointed at non-existent singular paths (`/paths/quantum-company/…`, `/paths/partner-company/…`) and 404'd. Sitemap paths now come from the CMS registry's `basePath` (the same source revalidation uses), every content-type listing page is included, and soft-deleted items are excluded.
- **Missing industry pages return a real 404**: `/paths/industry/<unknown-slug>` rendered "Industry not found" with a 200 status; it now uses `notFound()` like every other detail page.
- **Soft-deleted content in public lists**: Listing, related-content and search fetchers in `content-fetchers.ts` now exclude soft-deleted rows, not just unpublished ones.
- **Public list API pagination**: `GET /api/<type>` now rejects non-integer or non-positive `page`/`pageSize` with a 400 and caps `pageSize` at 100 (previously unbounded; `NaN` values reached the query).
- **Missing publish dates**: Publishing any content type from the CMS now records `published_at` the first time it is published (republishing keeps the original date). Previously only blog posts and personas got one. Migration `20260923160000_backfill_published_at.sql` fills in an estimated date (last updated, else created) for already-published items without one.
- **Publish date triggers**: Migration `20260923161000_published_at_triggers_all_types.sql` sets `published_at` at the database level for all 9 content types (covering bulk publish), and stops blog posts and personas from resetting their publish date when republished.
- **`publicQuery()` helper**: Fixed the sanctioned public-read helper, which filtered before selecting and would have thrown at runtime (it had no callers yet).

### Security
- **Dependency security updates**: `vitest` 4.1.12 (fixes `@vitest/mocker` advisories) and `postcss-selector-parser` 6.1.5 everywhere, via a scoped override for `@tailwindcss/typography`, which pins an older version.
- **Tighter Content Security Policy**: added `object-src 'none'` and removed two unused script hosts (Google Tag Manager, Sentry CDN). `'unsafe-inline'` stays in `script-src`: nonces would force every page to render dynamically, and Next's inline scripts can't be hashed per page; see the comment in `next.config.ts` (#266).
- **CSP**: Removed the unused legacy `*.ingest.sentry.io` connect-src entry; only the regioned Sentry ingest host remains.
- **Soft-delete RPCs locked down** (migration `20260923152216_lock_down_soft_delete_and_user_preferences.sql`): `soft_delete_content` and `recover_content` were callable with the public anon key and did not check the caller. Execute is now revoked from `anon`/`authenticated`, and both functions require the service role or an admin.
- **`user_preferences` read leak closed**: Signed-in users could read every admin's preference row. Policies now use a new `is_admin()` helper to check the *caller*, non-admins cannot promote themselves, and `anon` SELECT is revoked.
- **Safe defaults for new database objects**: The baseline gave `anon`/`authenticated` full rights on every future table, sequence and function in `public`. The same migration now makes new tables read-only for those roles (RLS still applies) and new functions/sequences unavailable to them unless explicitly granted.
- **ReDoS Elimination in Slug Validator**: Replaced backtracking regex in `src/utils/form-validation.ts` with a linear-time, non-backtracking validation check, eliminating the `security/detect-unsafe-regex` advisory.
- **Internal Query Hardening**: Removed `'use server'` from `src/lib/relationship-queries.ts`, ensuring internal database helper functions are not exposed as public network-callable Server Action RPC endpoints.
- **Next.js Critical RCE & SSRF Patch**: Upgraded Next.js and `eslint-config-next` to `16.3.5`, resolving critical vulnerability (GHSA-2xp9-vwfh-vxw4 AVIF image optimization RCE, GHSA-p9j2-gv94-2wf4 SSRF in rewrites, GHSA-89xv-2m56-2m9x SSRF in Server Actions, and GHSA-6gpp-xcg3-4w24 middleware bypass).
- **PostCSS Path Traversal Patch**: Updated `postcss` to `^8.5.28` in dependencies and overrides to patch arbitrary `.map` file disclosure (GHSA-fxqj-rqcc-2cmp, GHSA-r28c-9q8g-f849).
- **Dependency Audit Zero-Vulnerability Clean-up**: Applied `npm audit fix` and updated `vitest` / `@vitest/coverage-v8` to `^4.1.11` to patch `@vitest/mocker` path traversal (GHSA-82fw-gwwq-j7x9), bringing npm audit vulnerabilities from 22 down to 0.
- **CMS Server Action Authentication**: Wrapped all exported actions in `src/cms/actions.ts` (`saveContentAction`, `publishAction`, `unpublishAction`, `deleteAction`) with `withAdmin()`, preventing unauthorized bypass of Supabase RLS. Extended ESLint rule and regression tests to enforce `withAdmin()` across all CMS actions.
- **Public GET API no longer leaks unpublished/soft-deleted content.** `fetchContentBySlug` now applies `published=true` and `deleted_at IS NULL` filters via an RLS-respecting Supabase client. Anonymous requests for draft slugs return 404. The function was also split into a separate `fetchPreviewContentBySlug` variant used by the 5 preview-aware detail pages so the static-rendered detail pages stay SSG-friendly.

### Removed
- **Superseded CMS modules** `src/utils/content-management.ts` and `src/cms/actions.ts`, neither of which had an importer. `content-management.ts` still carried a relationship-save path (delete all links, then re-insert) and a publish toggle that bypassed `src/cms/operations`; `cms/actions.ts` was an unused duplicate of the per-type admin actions. The ESLint `withAdmin` rule and the security regression test now cover only the nine live admin action files.
- **Orphaned Supabase Utilities**: Removed unused `/utils/supabase/` legacy boilerplate directory (`client.ts`, `middleware.ts`, `server.ts`).
- **`publicQuery()` invariant introduced** as the single sanctioned chokepoint for anonymous content reads. Module-boundary enforced via ESLint `no-restricted-imports` on `src/lib/internal-queries.ts`.
- **All 9 admin server-action files wrapped in `withAdmin()`** as defense-in-depth beyond middleware. Enforced by ESLint `no-restricted-syntax`.
- **`DEV_MODE_AUTH_BYPASS` hardened**: now requires `NODE_ENV=development`; host comparison is exact (no substring match); `prebuild` script fails the build if the env combination would expose admin endpoints in production.
- **Database GRANTs tightened**: `INSERT/UPDATE/DELETE/TRUNCATE` revoked from `anon` and `authenticated` on all public tables. RLS continues to gate per-table writes.
- **`deletion_audit_log` SELECT policy** restricted to admin role only (was `USING (true)` for any authenticated user).
- **`setup_admin_role` EXECUTE** revoked from `anon`/`authenticated`/PUBLIC.
- **Bulk-delete API endpoints** now Zod-validate inputs; invalid UUIDs return 400 instead of 500 with stack traces.
- **Dependency patches**: Updated Next.js 16.2.4 → 16.2.6 to fix middleware/auth bypass CVEs (GHSA-26hh-7cqf-hhc6, GHSA-492v-c6pp-mqqv, GHSA-267c-6grr-h53f, GHSA-36qx-fr4f-26g5), XSS, SSRF, and cache poisoning issues; updated postcss to ^8.5.10 (direct dep + override to force Next.js's bundled copy) to fix CSS stringify XSS (GHSA-qx2v-qp2m-jg93)
- **Dependency updates**: Updated all packages to latest semver-compatible versions (react 19.2.5, supabase 2.95, vitest 4.1.5, autoprefixer 10.5, postcss 8.5.10, and others)
- **eslint-plugin-security enabled**: Wired up previously-installed but inactive security linting rules
- **uuid transitive dep**: Added override to pin `uuid` to >=14.0.0, resolving remaining moderate vulnerability in `resend` → `svix` dependency chain
- **Next.js DoS patch**: Updated Next.js to 16.2.4 to fix high-severity Server Components DoS (GHSA-q4gf-8mx6-v5v3)
- **DOMPurify XSS patches**: Updated isomorphic-dompurify to 3.10.0 to fix 4 moderate XSS/prototype-pollution bypass CVEs (GHSA-39q2-94rc-95cp, GHSA-h7mw-gpvr-xq4m, GHSA-crv5-9vww-q3g8, GHSA-v9jr-rg53-9pgp)
- **Sentry update**: Updated @sentry/nextjs to 10.50.0 to resolve transitive uuid advisory
- **Dependency Audit**: Fixed 4 CVEs — picomatch (high: ReDoS + method injection), brace-expansion (moderate: hang/memory exhaustion), serialize-javascript (moderate: CPU exhaustion DoS)
- **Vite Dev Server**: Pinned Vite to ^7.3.2 via override to patch 3 dev-server advisories (arbitrary file read via WebSocket, `server.fs.deny` bypass, path traversal in optimized deps `.map` handling)
- **Dependency Updates**: Updated 17 packages to latest minor/patch versions including Next.js 16.2.2, Sentry 10.47, Supabase 2.101, Vitest 4.1, Framer Motion 12.38, isomorphic-dompurify 3.7

### Changed
- **Typography**: Replaced Montserrat with Source Serif 4 serif font for headings, giving the site an editorial feel
- **Homepage**: Redesigned stats ribbon as horizontal row, integrated featured case study as top-of-feed in Latest Case Studies column (Verge-inspired), replaced card grids with text lists
- **Case Study Listing**: Added sidebar faceted filters with checkbox filtering by Industry, Algorithm, and Role with counts
- **Content Cards**: Updated badge styling to amber pill design showing related industries and algorithms

### Added
- **Config-Driven CMS Engine**: New `src/cms/` module replaces 9 duplicated content type implementations with a unified system. Content types are defined declaratively via `defineContentType()` with auto-generated Zod schemas, generic CRUD operations, relationship management, and ISR revalidation. All 9 types (algorithms, case studies, industries, personas, blog posts, quantum software/hardware/companies, partner companies) now share ~500 lines of engine code instead of ~4,000 lines of per-type boilerplate.

### Changed
- **All Content Types CMS Migration**: Migrated all 9 content types to the CMS engine — admin server actions reduced to thin wrappers (~30 lines each), API routes simplified to use generic operations, public detail pages use flat relationship shapes instead of nested junction-table structures
- **Case Studies Bulk Delete Fix**: Bulk delete now cleans all 7 relationship junction tables (was only cleaning 3)


- **ISR Revalidation Interval**: Increased ISR safety net from 1 hour to 24 hours across all 18 pages to reduce Vercel ISR write usage (on-demand revalidation still handles CMS changes instantly)
- **Sentry Sampling Rates**: Reduced client and edge performance trace sampling from 100% to 10% in production; disabled general session replay (error session replay remains at 100%)

### Added
- **Weekly Link Check**: Added GitHub Action (`link-check.yml`) using lychee to check for broken URLs in source files every Monday
- **Centralized External URLs**: Created `src/lib/external-links.ts` with all Tally form and social media URLs; updated FeedbackButton, GetInvolvedSection, PrivacyContactLink, and contact page to use it
- **Google Search Console**: Added verification meta tag placeholder in layout metadata

### Security
- **serialize-javascript RCE** ([GHSA-5c6j-r48x-rmvq](https://github.com/advisories/GHSA-5c6j-r48x-rmvq)): Added npm override to force `serialize-javascript@7.0.3` — fixes RCE via `RegExp.flags` and `Date.prototype.toISOString()`. Transitive dep via `@sentry/nextjs → webpack → terser-webpack-plugin`. Override can be removed once `terser-webpack-plugin` bumps from `^6.0.2` to `^7.0.3`.
- **Database Lint Fixes**: Addressed 30 Supabase lint warnings — optimised RLS initplan evaluation, consolidated overlapping policies, hardened function `search_path`, added 12 missing FK indexes, and dropped overly permissive anon policy on `user_preferences`
- **CSP Tightening**: Removed `unsafe-eval` from `script-src` Content Security Policy (`unsafe-inline` retained — required by Next.js hydration)
- **RLS Cleanup**: Removed 6 broken admin write RLS policies that checked a non-existent JWT claim; redacted internal security architecture details from public docs
- **Rate Limiting**: Added rate limiting to `/api/search-data` public endpoint (100 req/15 min)
- **Security Headers**: Added `X-Permitted-Cross-Domain-Policies: none` and `Cross-Origin-Opener-Policy: same-origin`
- **Preview Auth Hardening**: Preview endpoint now always requires secret (removed dev-mode bypass); quantum entity GET endpoints require admin auth for `?preview=true`
- **Input Validation**: Added Zod schema validation to all 5 admin server actions (algorithms, blog, case studies, industries, personas) and bulk operations with UUID + size limits
- **Error Message Sanitization**: Removed `error.message` leaks from 8 API routes — generic messages to clients, full details logged server-side only
- **Defense-in-Depth**: Added `requireAdmin()` checks to audit-log export and all admin API write routes (17 route handlers) as defense-in-depth beyond middleware
- **Script Injection**: Escaped `</script>` breakout in AutoSchema JSON-LD output via `\u003c` encoding
- **Dependency Patches**: Updated Next.js to 16.2.1 (fixes CSRF bypass, request smuggling, DoS), flatted (prototype pollution), tar to 7.5.12 (symlink traversal) — 0 vulnerabilities remaining
- **CSRF Protection**: Added Origin header validation on all write API routes (POST/PUT/PATCH/DELETE) — rejects cross-origin and missing-origin requests
- **HTML Sanitization**: Added DOMPurify to markdown renderer — all content sanitized before `dangerouslySetInnerHTML`, preventing stored XSS even if content authoring expands beyond single admin
- **Dev Mode Hardening**: Renamed `NEXT_PUBLIC_DEV_MODE` to `DEV_MODE_AUTH_BYPASS` — no longer exposed in client bundles
- **Attack Surface**: Removed Sentry example API route and page (unnecessary test endpoints in production)

### Changed
- **Validation Constants**: Extracted hardcoded magic numbers from validation schemas into shared `constants.ts` module; fixed semantic mismatches where unrelated fields shared constants by coincidence (`MAX_ICON_LENGTH` → `MAX_LABEL_LENGTH`, added `MAX_TAG_LIST_LENGTH`)
- **SEO Metadata**: Added canonical URLs, OpenGraph tags, Twitter cards, and JSON-LD structured data to 8 detail pages (blog, algorithm, industry, persona, quantum-hardware, quantum-software, quantum-companies, partner-companies); normalized breadcrumb depth and title formats for consistency

### Fixed
- **Accessibility**: Fixed nested `<main>` elements on 6 pages — replaced inner `<main>` with `<div>` to ensure valid HTML landmark structure
- **Dead Code**: Removed 13 unused files (components, lib utilities) identified during health check
- **Dead Code**: Deleted orphaned admin test page (`src/app/admin/test/page.tsx`)
- **Dead Code**: Removed commented-out `force-dynamic` export in case-study detail page
- **Repo Cleanup**: Deleted 8 dead files (unused hook, boilerplate SVGs, empty plugin config, stale reports), archived 27 one-time scripts and 5 stale planning docs, removed broken `migrate:content` npm script
- **Broken Links**: Fixed 7 broken or redirected URLs in documentation and source code
- **TypeScript**: Fixed type error in schema test with proper type assertion for `schema.audience`
- **ISR Coverage**: Added `revalidate = 3600` to 9 listing pages to prevent indefinite staleness

### Added
- **Test Coverage**: Added 93 new unit tests across 5 files covering cache (LRU, TTL, cache-aside, wrap), SEO schema generators, markdown processing, content metadata extraction, and quantum dictionary
- **Coverage Tooling**: Added `test:coverage` script with v8 provider and 80% threshold on tested files

### Changed
- **Dependencies**: Migrated Zod from v3 to v4 — updated deprecated `.merge()` → `.extend()`, `.errors` → `.issues`, `ZodSchema` → `ZodType`
- **Dependencies**: Updated `@types/node` (patch), `framer-motion` (minor), `supabase` CLI (patch) to latest within semver range
- **Bundle Size**: Removed unused `uuid`/`@types/uuid` dependencies (all UUID validation uses Zod `.uuid()`)
- **Bundle Size**: Removed unused `prism-react-renderer` dependency (~5-10KB)
- **Bundle Size**: Deleted unused `organic-shapes.tsx` component (dead code with framer-motion dependency)
- **Bundle Size**: Replaced `date-fns` with native `Intl.DateTimeFormat` across 4 files, removing the dependency entirely
- **Bundle Size**: Deleted unused `AuthForm.tsx` component (never imported, pulled in `@supabase/auth-ui-react`)
- **Type Safety**: Added `TablesInsert<>` types to 5 server action files (algorithms, quantum-hardware, quantum-software, quantum-companies, partner-companies), replacing `any` params and return types
- **Type Safety**: Typed case study layout component with `CaseStudyWithRelations` interface, replacing `caseStudy: any` and 12 `(rel: any)` casts
- **Type Safety**: Replaced `baseSchema: any` with `Record<string, unknown>` in schema.ts

### Changed
- **Type Safety**: Centralized ~48 `as any` casts into `fromTable()` helper for untyped Supabase tables, replacing scattered casts across 7 files
- **Type Safety**: Converted all 18 `catch (error: any)` patterns to `catch (error: unknown)` with proper `instanceof Error` checks across 6 admin action files
- **Type Safety**: Replaced remaining non-`.from()` `as any` casts with `Record<string, unknown>` and proper type annotations
- **Type Safety**: Removed ~25 `as any` casts from API routes, newsletter services, and utility files by adding proper type annotations (`ContentType`, `RelationshipConfig`, `PerformanceNavigationTiming`, `DbCaseStudy`)
- **Type Safety**: Added `newsletter_subscriptions` table definition to Supabase database types, enabling type-safe newsletter queries
- **Bundle Size**: Removed framer-motion (42KB gzipped) from Card component — the `animated` prop was unused dead code pulling a heavy dependency into 30+ pages
- **Bundle Size**: Added framer-motion to `optimizePackageImports` for better tree-shaking where still used
- **Bundle Size**: Wired up `webpack-bundle-analyzer` for `build:analyze` script
- **Code Quality**: Removed dead code files (`content-management-example.ts`, `api/template/route.ts`)
- **Code Quality**: Removed duplicate `cn()` utility from design-system.ts (canonical version is in utils.ts)

### Added
- **Testing Infrastructure**: Vitest test framework with 138 unit tests covering form validation, redirect security, UK spelling patterns, Zod schemas, and content validation
- **CI/CD**: GitHub Actions workflow running lint, build, and test on push/PR to main and develop
- Comprehensive API reference documentation (905 lines) covering all 26 endpoints
- OpenAPI 3.0.3 specification for Swagger/Postman compatibility
- Complete environment variables guide with security best practices
- Enhanced CONTRIBUTING.md with commit conventions and security guidelines
- Documentation archive folder for historical planning documents
- Improved documentation index in docs/README.md
- Built-in content validation system (replaces LanguageTool API)
- Real-time UK English spelling validation in admin forms
- Comprehensive authentication patterns documentation with troubleshooting guide
- Production-ready Redis-based rate limiting with Upstash support
- Hybrid rate limiter with automatic fallback to in-memory for development
- Comprehensive rate limiting documentation with usage patterns and troubleshooting
- Production-ready Redis-based caching with Upstash support
- Hybrid cache with LRU in-memory fallback for development
- Cache-aside pattern, function wrapping, and batch operations support
- Comprehensive caching documentation with usage patterns and best practices

### Changed
- Renamed api-documentation.md to api-architecture.md for clarity
- Reorganized README.md documentation links for better discoverability
- Moved planning documents to docs/archive/
- Cleaned up TODO comments and created tracking issues (#129, #130, #131, #132)
- **Code Quality**: Consolidated 4 duplicate relationship query functions into generic parameterized implementation
- **Code Quality**: Removed dead code — unused test file, legacy validation module, unused components (InteractiveJourney, PathDiagram, AuthErrorBoundary, ContentErrorBoundary), unused utility functions
- **Dependencies**: Updated all minor/patch dependencies; replaced radix-ui meta-package with individual component packages
- **Performance**: Fixed N+1 query pattern in case-studies API — batch queries reduce 30+ sequential calls to 3 parallel ones
- **Performance**: Parallelized 14 sequential database queries in admin case study edit page with `Promise.all()`
- **Performance**: Added `React.cache()` to deduplicate content fetches shared between `generateMetadata()` and page components across 9 dynamic pages
- **Performance**: Added `React.memo` to search result components; replaced `useEffect`+state with `useMemo` in RelationshipSelector
- **Performance**: Converted contact page from client to server component (removed unnecessary `'use client'`)

### Fixed
- **Revalidation**: Fixed missing `revalidatePath()` calls in publish/unpublish server actions for algorithms, industries, blog posts, personas, quantum software, quantum hardware, quantum companies, and partner companies — content changes now immediately invalidate affected public pages
- **ISR Safety Net**: Added `revalidate = 3600` to all 9 dynamic content pages to catch cross-entity staleness within 1 hour
- **CLAUDE.md**: Restored project guidelines file accidentally removed in prior security cleanup; added revalidation architecture documentation

### Fixed
- Added \`SET search_path = ''\` to SECURITY DEFINER functions to prevent search_path attacks
- Removed legacy TEXT[] field references from codebase

### Security
- Fixed SECURITY DEFINER functions (recover_content, soft_delete_content)
- Database migration applied to production
- **API Authorization**: Added defense-in-depth auth checks to case study delete, permanent-delete, and restore routes
- **Input Validation**: Wired up Zod schema validation to all CRUD API routes (algorithms, case studies, blog posts, industries, personas)
- **Search Injection**: Sanitized search term input in PostgREST filter to prevent query manipulation
- **Preview Mode**: Removed hardcoded fallback secret; preview mode now requires `PREVIEW_SECRET` env var in production
- **Email Config**: Sender email now configurable via `RESEND_FROM_EMAIL` env var
- **Dependencies**: Resolved all npm audit vulnerabilities (tar, next, diff)

## [0.5.0] - 2026-01-05

### Added
- Unified content fetching system for static generation
- Hybrid architecture (static public pages, dynamic admin)
- Professional soft delete system with restore capability
- Featured content management for homepage
- Comprehensive case study import system
- Newsletter integration with Beehiiv and Resend
- Trash view for deleted content management
- Project plan document with vision, roadmap, and business model

### Changed
- Complete migration from TEXT[] arrays to relationship tables
- Improved performance: 50-100ms page loads (300x faster)
- Build time reduced to 23 seconds (87% faster)
- 145+ static pages pre-generated at build time
- Zero runtime database calls for public content

### Removed
- Legacy TEXT[] fields (quantum_software, quantum_hardware, etc.)
- N+1 query problems through unified content fetching

### Fixed
- Filtered deleted case studies from admin list
- Infinite recursion errors in relationship queries
- Module resolution issues in Sentry integration

### Security
- Comprehensive security audit completed
- Package updates for all dependencies
- 0 production vulnerabilities

## [0.4.0] - 2025-12-XX

### Added
- Next.js 15 upgrade with App Router
- Supabase integration for database and auth
- Admin CMS with content management
- shadcn/ui component library
- Tailwind CSS styling system

### Changed
- Migration from pages router to app router
- Improved routing structure
- Enhanced component organization

---

## Versioning Guide

### Version Format: MAJOR.MINOR.PATCH

- **MAJOR** (1.0.0): Breaking changes, major architectural shifts
- **MINOR** (0.X.0): New features, monthly milestone releases
- **PATCH** (0.0.X): Bug fixes, minor improvements

### Milestone Releases

- **v0.6.0**: Content Quality & Cleanup (in progress)
- **v0.7.0**: CMS Power Features
- **v0.8.0**: Visualization & Technical Content
- **v0.9.0**: Infrastructure & Scale
- **v1.0.0** (Jul 2026): Production Ready

### Categories

- **Added**: New features
- **Changed**: Changes to existing functionality
- **Deprecated**: Soon-to-be removed features
- **Removed**: Removed features
- **Fixed**: Bug fixes
- **Security**: Security improvements

---

## Links

- [Project Plan](./docs/openqase-project-plan.md) - Detailed roadmap and strategy
- [Release Notes](./docs/release-notes.md) - Technical release details
- [GitHub Releases](https://github.com/openqase/openqase/releases) - Release tags
- [GitHub Milestones](https://github.com/openqase/openqase/milestones) - Progress tracking

---

**Note**: This CHANGELOG started with v0.5.0. Previous versions are documented with approximate dates and may be incomplete.
