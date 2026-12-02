# docs/PROGRESSION.md — Running Changelog

Most recent first.

---

## 2026-12-02 — Duathlon over: Mirsharai featured, new /archive

### What changed
- **Duathlon retired from the front** — `duathlon-2026` is `status: 'previous'`, `registrationOpen: false`. Homepage feature section is now one card (Mirsharai; heading "Next start line ahead.", `.dual-events-single` grid); the duathlon card and its now-unused CSS (`.dual-dua`, `.dual-rbr`, `.dual-badge.open`, `tb-pulse`) are gone. Homepage meta description lists only Mirsharai. Hero scroll link reads "One race on the calendar" (`BrandHero.astro`).
- **Featured event = Mirsharai** — Nav "Events" + "Register" (gated by `isMirRegistrationOpen()`), Footer race links (`#race`, `#route`, `#schedule`, `#get`, `#faq`) and Layout's default JSON-LD now point at `mirsharai-coastal-marathon-2027`.
- **New `/archive` page** — Footer "More" column has an "Archived" link. `/archive` shows past events as a tab row (`archivedEventSlugs` in `event.ts`: duathlon, Chatto Metro); each tab opens `/archive/<slug>`, the event's page as it was live. The duathlon branch and the Chatto Metro full-page branch (the old `status === 'current'` layout — its components were unchanged since it was archived) moved out of `events/[slug].astro` into `archive/[slug].astro`.
- **Duathlon gallery pending** — `galleryPendingSlugs = ['duathlon-2026']` keeps it out of the homepage Track Record and makes `/events/duathlon-2026` redirect to `/archive/duathlon-2026`. When the gallery is ready: add photos/`heroImage` to the entry and remove the slug from `galleryPendingSlugs`.

