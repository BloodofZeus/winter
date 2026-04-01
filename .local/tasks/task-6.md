---
title: NorthBridge Rebrand, Homepage & Login Redesign
---
# NorthBridge Homepage, Navbar & Login Redesign

## What & Why
Rebrand the public-facing site from "Finora Bank" to "NorthBridge Capital Bank Ltd." (UK-based, FCA-regulated), redesign the landing page and login page to match the US Bank / Bank of America visual aesthetic, add a 3-tier US Bank-style mega-navbar, replace static icons with photo hero slideshows and real imagery, and simplify the product section into a compelling account plan pricing grid.

## Done looks like

### Brand & Localization
- All public pages show "NorthBridge Capital Bank Ltd." (or "NorthBridge" short form in the navbar logo).
- Currency is £ (GBP) throughout — e.g. "£85,000 FSCS protection", "£0/month Standard plan".
- FDIC references replaced with FSCS (Financial Services Compensation Scheme), "Equal Housing Lender" replaced with "FCA No. 778901".
- "Member FDIC" → "FCA Authorised · FSCS Protected".
- Contact info updated to: +44 161 850 4721, support@northbridgecapital.co.uk, 85 King Street, Manchester M2 4WQ.
- Founded year: 2014. Customer count: 1.2M+. Employees: 850+. Branches: Manchester, Salford, London, Birmingham.
- Footer banking details: SWIFT NBCBGB2M · Sort Code 40-62-18.
- Copyright: "© 2026 NorthBridge Capital Bank Ltd. Registered in England and Wales No. 09284756."

### Navbar (3-tier US Bank style)
- **Utility bar** (thin, light gray, top of page): Left — "About us | Financial education"; Right — "Support | Locations | 🔴 How can we help you? | Log In (red button)".
- **Primary nav** (white background, taller): NorthBridge logo (shield icon + text) on the left; main category tabs — Personal · Wealth Management · Business · Corporate & Commercial · Institutional. Each category has a hover dropdown with 4–6 relevant sub-links (e.g. Personal → Current Accounts, Savings, Credit Cards, Personal Loans, Mortgages).
- **Sub-nav bar** (solid navy blue, white text): quick-access links — Checking & savings · Credit cards · Investing & retirement · Personal loans · Home loans · Vehicle loans. Links go to existing sub-pages.
- Mobile: all 3 tiers collapse into a single hamburger sheet menu.

### Landing page — Hero slideshow
- Full-width image slider with 4 auto-advancing slides (4-second interval, prev/next arrows, dot indicators) using Unsplash stock photo URLs:
  - Slide 1: couple in kitchen (family banking) — headline "Open accounts that reward you"
  - Slide 2: professional at desk (business banking) — headline "Business banking built for growth"
  - Slide 3: happy family outdoors (savings/mortgage) — headline "Save smarter, live better"
  - Slide 4: diverse team in meeting (wealth management) — headline "Your wealth, professionally managed"
- Each slide has a left overlay card (dark navy, semi-transparent): category label + headline + two CTA buttons ("Start now" outline, "View details" filled).
- Right side of hero: white "Access your account" card with "Go to login" (blue button) and "Enroll in online banking" text link. This card stays fixed across all slides.

### Landing page — Account Plans section (replaces old product grid)
- Section heading: "Choose Your Account Plan" with a subtitle.
- 3 pricing cards side-by-side: **Standard** (£0/month — Basic banking, free transfers, debit card, mobile app), **Plus** (£9.99/month — Everything in Standard + cashback rewards, arranged overdraft, priority support), **Premium** (£24.99/month — Everything in Plus + travel insurance, dedicated concierge, exclusive rates). The "Plus" card is visually highlighted as "Most Popular" with a navy border and badge.
- Below the cards: small print — "All accounts include FSCS protection up to £85,000. Subject to eligibility."
- A "Compare all features →" text link below.

### Landing page — Other sections
- **Stats bar**: 1.2M+ Customers · £3.8B+ Assets · 4 UK Cities · Est. 2014 (UK data, £ currency).
- **Why NorthBridge section**: keeps 3 feature tiles (Security, Speed, Support) but icon wrappers change from teal to red, descriptions updated to mention FSCS/FCA/UK specifics.
- **Testimonials**: 3 testimonials with circular Unsplash avatar photos (replacing initials), customer names updated to UK names (Sarah T., James K., Linda R.), quotes reference NorthBridge.
- **"Our People" strip**: A new section with 4 horizontal staff/advisor photo cards (Unsplash headshots), each labeled with a fictional name and role (e.g. "Oliver Grant, CEO", "Sarah Whitmore, COO").
- **Footer**: Updated with NorthBridge details — logo, address (85 King Street, Manchester M2 4WQ), UK phone numbers, email, social links. Footer links reference NorthBridge products and UK compliance pages. Copyright line with company registration.

