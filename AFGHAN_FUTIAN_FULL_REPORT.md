# Afghan Futian — Full Project Report & Afghan Futian 2.0 Recommendations

**Prepared:** 7 December 2026
**Baseline reviewed:** `main` at `9f3a761` (21 November 2026) — the commit that produced the current live deployment
**Live site:** <https://www.afghanfutian.com/>
**Repository:** local Git working tree at `/Users/sm/Codes/Afghan_Futain`
**Report type:** evidence-based audit of the existing product, followed by a 2.0 recommendation

> **Scope note.** This report does not change any application code, content, configuration or deployment. It describes what exists, what works, what is incomplete and what could not be verified. The only file created is this report.
>
> **Working-tree note.** Four files contain an uncommitted, locally verified navigation/focus fix (see §9.3): `src/components/Navbar.jsx`, `src/lib/motion.js`, `src/sections/Hero.jsx`, `src/styles/index.css`. Nothing has been committed, pushed or deployed. Production still runs the committed `2xl` navigation behaviour.

---

## Status legend

| Label | Meaning |
| --- | --- |
| **VERIFIED** | Exercised against the live site or the local build during this review, with a recorded result. |
| **CODE-COMPLETE** | Implemented and covered by tests/build, but not proven end-to-end in production. |
| **DRAFT** | Present in the repository but explicitly not final (legal, placeholder content). |
| **NOT VERIFIED** | Cannot be confirmed from the repository or from the live probes available here. |
| **MISSING / BROKEN** | Not implemented, or behaves incorrectly. |

---

## 1. Executive summary

Afghan Futian is a **live, polished, trilingual corporate marketing site** for an international sourcing, trading and supply-chain company with operations in Yiwu, China and Kabul, Afghanistan. It is not a prototype: the production deployment serves a complete ten-page experience plus a 404, with a strong editorial design system, GSAP-driven motion, English/Pashto/Dari localisation, a validated enquiry form backed by a Vercel Function and Resend, and a Cal.com booking surface.

The engineering quality is unusually high for a marketing site. Content is centralised, the contact validation rules are shared between browser and server, secrets are server-only, the CSP is strict, the legal copy is candid about what is undecided, and **183 automated tests pass**. The live deployment also returns a complete set of security headers and correctly rejects malformed API requests.

It is **not yet a finished commercial launch**. The main gaps are not visual:

1. **The privacy notice contradicts the shipped booking page.** The notice says Cal.com code is not loaded and its calendar is not embedded; the live `/schedule` page embeds `cal.com` in an iframe.
2. **Email delivery is unverified.** Resend is integrated and a DKIM key exists, but the `send` subdomain is delegated to a different mail provider, root SPF names only Hostinger, DMARC is `p=none`, and no real enquiry was sent during this review.
3. **Discovery is SPA-only.** Every unknown path returns HTTP 200, the static HTML carries homepage metadata on every route, and canonical/sitemap URLs use the apex domain while the site is served on `www`.
4. **Launch placeholders remain.** All 25 photographs and the Open Graph image are Unsplash placeholders; Pashto/Dari copy still needs native-speaker review; the Privacy and Terms documents are explicitly drafts awaiting legal review.
5. **Hosting is commercially unsuitable as-is.** The project runs on Vercel Hobby, whose terms do not permit commercial use.
6. **A complete custom scheduling backend is implemented, tested — and unused.** The UI uses the Cal.com iframe instead; the custom `/api/schedule/*` surface is effectively dormant and currently CORS-rejects the live `www` origin.

The right 2.0 strategy is therefore **not a redesign**. It is a launch-hardening and platform upgrade: make the public claims true, make the site indexable and measurable, replace placeholder content, finish or remove the unused scheduler, and move content into an operable system so the business can update the site without a developer.

---

## 2. What Afghan Futian is

### 2.1 The business

Afghan Futian Trading Company is an **international sourcing, trading and supply-chain company** that connects buyers with China's supplier base and coordinates the work between them: sourcing, production timelines, export arrangements and international movement of goods.

The site's own positioning, drawn from `src/data/company.js` and the content modules:

- **Origin:** Yiwu, Zhejiang Province, China — where suppliers, production and export consolidation take place.
- **Afghanistan presence:** two Kabul locations (Noor Plaza, Qala-e-Fathullah; Sader Market, Mandawi).
- **Contact:** `contact@afghanfutian.com`; China `+86 147 5788 1420`; Afghanistan `+93 70 513 2426`.
- **Social:** Facebook, Instagram and TikTok profiles are published and mirrored in structured data.

The site deliberately avoids claims it cannot substantiate: no invented founding date, staff count, certifications, client logos, shipment volumes or offices beyond the supplied addresses.

### 2.2 Business purpose of the website

1. **Establish credibility** for an international trading company operating between China and Afghan/Central Asian and global markets.
2. **Explain the operating model** — four capabilities treated as one continuous chain rather than four unrelated products.
3. **Generate qualified enquiries** with a structured form that captures product, quantity, destination and timeline.
4. **Enable direct booking** of a 30-minute meeting through Cal.com.
5. **Reach audiences in their own language** — English, Pashto and Afghan Dari, including right-to-left layout.
6. **Publish honest legal and contact information**, even while some items remain drafts.

### 2.3 Services presented

| Capability | What the site says it covers |
| --- | --- |
| **Global Sourcing** | Product and supplier sourcing in China, coordinated end to end. |
| **International Trade** | The trading relationship around a requirement, not a catalogue. |
| **Supply Chain** | One thread from requirement through production and export. |
| **Logistics & Transportation** | Movement arranged around destination and timeline. |
| **Global Network** | One sourcing origin, coordinated outward; explicitly not a claim about specific lanes. |

The contact form's service list mirrors this: Global Sourcing, International Trade, Supply Chain Coordination, Logistics & Transportation, General Enquiry.

### 2.4 Target audience

- International buyers, importers, wholesalers, distributors and retailers sourcing from China.
- Small and mid-sized businesses that need coordination rather than a marketplace listing.
- Afghan and diaspora traders and companies linking China, Afghanistan and third markets.
- Prospective partners who need to understand the company's method before making contact.
- Readers who prefer Pashto or Dari, including RTL readers on mobile.

### 2.5 Brand tone

Editorial, restrained and deliberately non-salesy. The copy states method and limits ("we are not a marketplace", "we only represent capabilities we can genuinely deliver") rather than promising outcomes. The visual language — ink grounds, full-bleed photography, hairline rules, numbered sections, one accent colour — supports that seriousness.

---

## 3. Production status at a glance

