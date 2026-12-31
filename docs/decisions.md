# Decisions

Choices made on purpose, with the reason and when to reconsider them. Don't reverse
one as a side effect of other work: propose it, and record the outcome here. New
decisions go at the end.

## Client-only SPA and a BFF

React 19 + Vite builds static files; a small Hono server (the BFF) serves them,
handles sign-in and sessions, and owns the JSON API and the database. No server
rendering.
**Why:** request-time server rendering has had critical vulnerabilities in
2025-2026 (remote code execution, middleware bypass, cache poisoning) that
can't apply to static files; one image per customer is simple to configure at
start; and React with typed routes is what coding agents handle best.
**Cost:** public pages are client-rendered. Crawlers get `index.html`'s metadata
first; a page that must rank on its own content needs prerendering.
**Revisit when:** public content must rank beyond the home page: prerender those
routes (React Router 8 with `ssr: false` prerendering, or a static generator)
rather than adding a request-time server renderer.

## Versioned packages plus a thin app per customer

`packages/*` hold the core, the generated API client, the UI kit, features and
a theme; `apps/web` composes them, adds routes and declares typed page
overrides (`apps/web/src/overrides.ts`) at build time. Packages export their
TypeScript source and are consumed through Yarn workspaces for now.
`scripts/check-boundaries.ts` enforces which package may import which, and that
each declares what it imports.
**Why:** one core serves many customer projects, and each upgrades by bumping
package versions instead of merging changes into a copy: semver sits on the
customization surface.
**Revisit when:** a customer project lives in its own repository: publish the
packages to a private registry with a build step and changesets. Skip
micro-frontends unless customers must ship pages without a rebuild.

## OIDC confidential client in the BFF

The BFF signs users in with OpenID Connect (authorization code + PKCE, state and
nonce) as a confidential client, using `openid-client`. Users are identified by
issuer and subject; sessions are rows in `user_sessions` holding a hash of the
cookie's token, so deleting a row signs out at once. The browser only holds an
HttpOnly, SameSite=Lax cookie (`__Host-` on https). Signing out also ends the
provider's session. Local development and tests use Keycloak in Docker
(`docker/keycloak/realm.json`); production uses the customer's provider.
A user created ahead of their first sign-in (by email, with no identity yet)
is linked when the provider has verified that email, not duplicated.
**Why:** the IETF guidance for browser apps (RFC 10017) recommends against
tokens in the browser for apps handling personal data, and a client secret
must never be in the bundle.
**Open:** sessions last 30 days and aren't rechecked with the provider, so a
user disabled there stays signed in until expiry. Add a shorter or sliding
expiry, a refresh-token check, or back-channel logout when a customer needs it.

## Data belongs to a user

Every row of per-user data has a `user_id`. Every BFF data function takes the
signed-in user's id and filters by it, and another user's row behaves as if it
doesn't exist (404). The owner column isn't returned.
**Why:** the check lives in one place per query, not in each caller, and a missing
filter shows up in review as an unused argument.
**Revisit when:** something needs sharing or roles: add them explicitly, don't
loosen the filter.

## TanStack Query through a generated client

The BFF's routes are declared with `@hono/zod-openapi`, which produces
`/api/openapi.json`. Orval generates the typed client, TanStack Query hooks and
MSW mocks into `packages/api` (`yarn api:generate`); `yarn api:check` in
`yarn verify` fails when either is stale. Zustand is the client-state library,
added with the first feature that needs client-only state.
**Why:** a wrong field or route is a compile error instead of a runtime one, and
agents never hand-write API types.

## Postgres with Drizzle, migrations as committed SQL