### Open points
- Archived duathlon page still shows its live "Register Now" buttons (Dua components don't read `registrationOpen`) and countdowns read 000.
- Sitemap (`astro.config.mjs`, not touched) lists `/events/duathlon-2026` (now a redirect) and on Vercel does not list `/archive/<slug>`.

## 2026-10-11 — Duathlon: fee 2,700 BDT, medal + jersey reveals, ambassador

### What changed
- **Entry fee 3,200 → 2,700 BDT** — `events[]` `regFee`, `duaQuickFacts` and the duathlon FAQ answer in `event.ts`; hero, register band, homepage card and JSON-LD price follow from `regFee`.
- **Kit reveals replace the "Coming Soon" tiles** — `DuaEntitlements.astro` renders `duaReveals` (three tiles: medal first-look photo, medal design front & back, pro jersey mockup). The jersey and medal entitlement rows lost their `soon` flag and got real copy.
- **New Ambassador section** — `DuaAmbassador.astro` (`duaAmbassadors`: Nasrin Akter Shimu) sits before Pacers; Pacers is now section 09 and FAQ 10.
- **Images** — four supplied files in `public/assets/events/duathlon-2026/` renamed. Website crops were cut from the reveal posters with the poster headline text removed: `medal-first-look.jpg`, `jersey.jpg`, `ambassador-nasrin.jpg`; `medal-design.jpg` is the supplied design sheet as-is. Full posters kept as `poster-medal-reveal.jpg`, `poster-jersey-reveal.jpg`, `poster-ambassador-nasrin.jpg` (not referenced by the site).
- Not used as-is: the ambassador poster's logo still says "13 NOV", so only the portrait crop is shown.
- **Duathlon bootcamp archived** — new `bootcamp-duathlon-2026` entry (`eventType: 'program'`, `status: 'previous'`, 9 October 2026, CRB) renders through the generic `[slug].astro` template and appears first in the homepage Track Record cards. Nine supplied images renamed descriptively in `public/assets/events/bootcamp-duathlon-2026/` (poster converted PNG → JPG).
- **SEO** — bootcamp page has its own share image (`public/og/bootcamp-duathlon-2026.jpg`, via new `EventEntry.ogImage`) and its own structured data. All generic event pages now emit an `Event`/`SportsEvent` JSON-LD built from their `events[]` entry; before, they inherited Layout's default, which describes the duathlon. Duathlon page title and meta description now carry distances, date, venue, fee and slots (built from `event.ts`).
- **Covers (all archive pages)** — photo covers are taller (`.ev-page-hero--img`, `clamp(480px,41vw,600px)`) and each event sets `EventEntry.heroPosition` (CSS `object-position`) so faces sit between the nav and the title. Before, most covers showed sky/trees/arch tops with the people cropped or hidden under the heading. Positions were set for all seven photo covers.
- **Galleries (all archive pages)** — the fixed 4:3 mosaic grid is replaced by a CSS-columns masonry: every photo is shown whole at its own shape. Every gallery had upright photos being cropped to landscape tiles (heads cut off), and the mosaic also left empty cells.
- **Unused duathlon posters deleted** (client approved): `poster.jpg`, `poster-diagonal.jpg` (both said 13 Nov) and the three full reveal posters. The "Full posters kept" note above no longer applies.

---

## 2026-10-03 — Mirsharai Coastal Marathon 2027 page, share images, assets regrouped

### What changed
- **New event page** — `/events/mirsharai-coastal-marathon-2027` (branch in `[slug].astro`, `isMirsharai`). Same section order and `cmhm-*` styling as the old Chatto Metro full page: Hero → QuickFacts → Categories → Schedule → Course → What You Get → Team → Partners → FAQ → RegisterBand, 4 wheel dividers, `ScrollRoute` + `WheelSpin`. Components live in `src/components/mirsharai/` (`Mir*`), content in new `mir*` exports in `event.ts` (mirrors the duathlon `dua*` pattern). The original Chatto Metro components are untouched.
- **Registration gate** — registration opens 10 October 2026. `isMirRegistrationOpen()` compares render time to `mirMeta.registrationOpensISO`; before that every Register CTA renders as a disabled "Registration opens 10 October 2026". On Vercel (server output) it flips by itself; a static build bakes the state at build time.
- **Homepage** — `DualEventFeature.astro` is two cards again (duathlon + Mirsharai, gold `dual-cmhm` variant). "Also on the calendar" strip removed along with its `.dual-more` CSS.
- **Share images (the "no image when sharing" bug)** — `og:image`/`twitter:image` were relative (`/og-image.jpg`), which crawlers ignore, and the file itself was the stale Chatto Metro card. `Layout.astro` now takes an `image` prop and emits an absolute URL. New 1200×630 images in `public/og/`: `triathlon-bangladesh.jpg` (default, org logo), `duathlon-2026.jpg`, `mirsharai-coastal-marathon-2027.jpg`. The duathlon card is typographic because both duathlon posters still say "13 NOV".
- **Mirsharai SEO** — own title/description, canonical, share image, `SportsEvent` JSON-LD (three offers, `validFrom` = registration opening, YPSA as sponsor), breadcrumb.
- **Assets regrouped** — `public/assets/` root now holds only folders: `events/`, `team/` (all `team-*` photos), `logos/` (org shields). Chatto Metro jerseys, medals and sponsor logos moved into `events/chatto-metro-2026/`. All paths in `event.ts` and components updated.
- **`ScrollRoute.tsx`** — optional `pins` prop (defaults to the Chatto Metro pins).

### Sources and open points
- Content came from the organiser's event copy plus the sponsorship deck ("Mirsharai Coastal Marathon 2026.pdf/.pptx"): slots, timeline, prize money, on-course support, crew and media partners are from the deck. Prize pools shown are the cash totals (deck totals include crests). Budget pages were not used.
- No cut-off times, jersey or medal artwork, or real route map were supplied — the course map is a schematic and the page has no medal carousel or pacers.
- Spelling follows the logo, poster and registration URL: "Mirsharai".

### Follow-up (2026-10-05)
- **Duathlon date fixed** — `DuaHero.astro` and `DuaRegisterBand.astro` hardcoded "13 NOV 2026"; both now read `duaMeta.dateShort` ("6 NOV 2026").
- **Cancelled events removed** — `chatto-metro-relay-2026` and `moheshkhali-ultra-2026` are not happening: `events[]` entries, `docs/CONTENT.md` sections and their asset folders deleted. Old URLs redirect to `/`.
- **`public/og-image.jpg` deleted** (old Chatto Metro share card, unreferenced).
- **Review follow-ups** — course map now says the line is the outbound leg and runners return the same way (kicker + turn badge). `retiredEventSlugs` in `event.ts` keeps the two cancelled slugs in `getStaticPaths`, so static builds emit redirect pages to `/` instead of 404 (server output already redirected).
- **Sitemap fix (approved)** — on Vercel (`output: 'server'`) the sitemap listed only `/`, `/join`, `/team`, `/terms`; `astro.config.mjs` now feeds every `events[]` slug to the sitemap integration via `customPages`.
---

## 2026-09-12 — Chatto Metro archived, duathlon slots to 150, Nasif off the team

### What changed
- **Chatto Metro Half Marathon 2026 archived** — `events[]` entry flipped `status: 'current'` → `'previous'` in `event.ts`. 22 event-day photos (start line, on-course, finish, medal/prize ceremony) organised into `public/assets/events/chatto-metro-2026/` with descriptive filenames (`hero.jpg`, `mass-start.jpg`, `prize-giving.jpg`, etc.), wired up as `heroImage` + a 21-photo `gallery`. Renders at `/events/chatto-metro` via the same generic `[slug].astro` archive template used by Kutubdia/Moheshkhali — no new template code. `note` field credits Chattogram City Corporation and CDA Chairman Belayet Hossain as Chief Guest, sourced from what the photos show (no separate results doc existed).
- **Closed the loop flagged in the 2026-08-24 entry below** — `Footer.astro`'s "Race" links switched from `getCurrentEvent()` (now returns `undefined`, would've silently dropped the whole section) to `getEventBySlug('duathlon-2026')`, mirroring `Nav.astro`. `Layout.astro`'s default SportsEvent JSON-LD switched from the static `event` object (still describing Chatto Metro as upcoming/scheduled) to build from `getEventBySlug('duathlon-2026')` instead, so pages that don't pass their own `eventJsonLd` no longer emit stale structured data for a race that already happened.
- **Duathlon slots 250 → 150** — `duaQuickFacts`, the duathlon FAQ answer, `DuaHero.astro`, `DuaRegisterBand.astro`, and `DualEventFeature.astro` all updated together (no single source of truth for this one — it was hardcoded in four places).
- **`orgTeam[]`** — removed Nasiful Alam (Social Media Manager) at his own request. Photo asset (`team-nasif.jpeg`) left on disk, unreferenced.
- **Known pre-existing bug, not touched**: `DuaHero.astro` hardcodes "13 NOV 2026" in the meta row while every other date reference on the page correctly derives "6 NOV 2026" from `duaMeta`/`dua.dateDisplay`. Flagged, out of scope for this change.