| Area | Status | Evidence / caveat |
| --- | --- | --- |
| Public website | **VERIFIED live** | `https://www.afghanfutian.com/` returns 200 with the built SPA. |
| Apex domain | **VERIFIED** | `https://afghanfutian.com/` returns `308` to `https://www.afghanfutian.com/`. |
| All named routes | **VERIFIED** | Every page plus `/ps/about`, `/fa/about`, `/services` and even `/nonexistent-page` returns 200 via SPA fallback. |
| Navigation/footer | **VERIFIED** | Present on all routes; production uses the committed `2xl` breakpoint. |
| English content | **VERIFIED** | Full page copy renders from data modules and dictionaries. |
| Pashto/Dari content | **VERIFIED structurally** | 813 keys per locale, parity tested. Native-speaker quality **NOT VERIFIED**. |
| Contact form UI | **CODE-COMPLETE** | Client validation, error summary, success/failure states, mailto fallback. |
| Contact API | **VERIFIED partially** | `GET /api/contact` → 405, `POST {}` → 400 JSON, `OPTIONS` → 204. Real email delivery **NOT VERIFIED**. |
| Resend integration | **NOT VERIFIED** | Code complete; DNS shows DKIM but the `send` subdomain points to a non-Resend provider. No live send attempted. |
| Cal.com booking | **VERIFIED partially** | Event page returns 200; live bundle contains the configured event link. No real booking was made. |
| Custom scheduling API | **VERIFIED partially** | `/api/schedule/availability` returns real Cal.com slots for the apex Origin. The UI does not use it. |
| Scheduling webhook | **CODE-COMPLETE** | Signed-webhook handler and tests exist; real Cal.com delivery **NOT VERIFIED**. |
| Security headers/CSP | **VERIFIED** | Present on HTML and API responses. |
| Legal pages | **DRAFT** | Both pages display a "not reviewed by a lawyer" banner. |
| Photography | **DRAFT/placeholder** | 25 Unsplash images, all marked `isPlaceholder: true`. |
| Open Graph image | **DRAFT/placeholder** | Points at an Unsplash URL, not a designed 1200×630 asset. |
| SEO metadata | **PARTIAL** | Per-route metadata is applied client-side; static HTML is homepage-only. Soft 404s. |
| Automated tests | **VERIFIED** | 183/183 pass, 16 suites. |
| Lint/build | **VERIFIED** | Build succeeds; six pre-existing warnings. |
| Hosting licence | **RISK** | Vercel Hobby is not licensed for commercial use. |
| Monitoring/analytics | **MISSING** | No analytics, error tracking, uptime monitoring or Search Console verification found. |

**Bottom line:** the product is live and demonstrably functional, but several externally facing claims and operational dependencies are not yet proven. It should be treated as a high-quality release candidate, not a fully certified production launch.

---

## 4. Site map and page-by-page inventory

### 4.1 Routes

| Route (English) | Pashto | Dari | Purpose |
| --- | --- | --- | --- |
| `/` | `/ps` | `/fa` | Homepage narrative |
| `/about` | `/ps/about` | `/fa/about` | Company, model, values, team |
| `/sourcing` | `/ps/sourcing` | `/fa/sourcing` | Global sourcing capability |
| `/supply-chain` | `/ps/supply-chain` | `/fa/supply-chain` | Supply-chain coordination |
| `/logistics` | `/ps/logistics` | `/fa/logistics` | Logistics and transportation |
| `/global-network` | `/ps/global-network` | `/fa/global-network` | Network shape and reach |
| `/schedule` | `/ps/schedule` | `/fa/schedule` | Cal.com meeting booking |
| `/contact` | `/ps/contact` | `/fa/contact` | Enquiry form and details |
| `/privacy` | `/ps/privacy` | `/fa/privacy` | Draft privacy notice |
| `/terms` | `/ps/terms` | `/fa/terms` | Draft terms of use |
| `/services` | `/ps/services` | `/fa/services` | Legacy alias → `/sourcing` |
| `*` | `*` | `*` | Client-side 404 |

All routes are registered explicitly in `src/App.jsx`; locale prefixes are alternate URLs for the same page component, so switching language does not remount the page.

### 4.2 Homepage

The homepage is a six-section cinematic narrative:

1. **Hero** — full-bleed photograph, masked headline reveal, supporting copy, primary and secondary calls to action, meta rail and scroll cue.
2. **Introduction** — "Sourcing, coordination and movement, held together as one operation", with three wayfinding anchors into the service pages and a visible note that photography is illustrative.
3. **Capabilities** — four capabilities as one continuous chain, with a desktop preview panel.
4. **Global Network** — one confirmed origin, a coordination point, and destination logic; deliberately avoids invented lanes and volumes.
5. **Process** — five steps: understand requirements, source in China, coordinate the supply chain, arrange export and transportation, support global delivery.
6. **Why Afghan Futian** — four differentiators: grounded in China's supply base, one coordinated conversation, requirements before quotations, built around the destination.

The shared **Closing CTA** is rendered by the layout on every page except Contact, Privacy, Terms and the schedule routes.

### 4.3 About

- Hero: "Trade is more than movement."
- Company section.
- Operating model with an index grid.
- A "plain terms" ledger section — explicit statements about what the company is and is not.
- Values grid (clarity, reliability, and two further values) plus a team callout.
- Next-step CTA.

### 4.4 Sourcing

- Hero: "We start where the suppliers are."
- Overview.
- Sourcing sequence as an index grid.
- How a brief is handled.
- Limits section — what the company will not claim or do.
- Next step.

### 4.5 Supply Chain

- Hero: "One thread from requirement to export."
- Overview.
- The thread itself.
- A dark "single point" section on one coordinated conversation.
- Limits.
- Next step.

### 4.6 Logistics

- Hero: "Movement, arranged around the destination."
- Overview.
- Arrangement options in an index grid.
- Dark limits section.
- Next step.

### 4.7 Global Network

- Hero: "From China. Across the world."
- Network shape.
- Plain-terms ledger.
- Dark future-facing section.
- The earlier WebGL globe experiment (`GlobeStage`, `useWebGLCapability`, `src/data/network.js`) is **not on main**; it is preserved on the redesign backup branch.

### 4.8 Schedule

- Ink-only page with no photograph, treated as a utility.
- `PageHero` with fallback email and enquiry-form links.
- "Choose a time" section, three steps, and the **Cal.com iframe**.
- Sidebar explaining what the booker will ask for, what happens after booking, and the Kabul default timezone.
- When `VITE_CAL_LINK` is absent, an honest "calendar is not connected" state with enquiry/email alternatives.
- The iframe wrapper handles loading, ready, timeout/error and retry states, accepts Cal.com `postMessage` height events only from cal.com origins and only from its own frame, and offers a direct external link.

**Important:** although `api/schedule/*` is implemented, the Schedule page uses the Cal.com iframe, not the custom booker. There is no UI that calls `/api/schedule/availability`, `/book`, `/manage`, `/cancel` or `/reschedule`.

### 4.9 Contact

- Hero: "Start a conversation."
- Company contact details — email, both phones, three locations with map search links.
- Seven-field enquiry form: name, company, email, telephone, country, service, requirement. Hidden honeypot. Submission timing metadata.
- "If you would rather write" callout.
- "About these details" callout.
- Client-side validation on blur, full validation on submit, an accessible error summary with links to fields, focus management, a live submitting state, a success panel, a failure panel with retry and a prefilled `mailto:` fallback.

### 4.10 Privacy and Terms

- Both share `LegalDoc`, with a sticky contents rail and scroll-spy.
- Both open on the ink ground without photography.
- Both display a draft banner stating they have not been reviewed by a lawyer.
- The Privacy notice describes data collected by the form, third-party assets, retention (undecided), and the booking flow.

### 4.11 404

- Client-side `NotFound` page with a dedicated title/description and `noindex, nofollow`.
- Because of the SPA rewrite, the HTTP status is **200**, not 404. See §11.6.

### 4.12 Persistent shell

`MainLayout` owns everything that survives navigation:

- Lenis smooth scrolling and scroll restoration.
- First-load preloader (also reused for language changes).
- Navbar with desktop links, language switcher, primary CTA, secondary "Schedule a Meeting" CTA, and a full-screen mobile menu.
- `<main id="main">` with focus management.
- Page-scoped error boundary, keyed on the locale-stripped path.
- Shared closing CTA.
- Footer with services, company, legal and social links.
- Scroll progress bar.
- Root-level and page-level error boundaries.
- A `<noscript>` fallback in `index.html` that explains the JavaScript requirement and gives the contact email.

---

## 5. Design system, content model and motion

### 5.1 Design tokens

Tailwind CSS 4 is configured entirely in `src/styles/index.css` through `@theme`; there is no `tailwind.config.js`. The palette is built around:

