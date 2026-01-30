# PRD — Marokko met Abdel (Growth Website)
**Owner:** Founders / Product  
**Last updated:** 2026-01-30

## 0) Executive summary
Build a modern, conversion-focused website for **Marokko met Abdel** (NL-first), optimized for:
- **Tour inquiries** (group trips and private tours)
- **Tailor-made travel requests** (structured leads)
- **Trust signals** (licensed/guarantee context, testimonials, transparency)
- **SEO scale** (tour templates + destination hubs)

## 1) Goals (measurable)
- Increase qualified inquiries (tour inquiry + custom trip request + WhatsApp/call clicks).
- Reduce “basic info” back-and-forth by answering key questions on tour pages.
- Build an SEO foundation that can scale with destination/tour content.
- Improve mobile conversion (sticky CTA, fast pages).

## 2) Non-goals (MVP)
- Live inventory packaging (flights/hotels supplier integrations).
- Full user accounts / loyalty.
- Multi-operator marketplace.

## 3) Target audiences
- Ready-to-book explorer (wants itinerary + inclusions + clear next step)
- Safety-first family (trust + logistics clarity)
- Group organizer (dates, group size, clear inquiry)
- Returning customer (wants frictionless repeat booking)

## 4) Required capabilities

### 4.1 Content
- Home
- Over mij
- Over het land (content hub starter)
- Hoe ik werk (process + trust)
- Reis mee (tours + departures)
- Tour detail template (day-by-day itinerary, inclusions/exclusions, FAQ)
- Getuigenissen
- Contact
- Policies: privacy/cookies/disclaimer/terms (as required)

### 4.2 Conversion (inquiry-first)
- Tour inquiry form (tour pre-selected)
- Custom trip request wizard (structured lead; dates, group, interests, budget band)
- Sticky mobile CTA (WhatsApp + inquiry)
- Confirmation email + operator notification
- Anti-spam (honeypot + rate limiting)

### 4.3 Trust
- Trust strip site-wide and on tour pages (license/guarantee copy **validated with owner**)
- Testimonials on homepage + tour pages
- Transparent inclusions/exclusions + practical info
- Clear cancellation/changes policy snippet + link

### 4.4 SEO foundation
- Metadata defaults + per-page overrides
- Canonical URLs, OG/Twitter, sitemap, robots
- JSON-LD helpers (Organization, Breadcrumb, FAQ)
- Internal links (related tours + related destinations)

### 4.5 Analytics & privacy
- Consent banner that blocks non-essential scripts
- Event tracking (see `ANALYTICS.md`)
- Search Console + GA4 (or privacy-friendly alternative)

## 5) DRY architecture (engineering intent)
Target structure (adjust once US-001 exists):
- `apps/web/` (single brand app)
- `packages/ui/` shared components + theming
- `packages/content/` shared schemas
- `packages/lib/` shared SEO/forms/analytics utilities

DRY rules:
- No copy/paste across pages; build reusable blocks.
- One SEO generator, one form system, one analytics layer.

## 6) Backlog (agent-executable)
**Execution rule:** work on ONE story per iteration.  
Pick the lowest priority number still unchecked.

### Platform / Site foundation
- [ ] **US-001 (P1) Repo scaffold + baseline stack**
  - Acceptance Criteria:
    - [ ] Clear project structure (app + shared packages)
    - [ ] Documented dev/test commands in `AGENTS.md`
    - [ ] Basic “Hello” page builds and runs

- [ ] **US-002 (P2) Design system + theming**
  - AC:
    - [ ] Shared components (Button, Card, Section, FAQ, CTA)
    - [ ] Theme tokens applied consistently

- [ ] **US-003 (P3) Content model implementation (Tours/Departures/Testimonials/Pages)**
  - AC:
    - [ ] Schemas match `CONTENT_MODEL.md`
    - [ ] Content can render into pages

- [ ] **US-004 (P4) Tour list + Tour detail templates**
  - AC:
    - [ ] Tour cards show key facts (duration, highlights, “inquire”)
    - [ ] Tour detail includes itinerary timeline + inclusions/exclusions + FAQ + CTA

- [ ] **US-005 (P5) Inquiry system (forms + anti-spam + emails)**
  - AC:
    - [ ] Tour inquiry form works end-to-end
    - [ ] Custom trip request wizard works end-to-end
    - [ ] Confirmation email + admin notification

- [ ] **US-006 (P6) SEO base (metadata + sitemap + JSON-LD helpers)**
  - AC:
    - [ ] Sitemap and robots
    - [ ] Canonical + OG/Twitter tags
    - [ ] FAQ schema when FAQs exist

- [ ] **US-007 (P7) Consent + analytics events**
  - AC:
    - [ ] Consent banner blocks non-essential tags
    - [ ] Events implemented per `ANALYTICS.md`

### Brand content & migration
- [ ] **US-010 (P10) Implement IA + core pages (NL)**
  - AC:
    - [ ] Home / Over mij / Over het land / Hoe ik werk / Reis mee / Getuigenissen / Contact

- [ ] **US-011 (P11) Publish group trip content as Tour + Departure**
  - AC:
    - [ ] “Van Souks tot Sahara” exists as a Tour
    - [ ] Its departure dates exist as a Departure
    - [ ] Inquiry CTA pre-fills the tour

- [ ] **US-012 (P12) Trust strip copy validated and implemented**
  - AC:
    - [ ] Trust strip appears site-wide and on tour pages
    - [ ] Legal references validated with owner/partner agency

### Quality & launch
- [ ] **US-090 (P90) E2E smoke tests for critical journeys**
  - AC:
    - [ ] Tour detail loads
    - [ ] Inquiry submission passes
    - [ ] Consent banner appears

- [ ] **US-099 (P99) Launch checklist + redirect plan**
  - AC:
    - [ ] Redirect map from old URLs (if migrating off Squarespace)
    - [ ] Search Console verified
    - [ ] Basic monitoring enabled

## 7) Definition of Done
A story is done only if:
- Acceptance criteria are met
- Checks pass
- `PRD.md` checkbox is ticked
- A note is appended to `PROGRESS.md`

## 8) Change log (append-only)
- 2026-01-30 — Initial PRD created for Marokko met Abdel.