---

## 2026-07-09 — Chattogram Duathlon 2026 decorated page + homepage dual-event merge

### What changed
- **New duathlon page** — `/events/duathlon-2026` now renders a full decorated page (branch in `[slug].astro`, `isDuathlon`) instead of the generic info template: Hero, Quick Facts, Distances, Categories, Prize Pool, What You Get, Race-Day Facilities, Schedule, Rules & Standards, Pacers, FAQ, Register band, Footer. Chartreuse `#C6F53F` skin scoped under `.dua-page`, chainring motif (`Chainring.astro`, `GearDivider.astro`, `ChainringCountdown.tsx`, `ChainringSpin.tsx`) replaces the ship's wheel on this page only. `ComingSoon.astro` reserves layout for five not-yet-final items (prize amounts, medal/jersey images, full race-day timeline, pacers). New `dua*`-prefixed content exports added to `event.ts`.
- **Homepage dual-event merge** — `BrandHero.astro` rewritten as a 2-column `tb-hero` (mission text + wide shield logo, no more countdown/event card). `TwoRegisterCTAs.astro` and `UpcomingEventsList.astro` deleted, replaced by `DualEventFeature.astro`: duathlon card (chartreuse, registration open) + Chatto Metro card (gold, rescheduled/closed) + "Also on the calendar" strip. Homepage wheel dividers dropped from 3 to 2.
- **Fonts** — added `@fontsource/noto-sans-bengali` for the duathlon page's Bengali strings.
- **Favicon regenerated from the org shield** — `favicon.ico`/`favicon-16.png`/`favicon-32.png`/`apple-touch-icon.png` rebuilt from `triathlon-bd-shield-white.png` (badges-only crop, square-padded), replacing the old Chatto-Metro-specific `logo-nobg.png` source. Same logo now used everywhere: Nav, BrandHero, Footer, OrgAbout, DuaFooter, favicon.
- **`design_handoff_duathlon/`** (Fable prototype bundle used as the build reference) added to `.gitignore` — never shipped.

### Fixes from first-pass review
- Removed a blanket `.dua-page a{color:var(--chart)}` rule that out-specificity'd button color rules and made "Register Now"/"Facebook Event" button text invisible (chartreuse-on-chartreuse). Every link already had its own explicit color, so the blanket rule was just deleted.
- Added the missing `.tb-section`/`.tb-shead` CSS (never ported from the prototype) — this was the actual cause of the homepage "Upcoming Events" header rendering unstyled AND the dual-event cards stretching full-bleed edge-to-edge with no page padding.
- Tightened `.tb-hero-grid` gap/max-width so hero text and logo read as one centered group instead of two edges of a wide row.
- Both `DualEventFeature` cards now show full venue strings ("Bakolia Stadium, Noman College Road, Chattogram" / "Karnaphuli Riverside, Chattogram") instead of short names.
- Removed the Bengali tagline line from the duathlon hero per client feedback.

### Build
- 14 pages built · zero errors · sitemap regenerated

---

## 2026-07-08 — Chatto Metro reschedule, favicon swap, Facebook links, duathlon facts confirmed

### What changed
- **`src/data/event.ts`** — Chatto Metro rescheduled 10 Jul → 21 Aug 2026 (bad weather); added `event.registrationOpen = false` and `event.previousDate` for the reschedule record. Added `registrationOpen?`, `facebookEvent?`, `regFee?` to `EventEntry`. `duathlon-2026` filled with confirmed facts: tagline "Run. Ride. Run. Conquer Chattogram." (client-confirmed exception to "Bike not Ride" — see DECISIONS.md), Bakolia Stadium venue, register subdomain URL, Facebook event link, ৳3,500 fee. Added `org.socials.facebook`.
- **Registration-closed state** — Hero, RegisterBand, Categories, Nav, TwoRegisterCTAs, and `[slug].astro` all now gate their Register CTA on `registrationOpen`, rendering a disabled "Registration Closed" pill (new `.cmhm-btn-closed` style in `global.css`) instead of an active link.
- **`src/layouts/Layout.astro`** — default JSON-LD `eventStatus` → `EventRescheduled` with `previousStartDate`; gained optional `eventJsonLd`/`breadcrumbName` props so per-event pages can supply their own SportsEvent schema without touching the default.
- **`src/pages/events/[slug].astro`** — builds a duathlon-specific JSON-LD SportsEvent (startDate, venue, offers, register URL) and passes it to `Layout`.
- **Favicon** — swapped from the Chatto-Metro "চ" mark to the Triathlon Bangladesh shield (`triathlon-bd-shield-white.png` composited on `#08140E`), regenerated `favicon.ico`/`favicon-16.png`/`favicon-32.png`/`apple-touch-icon.png`.
- **`Footer.astro`** — added Facebook link (org page) to the Contact column.
- **`docs/DECISIONS.md`** — recorded the duathlon-tagline exception and the Chatto Metro reschedule/closure as locked decisions; resolved the old "Duathlon 2026 TODO" open item.

