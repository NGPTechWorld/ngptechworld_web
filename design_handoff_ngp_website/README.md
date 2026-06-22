# Handoff: NGP TechWorld — Corporate Website (Bilingual AR/EN)

## Overview
A multi-page marketing website for **NGP TechWorld**, a software & tech-solutions company. Pages: **Home, Services, Portfolio, Project Detail (key page), About, Contact**. Fully bilingual (Arabic RTL default + English LTR) with an in-header language toggle. Dark, premium purple theme.

## About the Design Files
The files in this bundle are **design references created in HTML** — a prototype showing the intended look, content, and behavior. They are **not production code to copy directly**.

The main file `موقع NGP TechWorld.dc.html` is a "Design Component" (a streaming HTML prototype). It uses a small custom template runtime; **do not port that runtime**. Instead, **recreate these designs in the target codebase's environment** using its established patterns. If no codebase exists yet, the recommended stack (from the original blueprint) is **Next.js + Tailwind CSS** with RTL support, React Router/Next routing, and local JSON data for projects/services.

Read `original-blueprint.md` for the client's original requirements (site map, data models, recommended stack).

## Fidelity
**High-fidelity (hifi).** Final colors, typography, spacing, layout, and interactions are all specified below. Recreate the UI to match, using the codebase's component library where one exists.

## Design Tokens

### Colors
| Token | Hex | Use |
|---|---|---|
| `bg-gradient` | `linear-gradient(172deg,#1A0F26,#2A1A3C 65%,#301D3D)` | page background |
| `primary` | `#301D3D` | brand purple, dark surfaces |
| `bg-deep` | `#1A0F26` | darkest base |
| `accent` | `#6B4E8E` | buttons, active states, icon bg |
| `accent-hover` | `#8160A8` | button hover |
| `accent-light` | `#9678BE` | links, highlights, kickers |
| `accent-lighter` | `#C5B2E0` | icon glyphs, sub-headings |
| `text` | `#F3EEF8` | primary text on dark |
| `text-muted` | `#B5A6C7` | body/secondary text |
| `text-faint` | `#897A9E` | captions, footer |
| `card-bg` | `rgba(255,255,255,0.025)` | card surfaces |
| `border` | `rgba(255,255,255,0.08)` | card/section borders |
| `border-accent` | `rgba(150,120,190,0.3–0.6)` | hover/accent borders |
| `light-gray` | `#F4F1F7` | (spec) optional light sections |
| `pure-white` | `#FFFFFF` | logo, button text |

Glow accents use `rgba(107,78,142,*)`. Status badge bg `rgba(107,78,142,0.3)`.

### Typography
- **Arabic:** `Cairo` (Google Fonts) — weights 400/500/600/700/800. Used when `dir="rtl"`.
- **English:** `Poppins` (Google Fonts) — weights 400/500/600/700/800. Used when `dir="ltr"`. Also used for numerals/logo wordmark always.
- **Mono / labels:** `JetBrains Mono` — section kickers like `// خدماتنا`, status chips, image labels.
- Scale: H1 hero 56px/800; page H1 44px/800; section H2 38px/700; card title 18–20px/600; body 15–18px; small 13–14px.

### Spacing & Layout
- Container max-width: **1200px** (Project Detail & About: **1040px**), horizontal padding 26px.
- Section vertical padding: 70–90px. Hero top padding 84px.
- Grid gaps: 14–24px. Card padding: 22–32px.

### Radius & Shadows
- Cards/panels radius: 16–18px (CTA/hero panels 24px). Buttons/inputs: 11–12px. Pills/badges: 30px. Avatars: 50%.
- Card hover shadow: `0 24px 50px -24px rgba(107,78,142,0.55)`; lift `translateY(-6px)`.
- Button primary hover shadow: `0 14px 30px -10px rgba(107,78,142,0.7)`.

## Screens / Views

### 1. Navbar (shared, sticky)
- Sticky top, `backdrop-filter: blur(16px)`, bg `rgba(26,15,38,0.78)`, bottom border `border`.
- Left (logical start): logo image (`assets/ngp-logo-white.png`, height 34px). Center: nav links (Home, Services, Portfolio, About, Contact) `#C9BCD9` → `#fff` on hover. Right: **language toggle** button (round, shows `EN` in Arabic mode / `ع` in English mode) + **"Request a service" / "اطلب خدمة"** primary pill button (`#6B4E8E`).
- On screens ≤860px: hide center links (mobile menu to be implemented in codebase).

### 2. Home
- **Hero** (2-col grid `1.1fr .9fr`, stacks on mobile): left = badge pill + H1 (`نبني` + accent `مستقبلك الرقمي`) + sub paragraph + two buttons (primary "Contact us" → Contact, outline "See our work" → Portfolio). Right = animated logo mark (`assets/ngp-mark-white.png`, 170px) floating (`translateY` ±12px, 6s) inside a radial glow + a slowly rotating dashed ring (44s).
- **Intro**: centered single paragraph, 22px.
- **Stats strip**: 4-col grid, big Poppins numbers in `#9678BE` (240+, 90+, 8+, 12) + labels.
- **Services preview**: 3 cards (subset of full list) + "View all services →" link to Services.
- **Featured projects**: 3 project cards (click → Project Detail).
- **CTA panel**: accent-tinted rounded panel, heading + button → Contact.