- **Canvas** — warm off-white background.
- **Ink** — near-black editorial ground.
- **Surface** — secondary light panel.
- **Accent** — a single warm accent used for emphasis and progress.
- **Line / line-invert** — hairline rules tuned for light and dark grounds.
- **Muted / muted-strong** — body and secondary text.
- **`--focus-ring`** — a surface-aware focus token introduced by the local uncommitted fix, so keyboard focus stays visible on both the dark hero and the light solid header.

Typography uses locally served **Vazirmatn** (Latin and Arabic) with **Noto Sans Arabic** as a Pashto glyph fallback. No external font requests are made; the Latin face is preloaded.

### 5.2 Components

| Component | Role |
| --- | --- |
| `Navbar` | Desktop links, language switcher, CTAs, mobile overlay menu. |
| `Footer` | Services, company, legal, social, contact. |
| `Button` | Link/button variants and sizes. |
| `PageHero` | Shared inner-page opening with image, label, title, description, meta rail. |
| `SectionIntro` | Section label, index, heading, support copy and rule. |
| `SectionLabel`, `SectionRail` | Editorial numbering and orientation. |
| `IndexGrid` | Numbered multi-column content grid. |
| `ImagePlate`, `Media` | Responsive image frames with `srcset`, lazy loading and art direction. |
| `LegalDoc` | Long-form legal document with contents rail and scroll-spy. |
| `PlainTerms` | Plain-language ledger block. |
| `Callout` | Editorial aside. |
| `FormField` | Label, hint, error, ARIA wiring. |
| `ContactForm` | Full enquiry flow. |
| `ScheduleEmbed` | Cal.com iframe with lifecycle states. |
| `LanguageSwitcher` | Locale change through the preloader transition. |
| `Preloader` | First-load curtain and language-transition curtain. |
| `ScrollProgress` | Reading progress indicator. |
| `ErrorBoundary` | Page-level and root-level resilience. |
| `Logo`, `SocialLinks`, `NextStep` | Identity, social and continuation. |

### 5.3 Imagery and art direction

- 25 images, all Unsplash CDN placeholders, all marked `isPlaceholder: true`.
- Centralised in `src/data/media.js` with alt text, focal-point guidance and standard widths `[640, 960, 1280, 1600, 2000]`.
- Built URLs use `auto=format`, `fit=crop`, quality 72 and optional aspect ratio/crop entropy.
- The homepage openly labels photography as illustrative — an honest choice, but still a launch placeholder.
- The Open Graph image is also a placeholder URL, not a designed asset hosted on the domain.

### 5.4 Motion

- **GSAP + ScrollTrigger** for hero entrances, line reveals, image unmasking, parallax and scroll-driven section transitions.
- **Lenis** for smooth scrolling.
- **Preloader** on first load only, then reused as a language-change curtain that covers the viewport, applies the locale/direction change, waits for fonts, and lifts.
- **Reduced motion** disables the preloader and resolves animations to their end state.
- **ScrollTrigger refresh** runs after locale changes and after fonts settle, because translated copy changes section heights.
- Vendor chunks are split (`gsap`, `lenis`, `vendor`) so first paint is not blocked by animation code.
- The local nav fix also touched `src/lib/motion.js` and `Hero.jsx`; those changes are uncommitted and not in production.

### 5.5 Accessibility

Implemented:

- Semantic landmarks, one `<h1>` per route, skip link.
- Visible focus ring on interactive elements, including a surface-aware token.
- Focus moved to `#main` on navigation.
- Reduced-motion support.
- Accessible form errors: `role="alert"` summary, links to fields, focus transfer, `aria-describedby`, live status regions.
- Keyboard-operable mobile menu and language switcher.
- Alt text on every image.
- Error boundaries that focus their fallback and use plain links.
- Manual keyboard verification at 1024px during the local nav fix.

Not established:

- No automated axe/Lighthouse accessibility test in CI.
- No formal WCAG 2.2 AA audit.
- Contrast is claimed as measured in the README but was not independently re-measured here.
- RTL keyboard and screen-reader behaviour has not been audited.

---

## 6. Architecture and technology stack

### 6.1 Stack

| Layer | Technology | Version |
| --- | --- | --- |
| UI | React | 19.3 |
| Build | Vite | 8.3 |
| Routing | React Router DOM | 7.18 |
| Styling | Tailwind CSS + `@tailwindcss/vite` | 4.3 |
| Animation | GSAP + `@gsap/react` + ScrollTrigger | 3.15 |
| Smooth scroll | Lenis | 1.3 |
| Icons | lucide-react | 1.73 |
| i18n | i18next + react-i18next | 27.2 / 18.0 |
| Server | Vercel Functions (Node ESM) | — |
| Email | Resend HTTP API | — |
| Scheduling | Cal.com public booker + Cal.com API v2 | — |
| Tests | Node built-in test runner | Node 26.13 |
| Lint | oxlint | 1.90 |

No state-management library, database, CMS, authentication, analytics package or CSS framework beyond Tailwind is present.

### 6.2 Repository shape

```
api/                 three Vercel Functions: contact, schedule, webhook
server/              handlers, scheduling server library, mailer, tests
src/
  animations/        GSAP timelines (hero, text, scroll)
  components/        reusable UI
  data/              company, navigation, pages, home, services, legal,
                     media, contact, scheduling, service options
  hooks/             smooth scroll, document metadata, nav sentinel
  i18n/              routing, localisation, hooks, server copy, 33 dictionaries
  layouts/           MainLayout
  lib/               API client, validation, scheduling helpers, GSAP, motion
  pages/             ten routed pages + 404
  sections/          homepage sections
  styles/            Tailwind theme and authored CSS
public/              fonts, favicon, headers, redirects, robots, sitemap
```

Measured size: **18,297 lines** across `src`, `server` and `api` (JS/JSX/JSON), including **46 JSX files**, **35 JS files**, **22 server JS files**, **17 test files** and **33 locale JSON files**.

### 6.3 Rendering model

- A **client-rendered SPA**. The server returns `index.html` for every non-API path; React Router resolves the page in the browser.
- This gives fast client-side navigation and a persistent shell, but has direct SEO and first-paint consequences (§10).
- The production build is a static `dist/` plus three serverless functions.
- `MainLayout` keeps navigation, footer, smooth scroll and the language transition alive across route changes.
- `ErrorBoundary` is mounted twice — around the router and around the page outlet — so a page crash does not take down the shell.

### 6.4 Content and data architecture

Every concern has a single source of truth:

| Module | Contents |
| --- | --- |
| `src/data/company.js` | Legal name, website, email, phones, three locations, social URLs, `siteUrl()`. Framework-free so server functions can import it. |
| `src/data/navigation.js` | Routes, primary/navbar/footer/legal links, per-route metadata, contact re-exports. |
| `src/data/home.js` | Homepage narrative, network stations, closing CTA. |
| `src/data/pages.js` | About, Sourcing, Supply Chain, Logistics, Global Network page copy. |
| `src/data/services.js` | Four capabilities, five process steps, differentiators, values, service options. |
| `src/data/legal.js` | Draft Privacy and Terms content plus draft banner copy. |
| `src/data/media.js` | 25 images, alt text, widths, URL builder, Open Graph image. |
| `src/data/contact.js` | Form fields, validation messages, form copy. |
| `src/data/serviceOptions.js` | Shared service list for browser and server. |
| `src/data/scheduling.js` | Cal.com configuration, embed URL, booking copy. |

This is excellent for a developer-maintained site. It is also the main content-operations limitation: every copy change is a code change and a deploy.

### 6.5 Internationalisation architecture