### Build
- 14 pages built · zero errors · sitemap index created

---

## 2026-06-06 — Center align text in mobile CTA buttons & fix mobile frosted navbar

### What changed
- **`src/styles/global.css`** —
  - Added `justify-content: center;` to `.two-cta-primary` and `.two-cta-secondary` rules in both base and responsive media query blocks. Since these buttons inherit `display: inline-flex` from `.cmhm-btn`, this ensures their texts and arrow spans are center-aligned when the buttons stretch to 100% width on mobile views.
  - Removed the solid background (`var(--bg-base)`) override and gold border override on mobile viewports under 900px for `.cmhm-nav`, allowing it to correctly inherit the desktop's frosted-glass design (`background: rgba(255,255,255,0.07)` and `backdrop-filter: blur(14px)`).
  - Adjusted the mobile navigation drawer menu `.cmhm-navlinks` top inset from `64px` to `70px` to match the actual height of the navbar (14px top/bottom padding + 42px brand logo height), preventing visual overlapping/bleeding under the semi-transparent frosted-glass navbar.

### Build
- 13 pages built · zero errors · sitemap index created

---

## 2026-06-04 — 8 events seeded; asset folderization; copy + nav + JSON-LD fixes; frosted-glass nav proposal

### What changed
- **`src/data/event.ts`** — added `eventType?: 'race' | 'program'` to `EventEntry` interface. Replaced 4-entry `events[]` with 9-entry array:
  - Current: `chatto-metro` (location refined to full street address)
  - Upcoming: `chatto-metro-relay-2026`, `moheshkhali-ultra-2026`, `duathlon-2026` (real date/data), `kutubdia-2027`
  - Previous: `kutubdia-2026`, `moheshkhali-2025`, `bootcamp-kutubdia-2026` (program), `bootcamp-swimming-2026` (program)
  - Old placeholder slugs `kutubdia-hm-2026` and `moheshkhali-hm-2025` replaced with canonical slugs from DATA SPEC.
  - `org.tagline` changed from `"Swim · Ride · Run"` → `"Swim · Bike · Run"`.
- **`src/components/OrgAbout.astro`** — alt text: "Swim · Ride · Run" → "Swim · Bike · Run".
- **`src/components/Nav.astro`** — brand logo swapped from `cmhm-logo-for-dark.png` → `triathlon-bd-shield-white.png` (Triathlon Bangladesh org mark).
- **`src/styles/global.css`** — navbar frosted-glass proposal: `rgba(8,20,14,.6)` → `rgba(255,255,255,0.07)` + `backdrop-filter:blur(14px)`. `@media (prefers-reduced-transparency: reduce)` fallback to solid `var(--bg-base)`. Mobile stays solid `var(--bg-base)` (unchanged).
- **`src/layouts/Layout.astro`** — JSON-LD `streetAddress`: "Bastuhara, Khetchar" → "Bastuhara, Khetchar, Karnaphuli Bank Road".
- **`public/assets/events/`** — 8 per-event subfolders created (empty, ready for image assignment).
- **`docs/CONTENT.md`** — tagline + 8 new events appended.
- **`docs/DECISIONS.md`** — 5 new locked decisions appended.

### Asset inventory (ambiguous — human assignment required)
All 50+ loose Facebook/WhatsApp/numbered images in `public/assets/` could not be confidently classified without visual inspection. Files left in place:
- `517959411_...`, `526487671_...`, `547xxx_...` (7 files), `548xxx_...` (1 file), `549xxx_...` (1 file)
- `615276172_...`, `616xxx_...` (3 files), `617xxx_...` (5 files), `618xxx_...` (3 files), `619xxx_...` (4 files), `621xxx_...`, `622xxx_...` (2 files), `623364294_...`, `674601241_...`
- `WhatsApp Image 2026-06-01 at 1.09.43 PM.jpeg`
- `WhatsApp Image 2026-06-03 at ...` (14 files)
**Action required:** View each image and move to the appropriate `public/assets/events/<slug>/` subfolder with a clean name (e.g., `poster.jpg`, `gallery-1.jpg`, `medal-finisher.jpg`).

### Null fields (human to fill in later)
- `chatto-metro-relay-2026`: `registerUrl` = '' (not yet open)
- `moheshkhali-ultra-2026`: `registerUrl` = '' · eligibility criteria = TBC
- `duathlon-2026`: `tagline` = '' · `registerUrl` = ''
- `kutubdia-2027`: `registerUrl` = ''
- All new events: `heroImage` = null (no classified images yet)

### Build
- 13 pages built · 16.26 s · zero errors · sitemap regenerated
- Routes: `/` `/events/chatto-metro` `/events/chatto-metro-relay-2026` `/events/moheshkhali-ultra-2026` `/events/duathlon-2026` `/events/kutubdia-2027` `/events/kutubdia-2026` `/events/moheshkhali-2025` `/events/bootcamp-kutubdia-2026` `/events/bootcamp-swimming-2026` `/team` `/terms` `/join`