`yarn db:generate` writes SQL from `packages/db/src/schema.ts` into
`packages/db/drizzle/`. It's reviewed and committed, never edited once applied,
and run as a deploy step (the image's `migrate` stage), not at startup.
**Why:** the SQL that runs in production is the SQL that was reviewed, and a
failed migration stops a deploy rather than a running app.

## Rate limits in Postgres

Fixed-window counters in the `rate_limits` table (`apps/bff/src/rate-limit.ts`).
**Why:** no extra service such as Redis, and every instance shares the counts.
**Revisit when:** something rate-limited is hot enough that a row write per hit
matters. The client address comes from `x-forwarded-for`, so deploy behind a
proxy that sets it.

## Environment checked at startup

`apps/bff/src/env.ts` validates with Zod. `apps/bff/src/server.ts` runs it when
the server starts, and exits on failure. Nothing is read at build time, so one
image serves any customer and domain.
**Why:** a bad deploy fails where it's deployed, not on the first request.

## Strict CSP set by the BFF

`script-src 'self'` with no `'unsafe-inline'`: Vite emits no inline scripts.
`form-action` allows the identity provider, for sign-out. Set in
`apps/bff/src/app.ts` with Hono's `secureHeaders`.
With no `'unsafe-eval'`, Zod runs jitless in the browser
(`apps/web/src/zod-config.ts`, imported first by `main.tsx` and bundled with
Zod by `vite.config.ts`): otherwise it tries `new Function` once, and Firefox
reports the refusal as a console error.
**Why:** the strongest policy that costs nothing when nothing is
server-rendered.
**Revisit when:** a provider's `end_session_endpoint` isn't on the issuer's
host: add its origin to `form-action`.

## Vitest, MSW and Playwright with axe

Vitest runs unit tests (node) and component tests (jsdom, Testing Library,
MSW handlers from the generated mocks; unhandled requests fail). Playwright runs
against the production bundle with real Postgres and Keycloak, and every test
also fails on a console error or an axe WCAG 2.2 AA violation.
**Why:** fast feedback that makes agent-written code trustworthy, and the
European Accessibility Act covers e-commerce and e-ticketing.
The axe check waits for CSS transitions to end, and is skipped in Firefox:
Firefox 159 (Playwright 1.65) crashes while axe checks some pages, and
Chromium and WebKit check the same pages.
**Revisit when:** Playwright ships a newer Firefox: run the nightly's
Firefox project with the check back on.

## oxlint and oxfmt, not ESLint and Prettier

Lint is type-aware (`oxlint --type-aware`, with `oxlint-tsgolint`).
**Why:** much faster, one toolchain (oxc.rs), enough rules for this project.

## Yarn supply-chain settings

`.yarnrc.yml` disables install scripts and refuses versions published less than
7 days ago; CI installs with `--immutable`; Renovate waits 7 days too. Release
images carry an SBOM and provenance and are signed with cosign; `SECURITY.md`
is the disclosure policy.
**Why:** npm worms kept arriving through 2026, and the Cyber Resilience Act
expects SBOMs and vulnerability handling for delivered software.
**Revisit when:** a dependency truly needs its install script: allow that one
package in `dependenciesMeta`, never globally.

## A red nightly's fix merges without a person

The Bot fix workflow has Claude propose a fix for a red nightly, on
`nightly-fix`, and it merges like any bot pull request once green. Claude also
fixes the bots' red pull requests and resolves their conflicts. Claude never
pushes or merges itself: the workflow commits as the bot only after
`yarn verify`, with no conflict marker and no package going back a version.
**Why:** the owner's call (2026-12-02), reversing "a fix for a red nightly
waits for a person" (`docs/specs/nightly-and-release.md`): the nightly, CI and
the review are the checks, and the 3-attempt and 20-runs-a-day limits keep a
loop from running up costs.
**Revisit when:** a fix that passed CI hides a real problem, or the limits are
hit often.

## Bot pull requests merge by rule, not by a model

`scripts/merge-when-green.ts` merges a bot's pull request (Renovate non-major,
sync, audit exceptions, nightly fix) once its checks pass on the current head,
it has no conflict and no review asks for changes; a `hold` label keeps it.
Claude may fix and resolve; it never merges. A sync whose conflicts Claude
resolved merges like a clean one.
**Why:** the owner's call (2026-12-02): nobody should have to open a session to
merge, including in zbeul, a private repository without auto-merge. A plain,
tested rule decides what reaches `main`, and CI plus the review are the
checks. This reverses "conflicts, even ones Claude resolved, wait for a
person".
**Revisit when:** a sync or a fix that passed CI breaks production.

## Audit exceptions by age, written by a script

