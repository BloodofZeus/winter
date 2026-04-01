---
title: Full Frontend Redesign — Corporate E-Banking + Support
---
# Full Frontend Redesign — Corporate E-Banking

  ## What & Why
  The entire customer-facing frontend needs a ground-up redesign inspired by the design principles and UX patterns of top-tier corporate e-banking portals (like Bank of America, Chase, or Wells Fargo) — with a custom color palette, not tied to any specific bank's branding. The current design is generic and inconsistent.

  Additionally, the online banking support experience for both customers and admins needs a full redesign: the customer support center (ticket submission, live chat, FAQ) and the admin support ticket management panel (ticket queue, reply, status control) must both look professional and be fully functional.

  There is also a broken navigation bug in the customer portal: active view state is set only once from the URL and never updates — many buttons use window.location.reload() instead of smooth SPA transitions.

  ## Done looks like
  **Visual Identity (custom palette)**
  - A professional custom color scheme: strong trustworthy primary (e.g. deep teal, slate, or charcoal), bold accent for CTAs, clean white/light-gray surfaces
  - Clear heading/body typography hierarchy, consistent card elevations, subtle dividers

  **Landing Page**
  - Corporate banking navbar: logo left, nav links (Personal, Business, Wealth, Help) center, Sign In button right
  - Bold hero section with headline, tagline, and Sign In to Online Banking CTA
  - Services/products grid (accounts, loans, cards, investments), trust signals (FDIC badge, security note, stat callouts), clean footer

  **Login Page**
  - Centered card sign-in form (bank logo top, inputs, Sign In button, forgot links, SSL notice)

  **Customer Dashboard Portal**
  - Sticky authenticated navbar: logo, core nav links, notification bell, user avatar menu
  - No page reloads — all section switching is seamless SPA navigation
  - Mobile: sticky compact header + fixed bottom tab bar with 5 core sections + "More" overflow
  - Home: balance hero card, 4-button quick-action row, recent transactions
  - Accounts: account cards (checking, savings) with balance, masked number, type
  - Cards: visual card mockup, freeze/unfreeze, spending details
  - Transfers: send money form (recipient, amount, note, confirm)
  - Bill Payments: payee list, schedule payment
  - Investments: portfolio summary, allocation, performance
  - Profile: personal info, security settings
  - Notifications: inbox list with read/unread states

  **Customer Support Center (redesigned)**
  - Clean support home with category tiles (Account, Transfers, Cards, Fraud, etc.)
  - "New Request" button opens a multi-step modal: choose category → describe issue → submit
  - My Tickets list with status badges (Open, In Progress, Resolved) and priority indicators
  - Ticket detail view with a real-time chat thread (customer ↔ support agent messages)
  - FAQ accordion with common banking questions and answers
  - Contact info panel: phone, email, hours
  - Fully mobile-responsive layout

  **Admin Support Ticket Management (redesigned)**
  - Dashboard summary row: Open, In Progress, Resolved ticket counts
  - Filterable ticket queue table (by status, priority, category, date)
  - Ticket detail panel or modal: customer info, full description, priority/status controls
  - Inline reply chat with the customer, message thread displayed clearly
  - Status change dropdown: Open → In Progress → Resolved → Closed
  - Assign-to field for routing tickets to agents
  - Auto-refreshes new tickets every 5 seconds

  **Fully responsive at every breakpoint (320px – 1440px+)**

  ## Out of scope
  - Admin dashboard visual theme changes (only the Support Tickets tab is redesigned)
  - Backend or API changes
  - New banking features not already present
  - Specific Bank of America / Chase brand colors

  ## Tasks
  1. **Fix routing and navigation** — Replace the one-time URL-param read in the customer dashboard with reactive state driven by wouter's useLocation. Remove all window.location.reload() navigation calls in customer components and replace with a shared onNavigate prop or React context callback.

  2. **Establish custom design theme and redesign login** — Choose and apply a professional custom color palette in index.css. Define primary, accent, surface, and text tokens. Redesign the login page: centered card, bank logo, clean inputs, prominent Sign In button, helper links, security notice.

  3. **Redesign public landing page and navbar** — Build a new corporate banking landing page with a professional public navbar, bold hero with Sign In CTA, services grid, trust-signal section, and footer. Replace the current landing page and public Navbar component.

  4. **Redesign customer portal navbar and shell** — Build a new authenticated navbar (logo, nav links, bell, user menu). Redesign the dashboard shell with content area and mobile bottom tab bar covering all key sections with a "More" overflow pattern.

  5. **Redesign all customer feature pages** — Apply the new design system across: CustomerOverview (balance card, quick actions, transactions), AccountOverview, CardManagement, TransferCenter, BillPayments, InvestmentDashboard, CustomerProfile, NotificationsCenter, InheritanceManagement.

  6. **Redesign customer support center** — Rebuild the customer support page with a category-tile entry screen, multi-step new-ticket modal, ticket list with status/priority badges, a real-time ticket chat thread, FAQ accordion, and a contact info panel. Fully mobile-responsive.

  7. **Redesign admin support ticket management** — Rebuild the AdminSupportTickets component with a summary stat row, filterable ticket queue table, ticket detail panel with inline chat reply, status/priority controls, and assign-to field. Keep auto-refresh. Style to match the admin dashboard's existing clean aesthetic.

  ## Relevant files
  - `client/src/App.tsx`
  - `client/src/index.css`
  - `client/src/pages/landing.tsx`
  - `client/src/pages/login.tsx`
  - `client/src/pages/customer-dashboard.tsx`
  - `client/src/hooks/useAuth.ts`
  - `client/src/components/ui/navbar.tsx`
  - `client/src/components/ui/customer-navbar.tsx`
  - `client/src/components/ui/hero-slider.tsx`
  - `client/src/components/ui/services-section.tsx`
  - `client/src/components/customer/customer-overview.tsx`
  - `client/src/components/customer/account-overview.tsx`
  - `client/src/components/customer/card-management.tsx`
  - `client/src/components/customer/transfer-center.tsx`
  - `client/src/components/customer/bill-payments.tsx`
  - `client/src/components/customer/investment-dashboard.tsx`
  - `client/src/components/customer/customer-profile.tsx`
  - `client/src/components/customer/customer-support.tsx`
  - `client/src/components/notifications/notifications-center.tsx`
  - `client/src/components/customer/inheritance-management.tsx`
  - `client/src/components/admin/admin-support-tickets.tsx`