### 3. Services
- Centered header (kicker + H1 + sub). 3-col grid of **7 service cards** (stacks to 2/1 on small).
- **Service card**: rounded icon tile (gradient accent bg, glyph `#C5B2E0`), title, description, then a feature list (3 items) with check icons, separated by a top border.
- Services: Web Development, Mobile Apps, UI/UX Design, ERP/CRM Systems, Cloud Solutions, AI & Automation, Support & Maintenance.

### 4. Portfolio
- Header + **filter pills** (All, Web, Mobile, AI, Design, Systems). Active pill = solid `#6B4E8E`.
- 3-col grid of project cards. **Project card**: cover area (per-category gradient + diagonal-stripe overlay + faint logo mark + status chip), then category·year, name, short description. Click → Project Detail. Filtering is client-side by `category`.

### 5. ⭐ Project Detail (most important)
Max-width 1040px. Order:
1. **Back link** → Portfolio.
2. **Meta row**: category (mono) · client · year · **status chip** (Completed / In progress).
3. **H1** project name.
4. **Cover** banner (340px, category gradient + stripes + logo watermark).
5. **About the project**: heading + description paragraph.
6. **Gallery**: 3-col grid of 4 placeholder tiles (4:3). Clicking a tile opens a **lightbox** overlay (fixed, blurred backdrop, enlarged tile, ✕ close). *(In production, replace placeholders with real images + a real lightbox.)*
7. **Project video**: 16:9 placeholder player with a circular play button. *(Wire to a real YouTube/Vimeo embed.)*
8. **Team & their tasks**: 2-col grid of member cards — gradient avatar with initials, name, role, bulleted task list.
9. **Project links**: pill links (Website, GitHub, Behance, Instagram, …) opening in new tab.

### 6. About
- Header + story paragraph. 2 panels: **Vision** & **Mission** (accent-tinted). **Values** = 4-col grid (icon tile + label: Quality, Innovation, Commitment, Transparency). **Why choose us** = 2-col grid of check-icon items (Expert team, On-time delivery, Ongoing support, Custom solutions).

### 7. Contact
- Header + 2-col grid (`.85fr 1.15fr`): left = info cards (Email `info@ngptechworld.com`, Phone `+963 11 234 5678`) + social pills (Facebook, Instagram, LinkedIn, X, WhatsApp). Right = **form**: name + phone (2-col), email, message textarea, submit button. On submit: prevent default, show "Sent ✓" / "تم الإرسال ✓" for ~2.6s (replace with real EmailJS/Formspree/back-end).

## Interactions & Behavior
- **Routing**: single-app view switching between the 7 views. In a real app use real routes: `/`, `/services`, `/portfolio`, `/portfolio/:id`, `/about`, `/contact`. On navigation, scroll to top.
- **Language toggle**: switches `lang` → sets document/root `dir` (`rtl`↔`ltr`) and font family (`Cairo`↔`Poppins`), and swaps ALL copy + data (two full content dictionaries `ar`/`en`). Mirror directional UI (logo side, badge/chip side) with logical CSS (`start`/`end`) — the prototype computes `posStart`/`posEnd`.
- **View enter animation**: `translateY(12px)→0`, 0.4s ease (transform only — no opacity, to stay print/SSR-safe).
- **Card hover**: lift + accent border + shadow (0.35s). **Button hover**: lift + glow. **Pill hover**: accent tint.
- **Lightbox**: open on gallery tile click, close on backdrop/✕ click.
- **Responsive**: ≤860px collapses multi-col grids to 1 (portfolio/services to 2) and hides desktop nav links.

## State Management
- `lang`: 'ar' | 'en' (default 'ar').
- `view`: 'home' | 'services' | 'portfolio' | 'project' | 'about' | 'contact'.
- `pid`: current project id (for detail view).
- `cat`: active portfolio filter ('all' | category).
- `lb`: lightbox image index | null.
- `sent`: contact-form success flag (transient).
- **Data**: `services` (7) and `projects` (6) live as local data with both AR & EN fields. Each project: `id, category, client, year, status, name, short, description, team[{name, role, tasks[]}], social{}`. Per blueprint, move to a CMS later.

## Assets
- `assets/ngp-logo-white.png` — full logo lockup (mark + "NGP TECHWORLD"), white, transparent bg. For dark surfaces (navbar, footer, hero watermark).
- `assets/ngp-logo-dark.png` — same lockup in dark indigo `#231537` for light backgrounds.
- `assets/ngp-mark-white.png` — icon mark only (hexagonal circuit aperture), white. Hero/feature icon.
- These were extracted from the client's master logo (black bg removed → transparent). **Ask the client for the original vector (SVG/AI)** for crisp scaling and favicons.
- All UI icons are inline SVG (stroke-based, `currentColor`). Project covers & gallery images are **placeholders** (CSS gradients + stripe pattern) — replace with real project imagery.
- Fonts: Google Fonts `Cairo`, `Poppins`, `JetBrains Mono`.

## Files
- `موقع NGP TechWorld.dc.html` — the full bilingual prototype (all 7 views + logic/content dictionaries). Primary reference.
- `assets/` — logo PNGs used by the design.
- `original-blueprint.md` — the client's original requirements (site map, data models, recommended stack: Next.js + Tailwind, EmailJS/Formspree, Vercel/Netlify).

## Notes for implementation
- RTL is the default; ensure the chosen framework + Tailwind are configured for RTL (logical properties, `dir` attribute).
- Replace all `#` placeholder links, the contact form handler, the video embeds, and gallery/cover images with real content.
- SEO: per-page `<title>`/meta, and lazy-load images (blueprint §8).