A flaw whose fix is younger than `npmMinimalAgeGate` gets an exception until
the day after the fix turns 7 days old, then the package is upgraded, with no
person involved (`scripts/audit-exceptions.ts`, `audit-exceptions.json`). A
critical flaw in a package that ships in the image is upgraded at once when
the fix has npm provenance: only that version is allowed past the gate
(`npmPreapprovedPackages`), and an issue says so.
**Why:** the owner's call (2026-12-02): the 7-day gate guards against a
malicious new release, an exception keeps a known flaw for at most 7 days,
and adding and removing them by hand took a session every time. Provenance is
the guard on the early upgrade, since an urgent "security fix" is a classic
way in for a hijacked account. Reachability isn't judged: the rule is by age.
**Revisit when:** an exception lets a flaw that mattered sit for days, or
the early upgrade lets in a bad release.

## Each checkout is isolated

The main checkout uses ports 3000 (Vite) and 3001 (BFF) and the `relaxason`
database. A git worktree gets its own dev ports, dev database and e2e port and
database (`scripts/checkout.ts`, `yarn setup`). Postgres and Keycloak are shared.
**Why:** several agents can work in parallel worktrees without one's migrations or
test reset breaking another's.

## Node 24, pinned in three places

`.nvmrc` (local and CI), the base image in `docker/Dockerfile` (by digest) and
the BFF's build target in `apps/bff/vite.config.ts` name the same major version.
**Why:** an even-numbered release in long-term support, with security fixes
until April 2028, and it still ships Corepack, which provides Yarn.
**Revisit when:** moving to Node 26 or later: Corepack is no longer bundled, so
the image and CI must install it (or Yarn) themselves. Change all three together.

## Structured logs on stdout, without a library

`apps/bff/src/log.ts` writes one JSON line per event in production and text in
development, with a request id carried by `AsyncLocalStorage` and returned as
`x-request-id`. Requests are logged with their path only, and errors with their
message, code and stack only.
**Why:** a container's platform collects stdout and can filter JSON by level or
request id; a query string can carry a sign-in code, and libraries attach
query parameters and token responses to their errors; and one small file needs
no dependency.
**Revisit when:** traces or metrics are needed, or a second service must share
a request's id: add OpenTelemetry then, and keep `log` as the one entry point.

## Compose file for trying the image, not for production

`docker/compose.yaml` runs the image with Postgres, the migration stage and a
development Keycloak, in deploy order. Keycloak is reached as
`keycloak.localhost` on the same port by the browser and by the app, because
the issuer must be one address for both.
**Why:** the image is what ships, so there must be a one-command way to run it
as it runs in production. Its secrets are public: it is not a deployment.

## The public site needs no account; sign-in is kept

The site is a showcase: five public pages and a contact form. The starter's
sign-in (OIDC, sessions, users) stays in the BFF, with `/sign-in`, but nothing
links to it. The starter's demo bookings feature was removed
(`0001_drop_bookings`).
**Why:** online booking and a client area are expected next, and the plumbing
is tested and costs nothing at runtime.
**Cost:** the BFF needs Postgres and an identity provider configured to start,
for a site that doesn't use the provider yet.
**Revisit when:** no signed-in feature is planned after all: remove the OIDC
routes, sessions and users, and keep Postgres for the rate limits.

## Contact emails over SMTP (Scaleway), like the starter

`apps/bff/src/contact.ts` sends through the starter's mailer
(`apps/bff/src/mail.ts`, Nodemailer over SMTP), to Scaleway Transactional
Email. The settings are required in production; in development a message is
logged instead. Messages aren't stored: the email is the record. The e2e tests
send to a fake SMTP server (`e2e/smtp-stub.ts`), with STARTTLS and a test-only
certificate, so they check the email that would really leave.
**Why:** this replaced Brevo's HTTP API (decided on 2026-11-18): Brevo wasn't
needed any more, and using the starter's mailer keeps the site on the same
code as the other projects, updated by `yarn sync-from-starter`.
**Revisit when:** messages must survive an outage of the email service: store
them in Postgres first, then send.

## The previous design, rebuilt on the kit, with the teal darkened to pass AA

