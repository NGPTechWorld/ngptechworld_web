# Design Spec — NGP TechWorld Corporate Website (Bilingual AR/EN)

**Date:** 2026-06-22
**Status:** Approved (design), pending implementation plan

## 1. Overview

A bilingual (Arabic RTL default / English LTR) multi-page marketing website for **NGP TechWorld**, a software & tech-solutions company. Dark premium purple theme. Pages: Home, Services, Portfolio, Project Detail (key page), About, Contact.

Built as a **decoupled monorepo** inside `frontend-design/`:
- **Frontend:** Vite + React 18 + React Router + Tailwind CSS (RTL-configured) — a client-side SPA.
- **Backend:** Laravel 11 — JSON API + Filament admin panel, MySQL/MariaDB.

## 2. Architecture

```
frontend-design/
├── frontend/                       # Vite + React 18 SPA
│   ├── public/assets/              # ngp-logo-white.png, ngp-logo-dark.png, ngp-mark-white.png
│   ├── src/
│   │   ├── main.jsx                # app entry + router
│   │   ├── App.jsx                 # layout shell (Navbar + Outlet + Footer)
│   │   ├── pages/                  # Home, Services, Portfolio, ProjectDetail, About, Contact, NotFound
│   │   ├── components/             # Navbar, Footer, ServiceCard, ProjectCard, ProjectCover,
│   │   │                           #   TeamCard, CTASection, Lightbox, FilterPills, LangToggle, Icon
│   │   ├── i18n/
│   │   │   ├── LanguageContext.jsx # lang state, dir, font switching, t() helper
│   │   │   └── ui.js               # static UI copy dictionary (ar/en)
│   │   ├── lib/
│   │   │   └── api.js              # fetch client for Laravel API (base URL from env)
│   │   └── styles/
│   │       ├── tokens.css          # brand CSS variables (colors, radius, shadows)
│   │       └── index.css           # Tailwind directives + base/RTL rules
│   ├── tailwind.config.js          # theme tokens + logical-property friendly setup
│   ├── vite.config.js              # dev proxy /api -> backend
│   ├── .env.example                # VITE_API_BASE_URL
│   └── package.json
└── backend/                        # Laravel 11
    ├── app/
    │   ├── Models/                 # Project, Service, TeamMember, ProjectLink, Contact
    │   ├── Http/
    │   │   ├── Controllers/Api/    # ServiceController, ProjectController, ContactController
    │   │   └── Resources/          # ServiceResource, ProjectResource, ProjectListResource
    │   ├── Mail/                   # ContactReceived (Mailable)
    │   └── Filament/Resources/     # ProjectResource, ServiceResource, ContactResource
    ├── database/
    │   ├── migrations/             # projects, services, team_members, project_links, contacts
    │   └── seeders/                # ServiceSeeder, ProjectSeeder (7 services, 6 projects, AR/EN)
    ├── routes/api.php              # public API routes
    ├── config/cors.php             # allow frontend origin
    └── .env.example                # DB (mysql), MAIL, APP_URL, FRONTEND_URL
```

### Data flow
- React fetches dynamic content from the Laravel API:
  - `GET /api/services` — all services (ordered).
  - `GET /api/projects` — list (cover/meta/short) with optional `?category=` filter (filtering also doable client-side).
  - `GET /api/projects/{slug}` — full detail incl. team + links + gallery.
  - `POST /api/contact` — store message + send email notification.
- **Static UI copy** (nav labels, hero headings, About story, button text, section kickers) lives in the frontend i18n dictionary (`ui.js`), not the DB.
- **Dynamic content** (projects, services, team, links) comes from the API. Each text field is dual-language in the DB (`*_ar` / `*_en`); the API Resource returns both, and the frontend picks based on current `lang`.

## 3. Data Models (DB schema)

**projects**
- `id`, `slug` (unique), `category` (enum: web|mobile|ai|design|systems), `client`, `year` (int), `status` (enum: completed|in_progress)
- `name_ar`, `name_en`, `short_ar`, `short_en`, `description_ar`, `description_en`
- `cover_image` (nullable path), `gallery` (json array of paths, nullable), `video_url` (nullable)
- `order` (int), timestamps

**services**
- `id`, `icon_key` (string — maps to inline SVG in frontend), `order`
- `title_ar`, `title_en`, `description_ar`, `description_en`
- `features_ar` (json string[]), `features_en` (json string[]), timestamps

**team_members**
- `id`, `project_id` (FK cascade), `name`, `role_ar`, `role_en`
- `tasks_ar` (json string[]), `tasks_en` (json string[]), `avatar` (nullable), `order`

**project_links**
- `id`, `project_id` (FK cascade), `type` (website|github|behance|instagram|facebook|linkedin|x|other), `url`, `order`

**contacts**
- `id`, `name`, `email`, `phone` (nullable), `message`, timestamps

## 4. Brand & Interactions

### Design tokens (CSS variables in `tokens.css`)
- Background gradient `linear-gradient(172deg,#1A0F26,#2A1A3C 65%,#301D3D)`; primary `#301D3D`; bg-deep `#1A0F26`.
- accent `#6B4E8E`, accent-hover `#8160A8`, accent-light `#9678BE`, accent-lighter `#C5B2E0`.
- text `#F3EEF8`, text-muted `#B5A6C7`, text-faint `#897A9E`.
- card-bg `rgba(255,255,255,0.025)`, border `rgba(255,255,255,0.08)`, border-accent `rgba(150,120,190,0.3–0.6)`.
- Radius: cards 16–18px, panels 24px, buttons/inputs 11–12px, pills 30px, avatars 50%.
- Card hover shadow `0 24px 50px -24px rgba(107,78,142,0.55)`, lift `translateY(-6px)`.
- Button primary hover shadow `0 14px 30px -10px rgba(107,78,142,0.7)`.

