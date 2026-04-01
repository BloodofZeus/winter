---
title: Admin Dashboard Navigation Fix & Redesign
---
# Admin Dashboard Navigation Fix & Redesign

  ## What & Why

  ### Critical navigation bug
  `admin-dashboard.tsx` reads the active tab from
  `window.location.search` as a plain expression (not inside a hook),
  so it only runs once. When `setLocation('/admin?tab=transfers')` is
  called, the React component re-renders but re-executes the same
  non-reactive read — which may or may not return the updated value
  depending on timing. The result: tabs appear to change the URL but
  the displayed module stays frozen.

  Fix: store `activeTab` in `useState`, update it directly in
  `handleTabChange`, and add a `popstate` listener so browser
  back/forward also works.

  ### Layout overflow
  Nine tabs in `grid-cols-9` overflow at any viewport narrower than
  ~1400 px. Labels like "Notifications" and "Email Config" truncate
  and become unclickable on most screens.

  Fix: replace the horizontal tab strip with a fixed left sidebar so
  each nav item has an icon + full label with ample space, and the
  content area is the right-hand column.

  ### Coloured stat-card icons
  Admin stat cards use distinct gradient backgrounds (blue, green,
  red, purple). Replace with clean white cards and neutral icons.

  ## Done looks like
  - Clicking any sidebar item immediately renders the correct admin
    module — no frozen/stale state.
  - The sidebar works at any viewport width ≥ 768 px; mobile collapses
    behind a hamburger.
  - All nine modules (Accounts, Transfers, Inheritance, Notifications,
    Email Config, Support, Users, Audit Log, Settings) are reachable.
  - Stat cards are clean white with a thin border and a neutral icon.
  - Admin navbar is simplified: logo, admin badge, user name, Sign Out.
  - Role protection (non-admin → redirect to /dashboard) still works.

  ## Out of scope
  - Individual admin module components (AccountManagement, etc.).
  - Customer-facing pages.
  - Backend changes.

  ## Tasks
  1. **Fix tab reactivity** — Replace the static `window.location.search`
     read with `useState(activeTab)` so every `handleTabChange` call
     immediately triggers a re-render, and add a `popstate` listener
     for back/forward support.

  2. **Sidebar layout** — Rebuild `admin-dashboard.tsx` with a two-column
     layout: dark fixed sidebar (nav items with icon + label, active
     highlight) and scrollable content pane for the selected module.

  3. **Simplify admin-navbar** — Remove the duplicate tab links from the
     top bar; keep logo, admin badge, user name, Sign Out only.

  4. **Clean stat cards** — Remove gradient colour classes from the four
     stat cards; use white + subtle border + neutral icon style.

  ## Relevant files
  - `client/src/pages/admin-dashboard.tsx`
  - `client/src/components/ui/admin-navbar.tsx`