The Mantine site was rebuilt with Tailwind and the UI kit so that visitors see
the same pages: same layout, spacing, breakpoints and fonts. The colours differ
in one way: the previous site put white text on its teal (`#1EB19E`, about
2.7:1) and used that teal and `#0D9D8A` for text, below WCAG AA (4.5:1). Here
`--primary` and `--brand-700` are `#00776A` (5.5:1 under white, at least 4.8:1
on the light backgrounds); buttons, badges, the call-to-action panel, links and
teal text use it or a darker step, and the purple of the precautions notice is
`#6A3DE3`. The lighter teals remain for decoration: rules, borders, icons.
The e2e check runs axe with its `color-contrast` rule, with reduced motion so
that blocks which fade in on scroll are checked too.
**Why:** accessibility is a requirement of the starter (WCAG 2.2 AA, European
Accessibility Act), and the owner chose it over keeping the exact colours.
**Cost:** buttons and teal text are noticeably darker than on the previous site.
**Later (starter sync, 2026-11):** the theme-contrast unit test also required
the form fields' border (`--input`, `#ced4da` → `#868e96`, 3:1) and the red
(`--destructive`, `#fa5252` → `#c92a2a`, 4.5:1 under white and as text) to be
darker.

## Analytics only after consent

With `GA_MEASUREMENT_ID` set, the cookie banner is shown and Google Analytics
is loaded only once the visitor accepts (`apps/web/src/analytics.ts`): before
that, and after a refusal, no request goes to Google and no cookie is set. The
previous site started measuring before the answer.
**Why:** the CNIL requires consent before audience cookies.
**Cost:** visitors who ignore or refuse the banner aren't counted, so the
figures are lower than the previous site's.

## Icons: lucide-react, plus a few Tabler paths

The kit's icon set is lucide-react. The eight icons it has no equivalent for
(massage, lungs, yoga, gong…) are inlined from Tabler Icons (MIT) in
`apps/web/src/components/icons.tsx`.
**Why:** the look of the previous site without a second icon dependency.

## Local containers on their own ports

The local Postgres listens on 5433 and Keycloak on 8181, not the starter's
5432 and 8180.
**Why:** another project started from the same starter runs on this machine,
and both must be able to run at once.

## Projects follow the starter

Projects are copies of the starter (`yarn rename`), not forks or packages.
Renovate updates versions in every repository with one shared policy
(`default.json`, a preset each `renovate.json` extends), and
`yarn sync-from-starter` merges the starter's other changes into a project,
file by file, with `yarn rename`'s rules applied. See `docs/starter-sync.md`.
**Why:** a shared tooling package can't carry CI, Docker or app code, and
needs a registry and releases for every change; merging the starter as a git
remote conflicts on every renamed line. Renovate replaced Dependabot because
Dependabot can't share a config between repositories.
Pull requests merge themselves once CI passes (GitHub auto-merge, CI required
on `main`, merge commits only: `scripts/setup-github.sh`): Renovate's
non-major updates, and syncs, which the starter triggers as soon as its
`main` changes. Since 2026-12-03 a sync whose conflicts Claude resolved merges
too ("Bot pull requests merge by rule, not by a model", above); conflicts left
unresolved and Renovate majors wait for a person.
Majors open a pull request in the starter only: projects extend `project.json`,
which holds them in the Dependency Dashboard, and the sync brings the
starter's major, with the code changes it needed. Projects keep Renovate for
the rest: the weekly lockfile, security fixes, and dependencies only they have.
**Why (majors):** the same major in four repositories meant the same code
changes made four times; the sync makes them once. Renovate stays in projects
because the sync never refreshes `yarn.lock` and can't see a project's own
dependencies.
**Why (auto-merge):** one person maintains the starter and its projects; a
clean, green sync is the starter's reviewed change arriving unchanged. A
resolved conflict, a judgement call CI can't check, first waited for a
person; the owner chose to trust Claude's resolution plus CI and the review
instead (2026-12-02).
**Revisit when:** there are more than about five active projects, or parts of
the starter (`ui`, `core`) stop changing per project: publish those as
packages.

## Mail over SMTP, logged when unconfigured