---

## 2026-05-31 — Brand-first multi-page restructure

### What changed
- **Site structure** — single-page (`/`) exploded into brand-hub homepage + per-event detail pages + 3 static pages.
- **Homepage** (`src/pages/index.astro`) — rewritten as brand hub: `BrandHero → TwoRegisterCTAs → [WheelDivider UPCOMING] → UpcomingEventsList → [WheelDivider TRACK RECORD] → PreviousEventsList → [WheelDivider THE MISSION] → OrgAbout → Footer`. 3 wheel dividers (within 4-max rule). ScrollRoute removed from homepage (race-specific; lives on event detail page only).
- **Event detail page** (`src/pages/events/[slug].astro`) — dynamic route generated for all events. For the current event (chatto-metro), renders the full original experience: `Nav → Hero → QuickFacts → [WheelDivider THE DISTANCES] → Categories → Schedule → [WheelDivider THE COURSE] → TheCourse → Entitlements → [WheelDivider THE CREW] → Team → PartnersSlideshow → FAQ → [WheelDivider REGISTER] → RegisterBand → Footer`. For previous/upcoming events (limited data), renders a simple info page.
- **`src/data/event.ts`** — appended multi-event structure. Existing named exports (event, categories, schedule, etc.) unchanged for backward compat. Added: `org`, `Partner` interface, `EventEntry` interface, `events[]` array (4 entries: chatto-metro current, duathlon-2026 upcoming placeholder, kutubdia-hm-2026 previous, moheshkhali-hm-2025 previous), `chattoMetroPartners[]`, helper functions `getCurrentEvent()`, `getUpcomingEvents()`, `getPreviousEvents()`, `getEventBySlug()`.
- **Nav** (`src/components/Nav.astro`) — replaced anchor links (Race, Route, Schedule, Team, About) with page-level links: Home (`/`) · Events (`/events/{slug}`) · Our Team (`/team`) · Join Our Team (`/join`) · Terms (`/terms`) · Register (external, unchanged). Brand link changed from `#top` to `/`.

### New files created
| File | Purpose |
|---|---|
| `src/pages/events/[slug].astro` | Dynamic event detail route |
| `src/pages/team.astro` | Public team page (org-level, not "admin panel") |
| `src/pages/terms.astro` | Draft T&C — CLIENT REVIEW markers inline |
| `src/pages/join.astro` | Static join-the-crew page, no form |
| `src/components/BrandHero.astro` | Brand-level hero with org identity + current event card + countdown |
| `src/components/TwoRegisterCTAs.astro` | Primary (external register) + Secondary (event detail page) CTA pair |
| `src/components/UpcomingEventsList.astro` | Card grid for upcoming events from `events[]` |
| `src/components/PreviousEventsList.astro` | Card grid for previous events from `events[]` |
| `src/components/OrgAbout.astro` | Brand-level org intro (mission + pillars); replaces About.astro on homepage |
| `src/components/PartnersSlideshow.astro` | Per-event partners slideshow with prev/next + pause; prefers-reduced-motion honored |