### Login page (BOA/US Bank style)
- Thin FSCS/FCA info bar at the very top (light gray): "NorthBridge Capital Bank Ltd. deposit products · FSCS · Protected up to £85,000 per person".
- White header bar: NorthBridge logo left, "Log In" text center, "🔒 Secure Area" right.
- Full-width crimson-red banner: "Log In to Online Banking".
- 3-column content area:
  - Left: Email/Password form with "Save this User ID" checkbox, Forgot Password link, blue "🔒 Log In" button.
  - Center: "Stay connected with our app" — phone illustration placeholder, "Secure, convenient banking anytime", red "Get the app" button.
  - Right: "Login help" heading with Forgot ID/Password, Problem logging in links; "Not using Online Banking?" with Enroll now, Learn more, Service Agreement links.
- Gray footer: lock icon + "Secure area" text, Privacy | Security | Your Privacy Choices links.
- All existing form validation, mutation, and routing logic preserved.

### Color palette
- Teal/emerald accent `#00C896` → crimson red `#C5003E` in `index.css` CSS variables (--accent, --finora-accent, --finora-secondary) and any hardcoded hex in public-facing components.
- Navy primary `#0A2D5E` retained.
- Sub-nav bar, product section highlights, and CTA buttons use red where teal was previously used.

## Out of scope
- Authenticated pages (customer dashboard, admin dashboard, customer-navbar) — brand rename deferred to a follow-up task
- New backend routes or database changes
- Real app-store links (mobile CTA is a placeholder)
- Creating new sub-pages for every nav dropdown item (dropdowns link to existing pages)

## Tasks

1. **CSS palette & brand variables** — Update `index.css`: replace teal/emerald CSS variables with crimson red equivalents. Add a `--nb-red` variable (`#C5003E`) and `--nb-navy` (`#0A2D5E`). Remove `--finora-*` variables and add `--nb-*` equivalents so existing `var()` references can be updated.

2. **3-tier navbar** — Rewrite `navbar.tsx` with the full US Bank-style 3-layer navbar: utility bar (gray, thin) + primary nav (white, logo + 5 mega-menu tabs with dropdowns) + sub-nav bar (navy blue, 6 product quick-links). Swap all "Finora" text and teal colors with NorthBridge branding and red. Mobile hamburger collapses all layers into a sheet.

3. **Hero slideshow on landing page** — In `landing.tsx`, replace the static hero section with a 4-slide auto-advancing photo carousel using Unsplash image URLs. Each slide: full-width background photo, left dark-overlay card with category label + headline + 2 CTA buttons, right white "Access your account" panel with login + enroll links. Add auto-advance timer (4s), prev/next arrows, and dot indicators.

4. **Account plans section (replaces product grid)** — In `landing.tsx`, replace the 6-card product grid section with the 3-column pricing plan layout: Standard (£0), Plus (£9.99/mo, highlighted "Most Popular"), Premium (£24.99/mo). Each card lists 4–5 features with checkmarks. Include FSCS small print and a "Compare all features" link.

5. **Landing page imagery & people** — Add: (a) circular Unsplash avatar photos to the testimonials section, (b) an "Our People" leadership strip with 4 headshot photo cards between the rates and Why NorthBridge sections, (c) a full-bleed Unsplash photo background on the "Why NorthBridge" section with a dark overlay. Swap all teal icon wrappers to red. Update stats (1.2M+ customers, 4 cities, Est. 2014) and feature descriptions to NorthBridge/UK specifics.

6. **Login page BOA-style redesign** — Rebuild `login.tsx` with the 3-column BOA layout: FSCS top bar + white header + red banner + 3-column content (form | app promo | help links) + secure gray footer. Preserve all existing form hooks, mutation, validation, and routing. Replace all "Finora"/"FDIC" text with NorthBridge/FSCS/FCA equivalents.

7. **NorthBridge rebrand on landing & footer** — Update all remaining "Finora" text, logo labels, taglines, contact details, addresses, and legal copy in `landing.tsx`, `login.tsx`, and `navbar.tsx` to match the NorthBridge Capital Bank Ltd. profile (Manchester address, UK phone, FCA no., company reg., SWIFT code, Sort Code, etc.).

## Relevant files
- `client/src/index.css`
- `client/src/pages/login.tsx`
- `client/src/pages/landing.tsx`
- `client/src/pages/home.tsx`
- `client/src/components/ui/navbar.tsx`
- `client/src/components/ui/hero-section.tsx`
- `client/src/components/ui/hero-slider.tsx`
- `client/src/components/ui/services-section.tsx`
- `client/src/pages/personal.tsx`
- `client/src/pages/business.tsx`