The BFF sends mail with Nodemailer through any SMTP server (Scaleway
Transactional Email for now), configured by `SMTP_*` and `MAIL_FROM` at
start. Without `SMTP_HOST` mail is logged and dropped; Vitest and the e2e
run empty it, so tests can't reach a real inbox.
**Why:** SMTP keeps the provider swappable without code changes, and one
switch (is a server set?) is simpler to trust than a per-environment rule.
**Revisit when:** a test must read a mail's content (a sign-in or invitation
link): add a local catcher such as Mailpit to the dev containers and point
the e2e run's `SMTP_HOST` at it, or when a provider's HTTP API is needed
(templates, bounces, webhooks).

## Deploys ship in the starter, off until turned on

The starter carries the whole deploy (`yarn deploy`, the server scripts,
`docker/compose.production.yaml`, the nightly `Deploy` workflow), first built
for zbeul. Nothing runs until a project sets the `DEPLOY` variable to `on`. Every
night around 02:00 (Paris), the workflow deploys the commit the nightly just
checked if the server doesn't run it yet and every check passed (see "A
nightly gates the deploy"); each deploy stops the app, backs the database up
to Cloudflare R2 and proves the backup restores before migrating, and a
failed migration, health check or public https check restores the database
(only if a migration ran) and starts the previous image. Nights without a
deploy back up all the same.
**Why:** each project would otherwise rebuild the same scripts, and drift;
shipped in the starter, a fix reaches every project with the next sync. At
02:00 nobody uses the app, so stopping it for a minute makes the backup
exact: nothing written between backup and rollback is lost. R2 has no egress
fees and an S3 API. Building on the server needs no registry.
**Revisit when:** a project is used at night or its database takes minutes
to dump (migrate without stopping, point-in-time recovery), or a project
deploys somewhere other than one Docker server.

## Google Analytics behind a consent banner, off by default

**In this project:** the starter's banner (English, Consent Mode v2, a
six-month expiry and a footer's "Cookie settings" to change the answer) was
not adopted. The site keeps its own French banner
(`components/cookie-consent.tsx`, see "Analytics only after consent" above):
it asks once, loads Google's library only after "Accepter", and sends page
views from the router. From the starter it takes the server side: GA is off
unless `GA_MEASUREMENT_ID` is set, and only then does the BFF write the id
into `index.html` and add Google's origins to the CSP.
**Open:** the CNIL expects a way to withdraw consent and a renewed question
after about six months; the site offers neither. Adopting the starter's
banner, or adding a "Gérer les cookies" link, is the client's decision (the
site has no footer).

## Precompressed assets, served by the BFF

A small Vite plugin (`precompress` in `apps/web/vite.config.ts`, on
`node:zlib`) writes brotli and gzip copies of the build's text files at
maximum compression; the BFF serves them with `serveStatic`'s `precompressed`
option and compresses `index.html` once at startup. Every static response
carries `Vary: Accept-Encoding`.
**Why:** compressing at build time costs nothing per request and allows
brotli's strongest level (about 13% smaller than gzip's best on this build), which is
too slow to run per request. Writing the plugin took 40 lines and no new
dependency.
**Revisit when:** a CDN or proxy in front compresses and caches on its own:
the copies then only cost image size.

## Theme contrast checked by a unit test

`scripts/theme-contrast.test.ts` computes WCAG 2.2 contrast for each token
pair the components use (text 4.5:1; input borders, the focus ring, buttons
and invalid borders 3:1), in every `packages/theme-*` package, for light mode
and each dark mode a theme defines (`prefers-color-scheme: dark`, `.dark` or
`[data-theme]`). Its pair lists name the pairs the UI kit draws. The default
theme's `--input` became `#7c8aa0` (3.3:1), from `#cbd5e1` (1.4:1).
**Why:** axe only sees the states the e2e tests reach, in the theme the app
imports; a customer theme, a dark mode or a hover colour isn't checked there.
Text sized as "large" (3:1) isn't assumed, so every text pair is held to 4.5:1.
**Revisit when:** the UI kit draws a new pair (a new token, or a token on a
new background): add it to `scripts/theme-contrast.ts`.

## Texts in react-i18next, French only, for the starter's screens