- Three locales: **English** (`en`), **Pashto** (`ps`), **Afghan Dari** (`fa-AF`, URL prefix `/fa`).
- English keeps unprefixed URLs; Pashto and Dari use `/ps` and `/fa`.
- **11 namespaces** per locale: common, company, contact, email, home, legal, media, navigation, pages, scheduling, services.
- **813 keys per locale**, with automated parity tests.
- Locale is derived from the URL; switching language updates URL, document direction, `lang`, metadata and canonical/hreflang through the preloader transition.
- RTL layout and Arabic-script fonts are handled globally.
- Cal.com iframe content is **not** localised by the site; it follows Cal.com's own locale rules. This is documented as a limitation.
- Native-speaker review of Pashto and Dari remains outstanding.

### 6.6 Build output

- `dist/` is about **1.3 MB across 20 files**.
- Approximate uncompressed chunk sizes observed: app JS ~537 KB, vendor ~257 KB, GSAP ~121 KB, CSS ~51 KB.
- Fingerprinted assets are cached immutably by Vercel; the HTML shell is revalidated.
- The main app chunk is large for a marketing site; **compression and runtime performance were not re-measured** in this review.

---

## 7. Backend, APIs and integrations

### 7.1 Vercel Functions

Three entry points only, which matters on plan function limits:

| Function | Public routes | Role |
| --- | --- | --- |
| `api/contact.js` | `/api/contact` | Enquiry validation, anti-bot checks, Resend notification and confirmation. |
| `api/schedule.js` | `/api/schedule/{availability,book,manage,cancel,reschedule,reminder}` | Custom scheduling backend, dispatched by `route` query parameter. |
| `api/webhook.js` | `/api/schedule/webhook` | Cal.com signed webhook receiver. |

`vercel.json` rewrites each public schedule path to the single function **before** the SPA catch-all, and the catch-all excludes `/api/`.

### 7.2 Contact endpoint

Implemented behaviour:

- POST only; other methods get 405 with `Allow`.
- 64 KB body ceiling; malformed JSON rejected.
- Shared `validateForm` rules with the browser.
- Honeypot field silently accepted (so bots do not learn).
- Minimum fill time 3 seconds; timestamps older than 24 hours or in the future are ignored.
- Rate limit: 5 submissions per client per 10 minutes.
- Deduplication of identical enquiries for 5 minutes.
- Sends a company notification and a visitor confirmation through Resend.
- Provider idempotency key derived from a hash of the enquiry.
- PII-free structured logs: reason codes, provider message IDs, no names, bodies, addresses or keys.
- If `RESEND_API_KEY` is absent, returns 503 rather than pretending success.
- Optional CORS only when `CONTACT_ALLOWED_ORIGIN` is configured.
- In-memory rate limit/dedupe state is per function instance, documented as best-effort.

Live probe results:

| Probe | Result |
| --- | --- |
| `GET /api/contact` | **405**, `Allow: POST, OPTIONS` |
| `OPTIONS /api/contact` | **204** |
| `POST {}` | **400** with validation JSON |
| Real delivery | **Not tested** — no credentials/side effects used in this review |

### 7.3 Custom scheduling backend

This is a substantial, well-tested subsystem:

- Cal.com API v2 integration with per-endpoint API versions.
- Availability, booking, manage, cancel, reschedule and reminder handlers.
- HMAC-signed capability tokens for management links, with timing-safe comparison.
- Idempotency keys, booking deduplication and rate limiting.
- Branded transactional email templates, with Resend idempotency and scheduled reminders.
- Protected cron/reconciliation endpoint using `CRON_SECRET`.
- Signed webhook verification and booking lookup.
- Dedicated tests for availability, booking, manage, cancel/reschedule, CORS and webhook behaviour.

**However:** the React app never calls these routes. `/schedule` renders the Cal.com iframe. This makes the custom backend dormant duplication rather than a working product feature.

Live evidence that its Cal.com credentials are configured:

- `GET /api/schedule/availability?from=…&to=…&timeZone=Asia/Kabul` with `Origin: https://afghanfutian.com` returned **200** with real slots, the event title, 30-minute duration, 120-minute notice and Google Meet location.
- The same request with `Origin: https://www.afghanfutian.com` returned **403 forbidden**.

The second result is important: the live site is served on `www`, but the API's allowed origin is the apex. If the custom booker were wired into the live UI, its calls would fail unless the allowed origin is corrected.

### 7.4 Cal.com booking

- Public event page `https://cal.com/afghanfutian/meeting` returns **200**.
- The production bundle contains the configured event URL, so `VITE_CAL_LINK` was set at build time.
- The embed is an iframe, not Cal.com's JavaScript embed, specifically to keep `script-src 'self'`.
- The wrapper listens for dimension and ready events, validates origin and frame identity, and exposes a retry/direct-link error state.
- Default timezone is `Asia/Kabul` via Cal.com's `cal.tz` parameter.
- End-to-end booking, confirmation email, Google Meet link, reschedule and cancel flows were **not exercised**.

Minor defect: `CAL_PUBLIC_URL` includes `embed=true`, so the "open directly" external link opens Cal.com's embedded view rather than the clean public booking page.

### 7.5 Integrations summary

| Integration | Direction | Status |
| --- | --- | --- |
| **Resend** | Server → email | Code complete; live delivery unverified. |
| **Cal.com booker** | Browser iframe | Live event reachable; no real booking tested. |
| **Cal.com API v2** | Server → Cal.com | Live availability verified; UI unused. |
| **Cal.com webhook** | Cal.com → server | Code complete; real delivery unverified. |
| **Hostinger mail** | Inbound MX | Configured (`mx1/mx2.hostinger.com`). |
| **Unsplash CDN** | Browser images | Live, but placeholder and third-party. |
| **Google Maps** | Outbound search links | Address searches, not guessed pins. |
| **Social platforms** | Outbound links | Published on site and in JSON-LD. |
| **Local fonts** | Self-hosted | No external font request. |

---

## 8. Hosting, domain, email, security, SEO and performance

### 8.1 Hosting

- **Vercel** serves the static build and the three functions.
- `vercel.json` defines SPA rewrites, API rewrites, immutable asset caching and security headers.
- `netlify.toml`, `public/_headers` and `public/_redirects` also exist for Netlify/Cloudflare Pages, but those hosts would need the API hosted separately. Maintaining three host configurations invites drift and should be reduced to the chosen platform.
- **Licensing risk:** Vercel Hobby is for personal, non-commercial use. A trading company website is commercial. Production should run on **Vercel Pro** or a comparable commercial plan/host.

### 8.2 Domain and DNS

- Apex `afghanfutian.com` → `308` → `https://www.afghanfutian.com/`.
- `www` serves the site (HTTP 200).
- Canonical, Open Graph URL, sitemap and `COMPANY.website` all use **`https://afghanfutian.com`** (apex), which redirects to `www`.
- HSTS is present on both (apex `max-age=63072000`; `www` `max-age=31536000`).
- Root MX: `mx1.hostinger.com` (5), `mx2.hostinger.com` (10) — inbound mail is Hostinger.
- Root SPF: `v=spf1 include:_spf.mail.hostinger.com ~all`.
- DMARC: `v=DMARC1; p=none`.
- Resend DKIM: a key exists at `resend._domainkey.afghanfutian.com`.
- `send.afghanfutian.com` is a **CNAME to `send.forge.rmta.net`**, whose SPF lists non-Resend/SES IP ranges. This is inconsistent with a standard Resend sending-domain setup.
- No CAA or registrar information was confirmed; those probes did not produce usable output in this session.

**Conclusion:** inbound mail is plausibly functional through Hostinger. Outbound Resend delivery is **not proven** and the sending-domain DNS looks partially misconfigured. Verify domain status in the Resend dashboard, align the `send` subdomain and SPF, then run real delivery tests to Gmail, Outlook and a corporate inbox.

### 8.3 Security

Verified response headers on HTML and API:

- `Content-Security-Policy` with `script-src 'self'`, `style-src 'self'`, `img-src 'self' data: https://images.unsplash.com`, `font-src 'self'`, `connect-src 'self'`, `frame-src https://cal.com`, `frame-ancestors 'none'`, `base-uri 'self'`, `form-action 'self'`, `object-src 'none'`.
- `Strict-Transport-Security`.
- `X-Content-Type-Options: nosniff`.
- `Referrer-Policy: strict-origin-when-cross-origin`.
- `X-Frame-Options: DENY`.
- `Permissions-Policy` limiting camera, microphone and geolocation.
- `Cross-Origin-Opener-Policy: same-origin`.
- Immutable long-lived caching for `/assets/*`; HTML revalidated.

Code-level security strengths:

- Secrets are runtime-only and never `VITE_`-prefixed.
- Shared validation on client and server.
- Body-size limits, method guards, honeypots, fill-time checks, rate limits, dedupe.
- HMAC tokens and timing-safe comparison for booking management.
- Signed webhook verification.
- No PII in logs.
- No `dangerouslySetInnerHTML` in application content (legal/structured data are static).
- Strict CSP with no inline scripts.

Residual risks:

- In-memory rate limits are per instance, not global; a determined attacker can exceed them across lambdas.
- No WAF, CAPTCHA/Turnstile or shared rate-limit store.
- No CSP reporting endpoint, so violations are invisible.
- No dependency/security scanning in CI.
- DMARC is monitoring-only (`p=none`).
- Cal.com iframe is third-party content inside the page; its cookies/privacy behaviour is not controlled by this code.

### 8.4 SEO

Strengths:

- Per-route titles and descriptions in `PAGE_META`, applied by `useDocumentMeta`.
- Canonical and hreflang alternates updated client-side, including `x-default`.
- Sitemap includes 10 routes × 3 locales with hreflang, using the canonical apex domain.
- `robots.txt` allows crawling and points at the sitemap.
- `Organization` JSON-LD now includes name, description, URL, logo, email, both phones, all three addresses, social profiles and `knowsAbout`.
- 404 is marked `noindex, nofollow` and removes the canonical.
- Semantic headings, descriptive alt text, internal linking.

Weaknesses:

- **Client-only metadata.** Static HTML always ships the homepage title/description/canonical. Crawlers that do not execute JavaScript see the homepage metadata on `/about`, `/sourcing`, etc.
- **Soft 404s.** `/nonexistent-page` returns 200. The SPA fallback makes every unknown URL look valid to a crawler.
- **Canonical host mismatch.** Canonical/sitemap use `afghanfutian.com`, which redirects to `www`. Choose one host and use it everywhere.
- **Placeholder OG image** on an external CDN; social previews are not brand-controlled.
- No page-level structured data for services, breadcrumbs or FAQs.
- No blog/insights, case studies or market pages to earn non-brand search traffic.
- Analytics/Search Console state is unknown; no verification file was found.

### 8.5 Performance

Strengths:

- Static assets with immutable caching.
- Local fonts with preload; no Google Fonts request.
- Responsive `srcset` across five widths; below-fold lazy loading.
- GSAP/Lenis split into separate chunks.
- No large UI framework or state library.
- No analytics scripts.

Risks:

- React + Router + i18next + GSAP + Lenis produce a substantial JS payload for a content site.
- All photography is fetched from a third-party CDN; no self-hosted AVIF/WebP pipeline or art direction beyond URL parameters.
- The preloader and cinematic hero may delay LCP, especially on mobile.
- No re-measured Lighthouse/Core Web Vitals data. The README's "Lighthouse 1.0 / 1.0 / 1.0" claim predates later changes and was not independently confirmed.
- The 404 route still downloads the full app.
- Third-party Cal.com iframe adds network and main-thread cost on `/schedule`.

---

## 9. Testing, verification and current local state

### 9.1 Automated tests

- Runner: Node's built-in test runner.
- Command: `npm test` (scans `src` and `server`).
- Result: **183 passed, 0 failed, 0 cancelled, 0 skipped**, 16 suites, ~272 ms.
- `npm run check` (lint → test → build) passed on the final local tree.
- Lint: six pre-existing warnings in `useSmoothScroll.jsx` and `Footer.jsx`; no errors.
- Build: succeeds; static `dist/` produced.

Coverage areas:

| Area | Tests |
| --- | --- |
| Contact validation and mailto fallback | `src/lib/validation.test.js` |
| Contact API client branches | `src/lib/api.test.js` |
| Scheduling timezone/slot helpers | `src/lib/scheduling.test.js` |
| Secret/server-module leak prevention | `src/lib/schedulingSecrets.test.js` |
| Contact endpoint behaviour | `server/contact.test.js` |
| Availability, booking, manage, CORS, webhook | `server/handlers/*.test.js` |
| Email templates, Resend idempotency, reminders | `server/lib/scheduling*.test.js` |
| Schedule route dispatch | `server/scheduleRouter.test.js` |
| Function count and rewrite ordering | `server/architecture.test.js` |
| Locale routing, dictionaries, localisation | `src/i18n/*.test.js` |

### 9.2 Live probes performed

| Probe | Result |
| --- | --- |
| `https://www.afghanfutian.com/` | 200, SPA shell, full security headers |
| `https://afghanfutian.com/` | 308 → `www` |
| All named routes, `/ps/about`, `/fa/about`, `/services`, `/nonexistent-page` | 200 |
| `GET /api/contact` | 405 |
| `OPTIONS /api/contact` | 204 |
| `POST /api/contact {}` | 400 validation JSON |
| `GET /api/schedule/availability` with apex Origin | 200 with real Cal.com slots |
| Same with `www` Origin | 403 forbidden |
| `GET /api/schedule/manage?token=bad` | 401 |
| Cal.com event page | 200 |
| `sitemap.xml` / `robots.txt` | Reachable, apex URLs, hreflang present |
| DNS MX/SPF/DKIM/DMARC | Hostinger MX, Hostinger SPF, Resend DKIM, DMARC `p=none` |
| `send.afghanfutian.com` | CNAME to `send.forge.rmta.net` |

### 9.3 Local navigation fix (uncommitted)

A navigation breakpoint fix was implemented and verified locally but deliberately **not committed, pushed or deployed**:

- Desktop links and language selector appear at **`lg` (1024px)**.
- Primary CTA appears at **`xl` (1280px)**.
- Secondary "Schedule a Meeting" CTA appears at **`2xl` (1536px)**.
- Hamburger remains below 1024px.
- Rationale: five links + selector + two CTAs need roughly 1,115px; a 1024px viewport offers about 932px of inner width.
- A surface-aware focus-ring token keeps keyboard focus visible on both dark and light headers.

Verified viewports: 1023, 1024, 1100, 1279, 1280, 1440, 1536, 1920 — no overflow, no console errors. Keyboard focus verified at 1024 for skip link, logo, five links and language options.

**Production still uses the committed `2xl` behaviour** for the links, selector and both CTAs. The fix needs review and approval before it becomes part of the product.

### 9.4 Testing gaps

- No component tests (React DOM rendering).
- No end-to-end tests (Playwright/Cypress) for navigation, language switching, form submission or booking.
- No automated accessibility testing (axe) or visual regression.
- No Lighthouse/Core Web Vitals CI budget.
- No live provider integration tests (Resend, Cal.com webhook).
- No cross-browser or real-device matrix recorded.
- No load/abuse testing of rate limits.
- No link checker for outbound social/map links.

---

## 10. Current functionality matrix