### Typography
- Arabic: **Cairo** (400–800) when `dir=rtl`. English: **Poppins** (400–800) when `dir=ltr`; also numerals/logo wordmark always.
- Mono/labels: **JetBrains Mono** (kickers `// خدماتنا`, status chips, image labels).
- Scale: hero H1 56/800, page H1 44/800, section H2 38/700, card title 18–20/600, body 15–18, small 13–14.

### Layout
- Container max 1200px (Project Detail & About: 1040px), horizontal padding 26px.
- Section vertical padding 70–90px; hero top 84px. Grid gaps 14–24px; card padding 22–32px.

### i18n / RTL
- `lang` state: `'ar' | 'en'` (default `ar`). Toggle sets root `dir` (rtl↔ltr) + font family + swaps all copy.
- Use logical CSS properties (`start`/`end`, `margin-inline`, etc.) so directional UI mirrors automatically.
- Toggle button shows `EN` in Arabic mode, `ع` in English mode.

### Interactions
- Routing: `/`, `/services`, `/portfolio`, `/portfolio/:slug`, `/about`, `/contact`. Scroll to top on navigation. 404 page.
- View enter animation: `translateY(12px)→0`, 0.4s ease (transform only).
- Card hover lift + accent border + shadow (0.35s); button hover lift + glow; pill hover accent tint.
- Portfolio filter pills (All, Web, Mobile, AI, Design, Systems) — client-side filter by `category`; active pill solid `#6B4E8E`.
- Project Detail gallery → lightbox (fixed blurred backdrop, enlarged tile, ✕/backdrop close). Video = 16:9 placeholder OR real embed if `video_url` set.
- Contact submit: POST to API; on success show "تم الإرسال ✓" / "Sent ✓" for ~2.6s then reset.

### Images
- Project cover/gallery: render real uploaded image if path present; otherwise CSS gradient + diagonal-stripe overlay + faint logo mark, colored per category. Team avatar: uploaded image OR gradient circle with initials.
- Logos copied from `design_handoff_ngp_website/assets/` into `frontend/public/assets/`.

## 5. Pages (content & layout)

1. **Home** — Hero (2-col `1.1fr .9fr`, badge + H1 `نبني` + accent `مستقبلك الرقمي` + sub + 2 buttons; right = floating animated logo mark in radial glow + rotating dashed ring). Intro paragraph (22px centered). Stats strip (240+, 90+, 8+, 12). Services preview (3 cards + "View all"). Featured projects (3 cards). CTA panel.
2. **Services** — centered header + 3-col grid of 7 service cards (icon tile + title + description + 3-feature checklist). Stacks 2/1 on small.
3. **Portfolio** — header + filter pills + 3-col grid of project cards (cover + category·year + name + short). Click → detail.
4. **Project Detail (key)** — max 1040px: back link, meta row (category·client·year·status chip), H1, cover banner (340px), About section, gallery (3-col, 4:3 → lightbox), video player, team grid (2-col cards w/ avatar+role+tasks), project links pills (new tab).
5. **About** — header + story paragraph; Vision & Mission panels (accent-tinted); Values 4-col grid (Quality, Innovation, Commitment, Transparency); Why-choose-us 2-col checklist (Expert team, On-time delivery, Ongoing support, Custom solutions).
6. **Contact** — 2-col (`.85fr 1.15fr`): left info cards (email `info@ngptechworld.com`, phone) + social pills (Facebook, Instagram, LinkedIn, X, WhatsApp); right form (name+phone 2-col, email, message, submit) → `POST /api/contact`.

Shared: sticky **Navbar** (blur bg, logo, center links, lang toggle + "Request a service" pill) — center links hidden ≤860px with a mobile menu. **Footer** (logo + quick links + social + copyright).

## 6. Backend specifics

- **API:** controllers return JSON via API Resources. CORS configured to allow the frontend origin. Public read endpoints; `POST /api/contact` validated (name, email, message required; phone optional) + throttled.
- **Contact mail:** `ContactReceived` Mailable sent to company address on submit; gated by a config flag / mail env so it can be disabled in dev.
- **Filament admin** at `/admin`: auth (single admin user via seeder), Resources:
  - **ProjectResource** — CRUD incl. cover upload, gallery (multiple upload), `video_url`, repeaters/relations for team members & links, all AR/EN fields.
  - **ServiceResource** — CRUD incl. icon_key select, AR/EN fields, features (repeater), order.
  - **ContactResource** — read-only list/view of submitted messages.
- **Database:** MySQL/MariaDB. `.env.example` documents required DB + mail config. Seeders populate 7 services and 6 projects (with team + links) in both languages.

## 7. Out of scope (YAGNI / later)
- CMS migration beyond Filament; real EmailJS/Formspree (using Laravel mail instead); Google Maps embed; multi-admin roles; production deployment config (Vercel/Netlify/host) — documented in README only.

## 8. Success criteria
- `npm run dev` (frontend) + `php artisan serve` (backend) run locally; site renders all 7 views in both AR and EN with correct RTL/LTR and theme.
- Projects/services load from the API (seeded data); portfolio filtering works; project detail shows gallery lightbox, team, links.
- Contact form submits and stores a record (+ email when mail configured).
- `/admin` allows logging in and managing projects, services, and viewing contacts.