The starter moved every text into messages files read through react-i18next
(`apps/web/src/i18n.ts`, `apps/web/src/locales/fr.json`, `LANGUAGES` in
`packages/core/src/site.ts`). Here only the starter's own screens use it
(sign-in); the pages' French copy stays in the components, as the client's
content. The site is French only: `LANGUAGES` is `["fr"]`, so there is no
language picker, and the starter's English files, its bookings messages and
its stored-preferences store (language and theme) were not adopted.
**Why:** the site reproduces the previous one and has no other language; the
starter's header, footer and home page, with their texts, don't exist here.
**Revisit when:** a second language is wanted: add it to `LANGUAGES`, move the
pages' copy into the messages files, restore a language choice (stored
preference or address per language, see the starter's decision), and add
`hreflang` if pages must rank in both.

## No dark mode, no toasts yet

The starter's dark mode (the theme's `.dark` block, a header button,
`public/theme.js`) was not adopted: the theme has no dark palette and the
previous site had none. `toast()` and `<Toaster>` from `@relaxason/ui` are
available, but nothing uses them (the contact form shows its result in the
page).
**Revisit when:** the client asks for a dark theme: add a `.dark` block to
`packages/theme-relaxason` (the contrast test checks it) and bring back the
starter's `theme.js`, `theme.ts` and preferences store.

## Real 404s for an SPA, from the route tree

The build writes the app's route paths to `routes.json`, read from TanStack
Router's generated route tree (`routesManifest` in `apps/web/vite.config.ts`),
and the BFF answers 404 for any path that matches none, with the app's own
page, which renders "Oups... Quelque chose ne va pas !". Without the file it answers 200
everywhere, as before. The `www.` twin of `PUBLIC_URL`'s host redirects to
`PUBLIC_URL` (301), and only that host: a proxy that passes its upstream name
(`app:3000`) or an address must not loop.
**Why:** a 200 for an unknown address is a "soft 404" to Google, and a typo
or an old link looks like a page. The route tree is the single source of
routes, so nothing is listed twice. Redirecting only the `www.` twin covers
the usual duplicate without trusting the `Host` header beyond it.
**Revisit when:** routes are prerendered (see "Client-only SPA"): the static
pages then carry their own status. Or a route can tell from the URL alone
that its record doesn't exist (a slug list known at build time).

## A short README, with the guides in docs/

`README.md` holds what the project is, a quick start and a table of the
guides; each topic has its own page in `docs/` (architecture, development,
configuration, customizing, SEO and analytics, security, deployment, beside
new-project, auto-deploy and starter-sync). Scripts, workflows and
`.env.example` point to the page and section. **Why:** one 500-line README was
hard to read, and an agent that needed one section read all of it; a page per
topic is read only when needed. **Revisit when:** a page grows past one topic:
split it again rather than growing the README.

## Typography and layout are theme tokens

Besides colours, the theme sets the heading font, weight and letter spacing,
the content and text widths and the section spacing. `packages/ui` turns them
into `text-display`, `text-h1`/`h2`/`h3`, `text-lead`, `page-container`,
`page-section` and `prose-width`, and `scripts/heading-sizes.test.ts` (in
`yarn verify`) fails on a raw `text-2xl` or larger on an h1 to h3. Each page
lays itself out (`page-section` > `page-container`); the root layout no longer
wraps pages in a container. **Why:** pages chose their own sizes and drifted;
an agent building a page from a design needs one vocabulary, and a brand
changes the look in one file. Sections own their container so one can span
the full width with its own background. The utilities fall back to the
default values, so a theme made before the tokens keeps working, and `cn()`
knows the type utilities are sizes. `scripts/page-layout.test.ts` fails on a
page without `page-section`, so a page left without the old container is
caught rather than shown edge to edge.