| Feature | State | Notes |
| --- | --- | --- |
| Homepage narrative and sections | **VERIFIED** | Complete, responsive, animated. |
| Inner service pages | **VERIFIED** | Complete editorial pages. |
| About page | **VERIFIED** | Company, model, values, team callout. |
| Global Network page | **VERIFIED** | No WebGL globe on main. |
| English locale | **VERIFIED** | Complete. |
| Pashto locale | **VERIFIED structurally** | 813 keys; native review pending. |
| Dari locale | **VERIFIED structurally** | 813 keys; native review pending. |
| RTL layout | **VERIFIED structurally** | Fonts and direction wired; not formally audited. |
| Language switcher + transition | **VERIFIED locally** | Preloader curtain, URL and direction update. |
| Responsive navigation | **VERIFIED live (2xl)** | Local fix improves 1024–1535. |
| Mobile menu | **VERIFIED** | Full-screen overlay. |
| Reduced motion | **CODE-COMPLETE** | Animations resolve to end state. |
| Contact form UI | **CODE-COMPLETE** | Accessible validation and fallbacks. |
| Contact API validation | **VERIFIED** | Live 400 for invalid payload. |
| Contact email delivery | **NOT VERIFIED** | No real send. |
| Resend domain authentication | **NOT VERIFIED / inconsistent** | DKIM present; send subdomain mismatch. |
| Cal.com embed | **VERIFIED partially** | Event 200; bundle configured; no booking tested. |
| Cal.com booking lifecycle | **NOT VERIFIED** | Confirmation, Meet link, reschedule, cancel. |
| Custom scheduling API | **CODE-COMPLETE / dormant** | Live availability works; no UI. |
| Custom scheduling UI | **MISSING** | Not wired. |
| Scheduling manage/confirmed pages | **MISSING** | Routes not registered in `App.jsx`. |
| Webhook | **CODE-COMPLETE** | Signed handler + tests; live delivery untested. |
| Privacy notice | **DRAFT** | Contradicts actual Cal.com embed. |
| Terms | **DRAFT** | Awaiting legal review. |
| 404 | **PARTIAL** | Renders, but HTTP 200. |
| Sitemap/robots | **VERIFIED live** | Apex URLs, hreflang. |
| Per-route static metadata | **MISSING** | Client-side only. |
| OG image | **PLACEHOLDER** | Unsplash URL. |
| Photography | **PLACEHOLDER** | 25 images. |
| Analytics | **MISSING** | Intentional in code, but no measurement. |
| Uptime/error monitoring | **MISSING** | No integration found. |
| Backups/DR | **NOT VERIFIED** | No runbook found. |

---

## 11. Problems, limitations and technical debt

### 11.1 Priority 0 — resolve before calling the site production-ready

1. **Privacy notice contradicts the booking implementation.**
   `src/data/legal.js` states the meeting booker does not load Cal.com code in the browser and does not embed its calendar. The live `/schedule` page embeds `https://cal.com` in an iframe, which loads third-party code and may set cookies. This is a factual and compliance defect. Either rewrite the notice to describe the iframe accurately (including third-party cookies/consent if required) or ship the custom booker the notice was written for.

2. **Resend delivery is unproven and DNS looks inconsistent.**
   The code is solid, but `send.afghanfutian.com` points at `send.forge.rmta.net`, root SPF names only Hostinger, and DMARC is `p=none`. Verify the sending domain in Resend, correct the `send` records and SPF, send real test enquiries to multiple providers, and only then state that the form works.

3. **Legal documents are drafts.**
   The draft banner must remain until a lawyer reviews Privacy and Terms, and the retention period, governing law and registered entity are filled in. The current retention section explicitly says it is undecided.

4. **Hosting licence.**
   Vercel Hobby is not licensed for commercial use. Move to Vercel Pro or an equivalent commercial host, or the deployment is operating outside its terms.

5. **Placeholder brand assets.**
   Twenty-five Unsplash photographs, placeholder alt text and an Unsplash OG image are still shipping. The site openly labels the photography as illustrative, which is honest but not a finished brand experience.

6. **Pashto and Dari copy need native review.**
   Key parity is proven; linguistic quality is not. This is a trust issue for the primary audience.

7. **Soft 404s and client-only metadata.**
   Unknown paths return 200, and non-JS crawlers see the homepage title/description/canonical on every route. This undermines indexing and can create duplicate-content signals.

8. **Canonical host mismatch.**
   Canonical, sitemap, Open Graph and `siteUrl()` use the apex, while the site is served on `www` and the apex redirects. Standardise on one host.

### 11.2 Priority 1 — significant product/engineering debt

9. **Dormant custom scheduler vs live Cal embed.**
   A large, tested subsystem (handlers, tokens, emails, reminders, webhook) is unreachable from the UI, while the page uses Cal.com's iframe. This duplicates booking logic, confuses maintenance, inflates the test surface and creates the legal mismatch above. Choose one path and delete or finish the other.

10. **CORS/allowed-origin mismatch on the scheduling API.**
    Live availability succeeds only with the apex Origin and returns 403 for `www`. Any future wiring of the custom booker will fail on the live host until this is corrected.

11. **README and code have drifted.**
    The README says the desktop header starts at `xl` (HEAD uses `2xl`; the local fix uses `lg`), lists contact/social details as placeholders although they are now real, and says the JSON-LD intentionally omits address/telephone although `index.html` now includes them. Documentation that contradicts the product is a handover risk.

12. **Rate limiting is per-instance.**
    Module-scope maps are honest but insufficient under a real attack. A shared store (Upstash/Redis) or platform WAF is needed if the form becomes a serious lead channel.

13. **No monitoring, alerting or error reporting.**
    There is no Sentry-style client/server error tracking, uptime check, synthetic form/booking monitor or alert route. A broken Resend key or Cal.com change would currently go unnoticed.

14. **No content management.**
    Every word, image and legal edit requires a developer and a deploy. This is the biggest obstacle to ongoing marketing velocity.

15. **No analytics or Search Console evidence.**
    The site cannot currently report traffic, conversion, language split or search performance. The absence of tracking is a deliberate privacy stance, but "no measurement at all" is not a growth strategy.

16. **Performance claims are stale.**
    Lighthouse 1.0 is asserted in the README but not re-measured. The app payload is large and the hero/preloader may hurt LCP on mobile.

17. **No E2E, accessibility or visual regression tests.**
    The strongest risks — form delivery, booking, language switching, RTL, keyboard navigation — are exactly the areas without automated browser coverage.

### 11.3 Priority 2 — polish and operational maturity

18. **Cal.com embed is not localised.**
    Pashto/Dari visitors get an English (or Cal.com-detected) booker inside the iframe. This is documented but still a UX gap.

19. **`CAL_PUBLIC_URL` includes `embed=true`.**
    The external "open directly" link should point at the clean public event page.

20. **Third-party image CDN dependency.**
    Unsplash controls availability, format negotiation, privacy exposure and long-term URLs. Self-hosting is better for performance, privacy and brand control.

21. **Three host configurations.**
    Vercel, Netlify and Cloudflare configs coexist. Delete the unused ones or document a single supported target.

22. **DMARC is monitoring-only.**
    `p=none` does not protect the domain from spoofing. Move to quarantine/reject after authentication is proven.

23. **No CSP reporting.**
    Violations are silent. Add `report-to`/`report-uri` once a collector exists.

24. **No backup/DR runbook.**
    DNS, mailbox, Resend, Cal.com and Vercel ownership/recovery procedures are undocumented.

25. **No content freshness engine.**
    No insights, case studies, product categories or market updates. The site explains method well but gives search engines and repeat visitors little new material.

26. **Basic bot protection.**
    Honeypot, timing and in-memory limits are reasonable for a small site but weak against targeted abuse.

27. **No CRM/lead routing.**
    Enquiries arrive by email only; there is no pipeline, owner, SLA or follow-up automation.