### Orphaned components (NOT deleted — awaiting approval)
- `src/components/PreviousEvents.astro` — superseded by `PreviousEventsList.astro` on homepage; still used on event detail page implicitly (no, it's not — report only)
- `src/components/About.astro` — superseded by `OrgAbout.astro`
- `src/components/Sponsors.astro` — superseded by `PartnersSlideshow.astro` on event detail page

### Build
- 8 pages built · 4.21s · zero errors · sitemap regenerated with all new routes
- Routes: `/` `/events/chatto-metro` `/events/duathlon-2026` `/events/kutubdia-hm-2026` `/events/moheshkhali-hm-2025` `/team` `/terms` `/join`

### Open items (client must provide)
- ⚠️ `terms.astro` — all sections marked `<!-- CLIENT REVIEW: ... -->` must be reviewed and approved before publishing. Refund percentage and exact jurisdiction are placeholders.
- ⚠️ `join.astro` — roles list is a placeholder derived from standard endurance event roles. Must be confirmed with race director and added to `event.ts` as `rolesAvailable[]`.
- ⚠️ `duathlon-2026` event entry — date, venue, tagline all `// TODO`. Confirm with race director.
- ⚠️ Action photos for event cards — `ev-card-img-placeholder` gradient shown where no `heroImage` is available.
- ⚠️ Flag-off time 05:00 — still unconfirmed (see prior entries).

---

## 2026-05-31 — Logo & favicon refresh

- **Nav logo** — `src/components/Nav.astro`: swapped from `logo_transparent.png` → `cmhm-logo-for-dark.png` (user-supplied variant optimised for dark backgrounds); sized `height:42px / width:auto / max-width:180px`
- **Background removal** — processed `Chatto Metro Half Marathon_Logo.png` via Sharp raw-pixel pass (threshold R/G/B > 230 → alpha 0); output saved as `public/logo-nobg.png`
- **Favicon set regenerated** — all 4 icons rebuilt from bg-removed logo: `favicon-16.png`, `favicon-32.png`, `apple-touch-icon.png` (180×180), `favicon.ico` (proper multi-size ICO via `png-to-ico`)
- **Dependency added** — `png-to-ico` (devDependency) for proper `.ico` generation (previous `.ico` was PNG-in-disguise)

---

## 2026-05-29 — Conditional Vercel deployment & SSR adapter config

- **Conditional Vercel configuration** — `astro.config.mjs`: configured Astro to conditionally use `adapter: vercel(...)` and `output: 'server'` when the `VERCEL` environment variable is detected. Otherwise, it defaults to `output: 'static'` without forcing SSR or requiring Vercel runtime.
- **Fixed package dependencies** — restored the correct matching Astro 5.x dependency set that was broken during forced audits, ensuring the local dev server and static builds function seamlessly.

---

## 2026-05-28 — Mobile QA fixes, content integrity restore, SEO pass

### Content integrity (A — done first)
- **Removed 3 invented people** from `src/data/event.ts` that escaped prior review passes:
  - Shaila Kabir (Influencer) — removed from `team` array
  - Zinnia Mahjabin (21 KM Pacer) — removed
  - Sumaiya Hasan (10 KM Pacer) — removed
  - `pacers` array now empty; pacer names to be added once provided by race director
- `src/components/Team.astro` — pacers section guarded with `{pacers.length > 0 && (...)}` — no "Pacers on course" heading rendered when array is empty
- `docs/CONTENT.md` — truth-up: Shaila Kabir row removed from team table; pacers table replaced with "no confirmed pacers" note

### Mobile bugs fixed (B — 6 issues from Android Chrome real-device QA)
- **Bug #1 (Nav)** — `src/styles/global.css`: mobile nav drawer changed from `transform:translateY(-110%)` (incomplete hide) to `display:none`/`display:flex`. Nav bar background changed to solid `var(--bg-base)` below 900px. Closed menu fully removed from hit-testing.
- **Bug #2 (Prose)** — `src/styles/global.css`: `.about-mission`, `.route-support`, `.cat-blurb` capped at `1rem` / `1.55` line-height under 640px.
- **Bug #3 (Route map labels)** — `src/components/TheCourse.astro`: added `.course-mobile-legend` div (numbered 1/2/3 markers) below the map. `src/styles/global.css`: SVG `.cmhm-pinlabel` / `.cmhm-pinsub` hidden on mobile; `.hr-badge` START/TURN overlays hidden; `rcp-card` gets `min-height:240px`; legend shown. Desktop layout unchanged.
- **Bug #4 (CountUp stuck at 0)** — `src/islands/CountUp.tsx`: IntersectionObserver threshold changed from `0.4` to `{ threshold: 0, rootMargin: '0px 0px -10% 0px' }` so counters fire on first entry into viewport.
- **Bug #5 (MedalCarousel buttons)** — `src/islands/MedalCarousel.tsx`: added `type="button"` to prev/next nav buttons to prevent accidental form submission behavior.
- **Bug #6 (Countdown ring gap)** — `src/islands/CountdownRing.tsx`: ShipWheel inner radius reduced from `size/2 - 6` to `size/2 - 10` (r=34 for size=88), giving ~20px breathing room to progress ring inner edge. Knob spokes now stay within SVG viewBox.

### SEO additions (C — no visible copy changed)
- **Meta description** — `src/layouts/Layout.astro`: rewritten with target keywords (half marathon, Chittagong, Chattogram, Karnaphuli, 21.1K, 10K, 5K, registration) — 158 chars.
- **JSON-LD** — 3 blocks added to `<head>`: `SportsEvent` (name, startDate, endDate, location with GeoCoordinates, organizer, offers, sport, image), `Organization` (name, url, logo, contactPoint), `BreadcrumbList`.
- **Geo + locale meta** — added `geo.region`, `geo.placename`, `geo.position`, `ICBM`, `content-language` meta tags.
- **SR-only keywords** — `src/components/Categories.astro`: SR-only span after H2 "Half Marathon, 10K, and 5K races in Chattogram". `src/components/About.astro`: SR-only paragraph "Triathlon Bangladesh organises endurance events — marathons, triathlons, open-water swims — across Chattogram and coastal Bangladesh." `src/styles/global.css`: `.sr-only` utility class added.

### Deferred (unchanged)
- Production DNS cutover
- Action photos from race day
- Total Active Sports vector logo — logo pending
- Pacer names — to be added to event.ts once provided by race director (do NOT invent)
- `astro:assets` migration (post-launch)

---

## 2026-05-28 — Pre-deploy pass: OG image, favicons, security headers, robots.txt

**Files created:**
- `public/og-image.jpg` — 1200×630 JPG OG image (105 KB), produced externally
- `public/favicon.ico`, `public/favicon-32.png`, `public/favicon-16.png`, `public/apple-touch-icon.png` — full favicon set, produced externally
- `public/logo_transparent.png` — chromakey-cleaned transparent brand logo for nav
- `vercel.json` — standard static-site security headers: CSP, HSTS, X-Content-Type-Options, Referrer-Policy, Permissions-Policy
- `public/robots.txt` — updated: added `Sitemap: https://triathlonbangladesh.com/sitemap-index.xml`

**Files edited:**
- `src/layouts/Layout.astro` — OG image → `/og-image.jpg` with width/height/type; Twitter image → `/og-image.jpg`; favicon set expanded to 4 tags (ico, 32px, 16px, apple-touch-icon); `og:image:type` added
- `src/components/Nav.astro` — brand logo src changed from `/cmhm-logo.png` → `/logo_transparent.png`

**Files deleted:**
- `public/cmhm-logo.png` — replaced by dedicated favicon set + transparent nav logo

**Build:** 1 page · 37 modules · 4.31 s · zero errors · sitemap generated

**DEFERRED — post-launch:**
- P1-P2: `astro:assets` migration — move all `/public/assets/` images to `src/assets/`, replace raw `<img>` with Astro `<Image />` for WebP conversion + responsive srcset. Estimated 2–4 hr effort. Current optimized JPGs + Vercel Edge CDN are accepted as launch-adequate.

---

## 2026-05-27 — Audit Fixes (autoplan review)

**P0 fixed:**
- `src/pages/index.astro` — added `<main>` landmark wrapping all sections between Nav and Footer
- `src/components/Footer.astro` — removed Legal column with placeholder `href="#"` links (Terms/Privacy/Refund)

**P1 fixed:**
- `src/data/event.ts` — added `medals` export (Medal interface + 3 medal objects); added `ROUTE_PATH`, `routePinXY` exports; added `Medal` interface
- `src/islands/MedalCarousel.tsx` — removed hardcoded `slides`; now imports `medals` from event.ts; added `prefers-reduced-motion` check; added `onFocus`/`onBlur` pause; added visible pause/play button for keyboard users (WCAG 2.2.2)
- `src/islands/CountdownRing.tsx` — added `prefers-reduced-motion` check; skips `setInterval` when reduced motion active
- `src/components/Hero.astro`, `RegisterBand.astro`, `ScrollRoute.tsx` — hardcoded `"05:00"` / `"05:00 BST"` replaced with `categories[0].flagOff` / `event.flagOffDisplay`

**P2 fixed:**
- `src/layouts/Layout.astro` — body class uses `bg-bg-base text-text-base` (token aliases); added canonical link; fixed `og:url` to use `Astro.site`; added Twitter card meta; added `og:locale`
- `src/components/Hero.astro` — removed dead `ROUTE_PATH`, `pinXY`, `pins` local variables (were never rendered); `client:load` → `client:idle` on CountdownRing
- `src/components/TheCourse.astro` — imports `ROUTE_PATH` and `routePinXY` from event.ts
- `src/islands/CountUp.tsx` — added `prefers-reduced-motion` check; snaps to final value when active
- `src/islands/ScrollRoute.tsx` — removed `willChange: 'contents'` from wrapper div
- `src/components/Nav.astro` — focus moved to first menu item on open; focus returned to toggle on close
- `src/styles/global.css` — `--text-dim` lightened to `#8BA69A` (≥4.5:1 contrast); font imports narrowed to latin+latin-ext only (removed Cyrillic, Greek, Vietnamese subsets); removed `background-attachment: fixed`; removed dead `.cmhm-meta` grid CSS; removed dead `.route-pins` CSS; footer grid column count corrected to 3 columns; added `.medal-cx-pause` button style
- `public/assets/` — deleted orphaned `route-render.jpg`, `hero-seafront.jpg`, `triathlon-bd-mark.png`, duplicate `cmhm-logo.png`

**P3 fixed:**
- All external links — `rel="noreferrer"` → `rel="noopener noreferrer"`
- `src/components/Team.astro` — alt text includes role (`"Race Director — Md. Abdul Matin"`)
- `docs/CLAUDE.md` — islands table updated: CountdownRing now `client:idle`; CountUp added

**Still needs manual work (can't fix programmatically):**
- `public/cmhm-logo.png` (1.1 MB PNG) — needs optimized OG image (1200×630 JPG/WebP) and proper favicon set
- `astro:assets` migration — images still in `public/assets/` as static files, not going through Astro image pipeline

---

## 2026-05-27 — Conventions + Docs + Visual Revision Pass

**Files created:**
- `AGENTS.md` — tool-agnostic working contract for all coding agents
- `docs/CLAUDE.md` — Claude Code entry point (commands, file map, islands table)
- `docs/DECISIONS.md` — locked decisions: stack, structure, motions, palette, content rules, open items
- `docs/CONTENT.md` — human-readable mirror of `event.ts` content
- `docs/DESIGN_BRIEF.md` — design direction, palette, typography, signature motions, accessibility
- `docs/PROGRESSION.md` — this changelog
- `src/islands/WheelSpin.tsx` — scroll-based rAF-throttled wheel rotation island

**Files edited:**
- `src/components/Hero.astro` — recomposed for balance (Option B, no meta grid): reduced title size, increased spacing, added slim single-line meta under CTAs
- `src/components/TheCourse.astro` — replaced static JPG+overlay with animated inline SVG route map; pins positioned via `getPointAtLength`; JPG retained as `prefers-reduced-motion` + no-JS fallback via `<noscript>`
- `src/pages/index.astro` — added `<WheelSpin client:idle />`
- `src/styles/global.css` — adjusted hero title size + CTA spacing; added `.cmhm-meta-line`; added `.route-svg-wrap` + `.route-img-fallback` + reduced-motion swap; removed orphaned `.route-overlay` rules

**Confirmed unchanged:** `src/data/event.ts`, `src/layouts/Layout.astro`, `astro.config.mjs`

**Open items:**
- ⚠️ Flag-off time: `event.ts` says `05:00` — confirm 05:00 vs 05:30 with race director before publishing
- ⚠️ Total Active Sports logo — not yet available
- ⚠️ Action photography — no race-day photos yet

---

## 2026-05 (approx.) — Review Fixes

- Reduced wheel dividers to 4 (scarcity principle; motif kept special)
- Single countdown ring (removed duplicate instance)
- Route section consolidated: ScrollRoute edge overlay + TheCourse map kept as separate intentional elements
- ScrollRoute rAF-throttled for 60fps performance
- Build scaffolding and unused components stripped

---

## 2026-05 (approx.) — Astro Rebuild

- Ported initial Claude design draft to clean Astro 5 + Tailwind 3 + TypeScript
- Islands-only JS pattern established (CountdownRing, ScrollRoute, MedalCarousel)
- All content moved to `src/data/event.ts` (single source of truth)
- Fontsource self-hosted fonts adopted (Oswald + Inter)
- Sitemap + SEO meta added via Layout.astro

---

## 2026-04/05 (approx.) — Initial Design Draft

- Visual design established: dark + premium port-city identity
- Brand palette locked (forest-green / gold, swim/ride/run distance accents)
- Typography: Oswald display + Inter body
- Section structure defined
- Two signature motions conceived: ScrollRoute edge + rotating ship's-wheel dividers

## Mobile bugfix + SEO indexation
**2026-06-28 — CSP unblock, hydration fix, per-page canonical, pacer poster grid**

- **Root cause of all dead JS** (wheel rotation, ScrollRoute, CountdownRing, MedalCarousel, CountUp, hamburger menu): `vercel.json` CSP `script-src 'self'` blocked Astro's inline hydration bootstrap + hoisted `.astro` scripts. Fix: added `'unsafe-inline'` to `script-src`. Bug was invisible in `astro dev` (dev never applies vercel.json headers) — only manifested on Vercel.
- **CountdownRing hydration mismatch**: `useState(() => target - Date.now())` ran at two instants (SSR vs client) → React threw away server DOM (console errors + load flash). Fix: `CountdownRing.tsx` takes `nowMs` prop; `Hero.astro` + `BrandHero.astro` pass `nowMs={Date.now()}` so first client render matches SSR, then `useEffect` corrects to live time.
- **SEO — subpages not indexed**: `Layout.astro` canonical + `og:url` were hardcoded to `siteUrl` (homepage) on every page → Google deduped all subpages to `/`. Fix: per-page canonical via `new URL(Astro.url.pathname, Astro.site)`.
- **SEO — junk URL**: `event.ts` Moheshkhali 2027 slug `-2027` → `moheshkhali-2027` (was producing `/events/-2027/`).
- **Pacer grid**: `Team.astro` + `global.css` — pacer "photos" are full event posters; old `140px + text` card cropped them to an illegible sliver and repeated name/time. Replaced with full-poster `<figure>` cards (4-col desktop, 3-col ≤880, 2-col mobile); removed orphaned `.pphoto/.pmeta/.pdist/.pname/.ptime` CSS. Pacer `pos:` field now unused (harmless).
- **Pending user action (not code)**: deploy to apply CSP; set apex as Primary domain in Vercel (www→apex redirect, currently 307); verify in Google Search Console + submit sitemap to trigger indexation.

## Duathlon becomes the lead event
**2026-08-24 — Duathlon moved to 6 Nov / ৳3,200; Chatto Metro retired from the homepage and nav**

- `src/data/event.ts` — `duathlon-2026` date `2026-11-13` → `2026-11-06` (`dateDisplay` "6 November 2026"), `duaMeta.raceDayISO` → `2026-11-06T06:00:00+06:00`, `regFee` 3,500 → 3,200 BDT. Bike check-in / kit expo shifts with it: `duaMeta.bikeCheckIn` "5 November 2026", plus `duaQuickFacts`, `duaScheduleKnown` ("5 NOV") and the two FAQ answers.
- `DuaHero.astro` + `DuaSchedule.astro` now render `duaMeta.bikeCheckIn` instead of a hardcoded "12 Nov" — continues the derive-dates-from-data rule from the earlier duathlon review pass.
- `Nav.astro` — Events link and Register CTA switched from `getCurrentEvent()` to `getEventBySlug('duathlon-2026')` (local var renamed `featuredEvent`). Chatto Metro has run, so nav now points at the live event; Register appears again because duathlon registration is open.
- `DualEventFeature.astro` — Chatto Metro card removed (heading "Two start lines" → "The next start line"), date cell derives from `dua.dateDisplay`. `.dual-events` grid in `global.css` goes from `1.08fr .92fr` to a single centered `minmax(0,760px)` column so the lone card isn't half-width. Homepage meta description in `index.astro` updated to the duathlon only.
- Still pending (deliberately out of scope): `events[]` keeps `chatto-metro` as `status: 'current'`, and `Layout.astro`'s `defaultJsonLdEvent` still emits the Chatto Metro `SportsEvent` schema on the homepage. Both wait on the Chatto Metro archive page.