A project syncing this: wrap each of its own pages (routes, page overrides,
its features' `*-page.tsx`) in `page-section` > `page-container`, remove any
container its layout routes add, and move its headings to the nearest
utility. Heading weight and tracking may change: have a person look at the
pages before merging. **Revisit when:** a page needs a size the scale doesn't
have: add a utility rather than a raw size.

## A design record per brand, written with the design skill

`docs/design.md` records what a brand does with the tokens (brief, direction,
type, section patterns, do's and don'ts, pages), and agents read it before
building a page. The `design` skill writes it with the person: brief and
references, two or three directions as throwaway pages on the theme's token
names, then the theme, global layout and pages. `yarn sync-from-starter` adds
the starter's copy (the default brand) once, on the sync that brings it, and
never changes or restores it after (`SEED_ONLY`). **Why:** tokens give one
vocabulary, but not the choices made with it; without a record each page
re-derives the brand from CSS. Mockups are agreed before code, but the result lives in the theme
and the real pages, not in mockup files. **Revisit when:** projects keep
design records elsewhere (a design tool), or several brands share one
repository.

## This site uses the kit's heading scale

The previous site's own heading classes (`.h1` to `.h4`: 34, 26, 22 and 18px)
are gone: headings use `text-h1`, `text-h2` and `text-h3`, and every home
section keeps its content in the one 1152px column (the intro, services and
call to action used to span the full width). The theme's type and layout
tokens: `--font-heading` is the body font, weight 700, no tracking, a 76rem
container, 6rem sections. **Why:** asked for by the site's owner after the
starter brought the scale: one vocabulary for every page, and a calmer, more
even layout on wide screens. Titles are larger on desktop (a page title 48px
instead of 34px). **Revisit when:** the client asks for a new look, through
the `design` skill.

## GitHub's runners, or your own with one variable

Every workflow job runs on `${{ vars.RUNNER || 'ubuntu-latest' }}`: GitHub's
runners unless the repository sets `RUNNER` to the label of its self-hosted
runners (docs/development.md, "CI"). The nightly deploy always stays on
GitHub's runners. **Why:** private repositories on GitHub Free get few
hosted minutes, and a project with its own server can run its CI there; one
variable keeps the workflows the same in every project, so syncs don't undo
it. The deploy job writes an SSH key and known hosts into the runner's home,
which a self-hosted runner shares between jobs and repositories. **Revisit
when:** a project needs a different runner per job, or the deploy key can be
kept out of the runner's home.

## A nightly gates the deploy

Every night at 01:13 (Paris) the `Nightly` workflow runs CI itself on
`main`, plus coverage of the unit and e2e tests together with minimums that
only go up (see "Coverage counts the e2e tests"), Playwright in Firefox
and WebKit with no retries, and a dependency audit. The deploy that follows
deploys the commit it checked only if everything passed, and backs up either
way. A red night opens one `nightly` issue, and while it's open the pull
requests that merge themselves (Renovate's, the starter's sync) wait.
Releases, Claude's fix and deploying the CI image follow
(`docs/specs/nightly-and-release.md`).
**Why:** changes reach production without a person reading each one, so the
gate before production must be the most thorough run, not the quickest; a
pull request stays fast with Chromium and retries. Flaws in dependencies
appear without a code change, which only a scheduled run catches. A failure
nobody sees is the main risk, hence one issue rather than a red run in
Actions, and no new changes merged on top of it. The nightly calls CI rather
than copying it, so the two never drift. Renaming `ci.yml` to `verify.yml`
was rejected: the deploy and the required checks know it by name, and every
project would get the rename for nothing.
**Revisit when:** the nightly takes too long to finish before 02:00, or a
project on GitHub's runners runs out of minutes: run the full suite only on
nights when `main` changed.
It starts at 01:13, not on the half hour: GitHub starts scheduled workflows
late when it's busy, worst on round minutes, and in November 2026 the 01:30
runs started four to ten hours late. GitHub promises no start time either way.
**Revisit when:** runs still start hours late: trigger the nightly from a
machine's cron through `workflow_dispatch`.

## Coverage counts the e2e tests

`yarn test:coverage` merges the coverage of the Vitest suites with the
Playwright tests' (the browser's in Chromium, the BFF's through
`NODE_V8_COVERAGE`), by source file, with monocart-coverage-reports, and
checks it against `coverage-minimums.json`, which each project owns.
Whole journeys are e2e scenarios (`*.scenario.spec.ts`, the `e2e-scenario`
skill).
**Why:** most of an app's code (screens, routes, the BFF's handlers) is
proven by the e2e tests, so a unit-only figure says little and pushes towards
unit tests of code that a journey already proves. The minimums differ per
project, so they live in a file the sync seeds once and never changes,
rather than in `vitest.config.ts`, which it updates. Chromium only: the other
browsers run the same code.
A file's totals depend on which compile loaded it (Vitest's or the
build's), so the figures are stable from run to run but not exact
per file (docs/development.md, "Coverage").
**Revisit when:** the e2e run with coverage gets much slower than without, a
project needs coverage per package, or that limit makes a ratchet fail for
adding a test.