28. **No structured data beyond Organization.**
    Service, BreadcrumbList and genuine FAQ markup are absent.

29. **No formal RTL or screen-reader audit.**
    Direction and fonts are wired, but real-device and assistive-technology testing is unrecorded.

30. **Dependency update policy is undefined.**
    Versions are current but caret-ranged with no Dependabot/Renovate or scheduled upgrade cadence.

---

## 12. Afghan Futian 2.0 — recommended direction

### 12.1 Vision

Turn the site from a **beautiful brochure with a form** into a **trusted, measurable front door to the business**: truthful about how it works, fast and indexable in all three languages, easy for the team to update, connected to a real lead pipeline, and hosted on commercially appropriate infrastructure.

Keep the editorial identity. The design is the strongest asset; 2.0 should refine and operationalise it, not replace it.

### 12.2 Guiding principles

1. **Truth before polish.** Every public claim — privacy, email, booking, photography — must match what the site actually does.
2. **One source of truth per concern.** Keep the centralised content model, but move editorial control to a CMS.
3. **Measure what matters.** Privacy-first analytics tied to enquiries and bookings, not vanity traffic.
4. **Make the happy path observable.** A form submission and a booking should be monitored end to end.
5. **Ship less JavaScript for content.** Prerender pages; reserve client JS for interaction.
6. **Design for the primary audience.** Pashto/Dari quality and RTL experience deserve native review and real-device testing.

### 12.3 Phase 0 — launch hardening (0–2 weeks)

| # | Action | Outcome |
| --- | --- | --- |
| 1 | Choose the canonical host (`www` or apex) and align `COMPANY.website`, canonical tags, sitemap, OG URLs, JSON-LD and redirects. | No canonical/redirect conflict. |
| 2 | Verify/fix the Resend domain: correct `send` records/SPF, confirm DKIM, send real tests to Gmail, Outlook and a corporate inbox, then tighten DMARC. | Proven email delivery and better deliverability. |
| 3 | Make the privacy notice describe the real booking flow, including the Cal.com iframe and any third-party cookies; add consent if required. | Legal accuracy. |
| 4 | Send Privacy and Terms for legal review; fill retention, governing law and entity; remove the draft banner only afterwards. | Compliant legal pages. |
| 5 | Move to Vercel Pro or an equivalent commercial host. | Licence compliance. |
| 6 | Commit/approve the local navigation and focus fix after review; update the README's breakpoint, contact and JSON-LD notes. | Code and docs agree. |
| 7 | Replace the OG image with a designed 1200×630 asset hosted on the domain; verify social previews. | Brand-controlled sharing. |
| 8 | Add uptime, form and booking monitoring plus error tracking; run one real enquiry and one real booking as acceptance tests. | Operational visibility. |
| 9 | Fix soft 404s and static metadata: return a real 404 status and prerender per-route `<title>`, description, canonical and hreflang. | Indexable, truthful URLs. |
| 10 | Decide the scheduler: keep Cal.com iframe (and disclose it) or finish the custom booker and fix CORS. Delete the unused path. | One booking architecture. |

### 12.4 Phase 1 — credibility and conversion (1–2 months)

**Content and trust**

- Replace all 25 placeholder images with self-hosted, art-directed photography; rewrite alt text for the real images.
- Commission native-speaker review and sign-off for Pashto and Dari; fix RTL issues found on real devices.
- Add genuine proof: company story, team, supplier-verification method, quality-control process, packaging/export capability, and **real** case studies or shipment examples only where the business can substantiate them.
- Add a small insights/resources section (how to brief a Chinese supplier, Incoterms basics, QC checkpoints, shipping options) to earn search traffic and demonstrate expertise.
- Add per-page structured data: `Service`, `BreadcrumbList`, and `FAQPage` only for genuine FAQs.
- Generate route-specific OG images at build time.

**Platform**

- Introduce a CMS (Sanity, Contentful, Storyblok or a Git-based editor such as Decap) for pages, services, locations, team, case studies, media and translations.
- Prerender/SSR the public pages. Recommended options:
  - **Lowest-risk:** keep Vite/React Router and add a prerender/SSG step plus static metadata.
  - **Best long-term SEO/perf:** move the marketing surface to Astro or Next.js with React islands, keeping the same design system.
  - **Only if a portal is planned:** add a database/auth layer (Postgres + Auth) for quotes, documents and shipments.
- Add a staging environment and preview deployments with real content review.
- Reduce the app payload: audit GSAP/Lenis usage, lazy-load below-the-fold animation, self-host optimised AVIF/WebP images, and set a performance budget (e.g. LCP < 2.5s on mobile, INP < 200ms, CLS < 0.1).
- Add Lighthouse CI, axe checks and Playwright smoke tests for navigation, language switching, form validation and booking.

**Lead operations**

- Route enquiries into a CRM (HubSpot, Pipedrive, Airtable or Notion) with owner, stage and follow-up.
- Add auto-acknowledgement with a realistic response expectation — only if the team can meet it.
- Add Cloudflare Turnstile or an equivalent challenge, plus a shared rate-limit store.
- Instrument conversion events: form start, submit, success, failure, booking open, booking complete.
- Add privacy-first analytics (Plausible/Umami) and Search Console; define a small dashboard.

**Security and reliability**

- Enforce DMARC after authentication is proven; add SPF/DKIM monitoring.
- Add CSP reporting and review violations.
- Add Dependabot/Renovate, `npm audit` in CI and a secret-rotation schedule.
- Add a runbook for domain, DNS, mailbox, Resend, Cal.com and Vercel ownership, plus backup/export procedures.

### 12.5 Phase 2 — growth platform (3–6 months)

- **Client portal** (only if the business needs it): quote requests, document exchange, shipment milestones, supplier onboarding, role-based access.
- **Product/category catalogue** with search and inquiry-from-product, kept editorially honest.
- **Shipment visibility**: milestone updates or integrations with freight partners, if operationally real.
- **Multilingual content operations**: translation workflow, glossary, in-context review, locale-specific SEO.
- **Marketing automation**: segmented follow-ups, re-engagement, language-aware sequences.
- **Market intelligence content**: country guides, sourcing checklists, case studies, video.
- **Institutionalise measurement**: monthly review of qualified enquiries, booking completion, response time, search visibility and Core Web Vitals.

### 12.6 Architecture recommendation

**Recommended sequence:**

1. **Now:** keep the current React SPA, fix truth/compliance/hosting, add prerendering and monitoring.
2. **2.0:** move the public marketing surface to a prerendered architecture (Astro or Next.js) with a CMS behind it, reusing the existing design tokens, content model and components where possible.
3. **Later:** add application features (portal, catalogue, tracking) only when the business case is clear; do not turn a marketing site into a complex app prematurely.

**Why not a full rewrite now?** The design, copy discipline, validation model, security posture and test suite are strong. A rewrite would discard the best parts and delay the fixes that actually matter.

**Why prerender?** It solves the three structural SEO defects at once — soft 404s, homepage-only static metadata and slow first paint — while keeping the interactive experience.

### 12.7 Content model for 2.0

Suggested CMS schemas:

- **Page** — slug, locale, SEO fields, hero, sections (reusable blocks), status, publish date.
- **Service** — name, summary, capabilities, process, limits, related pages, icon/image.
- **Location** — country, city, address lines, map query, phone, hours (only if confirmed).
- **Case study** — client (with permission), requirement, approach, outcome, images, locale.
- **Insight** — title, excerpt, body, author, date, locale, SEO.
- **Legal document** — jurisdiction, version, effective date, review status, body.
- **Media** — file, alt text (per locale), focal point, credit, rights.
- **Global settings** — company details, social links, contact routing, booking link, analytics IDs.

Add editorial workflow: draft → review → approved → published, with translation status per locale.

### 12.8 Metrics for success

| Metric | Target direction |
| --- | --- |
| Qualified enquiries per month | Establish baseline, then grow |
| Form completion rate | Improve after instrumentation |
| Booking completion rate | Measure drop-off in Cal.com |
| Response time to enquiry | Define and meet an internal SLA |
| Organic impressions/clicks (brand + non-brand) | Grow non-brand |
| Pashto/Dari engagement | Track locale share and bounce |
| Core Web Vitals (mobile) | All "good" |
| Uptime | ≥ 99.9% |
| Spam/abuse rate | Near zero |
| Accessibility | WCAG 2.2 AA audit passed |
| Broken links / console errors | Zero in release checks |

---

## 13. What is genuinely good and should be preserved

It is worth being explicit, because a 2.0 plan can easily destroy the wrong things:

- **The editorial design system.** Tokens, typography, rules, numbering and restraint form a coherent identity.
- **The content discipline.** No invented history, certifications, offices or statistics.
- **The single-source data model.** Company, navigation, pages, services, media, legal and form fields are centralised.
- **The shared validation model.** Client and server cannot disagree about a valid enquiry.
- **The security posture.** Strict CSP, server-only secrets, header hygiene, no PII logs.
- **The accessibility intent.** Error summaries, focus management, reduced motion, semantic structure.
- **The test suite.** 183 tests covering the risky server and i18n behaviour.
- **The honesty in the interface.** Placeholder photography is labelled; legal documents say they are drafts; the booking page says when the calendar is not connected.
- **The trilingual architecture.** URL prefixes, RTL, local fonts and key parity are already solved.

---

## 14. Verification log

| Check | Command / method | Result |
| --- | --- | --- |
| Tests | `npm test` | 183 passed, 0 failed |
| Lint | `npm run lint` | 0 errors, 6 pre-existing warnings |
| Build | `npm run build` | Success, `dist/` ~1.3 MB |
| Full gate | `npm run check` | Passed |
| Git baseline | `git log`, `git status` | `main` at `9f3a761`; 27 commits; 4 modified files uncommitted |
| Live home | `curl -I https://www.afghanfutian.com/` | 200 + full security headers |
| Apex redirect | `curl -I https://afghanfutian.com/` | 308 → `www` |
| Unknown path | `curl` `/nonexistent-page` | 200 (soft 404) |
| Contact method guard | `GET /api/contact` | 405 |
| Contact validation | `POST /api/contact {}` | 400 JSON |
| Contact preflight | `OPTIONS /api/contact` | 204 |
| Schedule availability | `GET /api/schedule/availability` (apex Origin) | 200 with real slots |
| Schedule CORS | Same request (`www` Origin) | 403 |
| Schedule token guard | `GET /api/schedule/manage?token=bad` | 401 |
| Cal.com event | `curl https://cal.com/afghanfutian/meeting` | 200 |
| DNS | DoH MX/TXT/CNAME | Hostinger MX/SPF; Resend DKIM; DMARC `p=none`; `send` → `forge.rmta.net` |
| Sitemap/robots | live fetch | Present, apex URLs, hreflang |
| Local nav fix | manual at 1023–1920px | Verified; uncommitted |

**Not exercised:** real Resend send, real Cal.com booking, real webhook delivery, native-speaker review, lawyer review, Lighthouse/Core Web Vitals, axe/WCAG audit, cross-browser matrix, load testing.

---

## 15. Final assessment

Afghan Futian already has something many small trading companies never achieve: a site that looks credible, explains a complex operating model clearly, works in three languages, treats accessibility and security seriously, and is supported by real tests.

What it lacks is **operational truth and reach**. The public claims about privacy and email must match reality, the booking path must be chosen and proven, the content must move from placeholders to owned assets, the site must be indexable without JavaScript, and the business must be able to update it without an engineer.

If Phase 0 is completed, the current site can credibly serve as the production front door. If Phase 1 follows, Afghan Futian 2.0 becomes not just a better website but a measurable lead and credibility system — which is the outcome that matters.

---

### Appendix A — Environment variables

| Variable | Kind | Required | Purpose |
| --- | --- | --- | --- |
| `VITE_API_BASE_URL` | public, build-time | No | Leave unset with bundled functions. |
| `VITE_CAL_LINK` | public, build-time | For embed | Cal.com event path/URL. |
| `RESEND_API_KEY` | secret, runtime | For email | Contact and scheduling mail. |
| `CONTACT_TO_EMAIL` | secret, runtime | No | Company notification inbox. |
| `CONTACT_FROM_EMAIL` | secret, runtime | No | Verified sender. |
| `CONTACT_ALLOWED_ORIGIN` | secret, runtime | No | Cross-origin CORS only. |
| `CAL_API_KEY` | secret, runtime | For scheduling API | Cal.com API key. |
| `CAL_EVENT_TYPE_ID` | secret, runtime | No | Defaults to `7982708`. |
| `CAL_WEBHOOK_SECRET` | secret, runtime | For webhook | Cal.com signing secret. |
| `SCHEDULE_TOKEN_SECRET` | secret, runtime | For manage links | HMAC signing key. |
| `SCHEDULE_FROM_EMAIL` | secret, runtime | No | Scheduling sender. |
| `SCHEDULE_SEND_ATTENDEE_EMAILS` | secret, runtime | No | Opt-in attendee mail. |
| `CAL_API_VERSION` / `CAL_API_BASE_URL` | secret, runtime | No | Provider overrides. |
| `CRON_SECRET` | secret, runtime | No | Protected reminder/reconciliation endpoint. |

### Appendix B — Key files

| Concern | File |
| --- | --- |
| App shell and routes | `src/App.jsx`, `src/layouts/MainLayout.jsx` |
| Company identity | `src/data/company.js` |
| Navigation and metadata | `src/data/navigation.js` |
| Page copy | `src/data/pages.js`, `src/data/home.js`, `src/data/services.js` |
| Legal drafts | `src/data/legal.js` |
| Imagery | `src/data/media.js` |
| Contact model | `src/data/contact.js`, `src/data/serviceOptions.js` |
| Contact UI | `src/components/ContactForm.jsx`, `src/components/FormField.jsx` |
| Contact API | `api/contact.js` |
| Validation | `src/lib/validation.js` |
| Scheduling client config | `src/data/scheduling.js`, `src/components/ScheduleEmbed.jsx` |
| Scheduling server | `server/lib/schedulingServer.js`, `server/lib/schedulingEmail.js`, `server/lib/schedulingMailer.js` |
| Scheduling handlers | `server/handlers/*.js` |
| Function routing | `api/schedule.js`, `api/webhook.js`, `vercel.json` |
| Design tokens | `src/styles/index.css` |
| i18n | `src/i18n/*`, `src/i18n/locales/*` |
| Metadata hook | `src/hooks/useDocumentMeta.js` |
| Deployment docs | `README.md`, `I18N.md`, `.env.example` |

### Appendix C — Documentation drift to fix

| README claim | Actual |
| --- | --- |
| Desktop header appears at `xl`. | HEAD uses `2xl`; local uncommitted fix uses `lg` for links and `xl`/`2xl` for CTAs. |
| Contact details and social links are placeholders. | `COMPANY` now contains official phones, email, three locations and social URLs. |
| JSON-LD intentionally omits address, telephone and `sameAs`. | `index.html` now includes all three. |
| Scheduling is the Cal.com embed. | True for the UI, but the README also documents a "preserved" custom backend; the UI does not use it. |
| Lighthouse 1.0/1.0/1.0 on every route. | Not re-measured; claim predates later changes. |
| Privacy says Cal.com is not embedded. | The Schedule page embeds `cal.com` in an iframe. |

---

*End of report.*