## tar 8 through a resolution

**Decision:** the root `package.json` resolves `tar` to `^8.0.2`.
**Why:** `node-gyp` (brought in only by `fsevents`, optional, macOS) asks for
`tar` 7, and every 7.x has high advisories fixed only in 8.0.0 and 8.0.2.
Install scripts are off, so `node-gyp` never runs: the resolution only keeps
the audit honest, without leaving `tar` out of it.
**Revisit when:** `node-gyp` asks for `tar` 8 or later: remove the resolution.

## A try the infrastructure stopped isn't an attempt

**Decision:** the Bot fix workflow counts only what Claude's fix came to
(pushed, refused, nothing to push, a broken handover) as one of the 3 attempts
per pull request. A try the infrastructure stopped (a failed fetch, a push
refused because Renovate rebased the branch meanwhile, a pull request changed
since the plan) leaves a `bot-fix retry` comment instead, capped at 5.
**Why:** on 2026-12-14 a wrong auth header made every bot fix's fetch fail
for eleven days, and a rebase raced the first push after the fix: four of five pull
requests reached the cap with correct fixes that never landed. The retry cap
still stops a lasting breakage before it spends the daily budget.
**Revisit when:** retries hit their cap often: the infrastructure needs fixing.

## Renovate rebases only a pull request in conflict

**Decision:** `default.json` sets `rebaseWhen: conflicted`: Renovate rebases
its pull requests when they conflict with `main`, not each time `main` moves.
**Why:** a bot fix takes minutes from plan to push, longer on a busy runner,
and any merge to `main` meanwhile made Renovate rebase the branch and the
fix's push fail: on 2026-12-14 that happened to both pushes the bot tried.
The rulesets don't require a branch up to date with `main`
(`scripts/setup-github.sh`), so a pull request merges without the rebase.
The costs: its CI ran on an older `main`, so two changes that pass apart can
break together (CI on `main` and the nightly catch that, before any deploy);
and a pull request red because of `main` no longer turns green when `main`
is fixed: it waits for a conflict, a new version or its rebase box, and Bot
fix may meanwhile spend an attempt fixing on the branch what `main` already
fixed. A held run of CI past 30 days likewise needs its rebase box
(`scripts/rerun-held.sh`).
**Revisit when:** `main` turns red after a Renovate merge that passed on its
own, Bot fix fixes on a branch what `main` already fixed, or the rulesets
start to require an up-to-date branch. The better fix then is Bot fix
merging `main` in before calling Claude when the branch is behind.

## The server's address and port are secrets

**Decision:** `DEPLOY_SSH` (`<user>@<server>`) and `DEPLOY_PORT` are secrets
of the `production` environment, and the deploy's off switch is a separate
repository variable, `DEPLOY` (`on`), since a job's `if:` can't read a secret.
`DEPLOY_DIR` and `DEPLOY_URL` stay variables.
**Why:** a variable is printed in clear in every run's log: on 2026-12-24
zbeul's nightly showed its server's user, address and port to anyone who can
read the repository's Actions. A secret shows as `***`. The folder and the
public URL aren't secret, and as secrets would hide every mention of them in
the logs.
**Revisit when:** no project still has the old `DEPLOY_SSH` variable: drop
the workflow's fallback to it.

## js-yaml 4.3.3 through a resolution

**Decision:** the root `package.json` resolves `js-yaml` to `^4.3.3`.
**Why:** `orval` (dev only, it generates `packages/api`) pins `js-yaml` to
exactly 4.3.2, which has a high advisory (GHSA-2xrw-5p2q-h55j) fixed in 4.3.3.
No `orval` release asks for the fix yet. A patch of the same major, so `orval`
works the same, and the generated client is unchanged.
**Revisit when:** `orval` depends on `js-yaml` 4.3.3 or later: remove the
resolution.
