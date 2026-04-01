---
title: Customer Dashboard Navigation Fix & Icon Cleanup
---
# Customer Dashboard Navigation Fix & Icon Cleanup

  ## What & Why

  ### Critical navigation bug (entire dashboard broken)
  In wouter v3.3.5, `useLocation()` returns the **pathname only**
  (e.g. `/dashboard`), never the search string. The customer dashboard
  derives the active view via:

  ```
  const searchStr = location.includes('?') ? location.split('?')[1] : '';
  const activeView = new URLSearchParams(searchStr).get('view') || 'home';
  ```

  `location` is always `/dashboard` (no `?`), so `searchStr` is always
  `''` and `activeView` is permanently `'home'`. Every view is stuck on
  the Overview screen.

  Additionally, when the current URL is already `/dashboard?view=home`
  and the user clicks a nav item to go to `/dashboard?view=accounts`,
  the **pathname does not change** — only the search param changes.
  Wouter compares pathnames to decide whether to re-render; since the
  pathname is identical, it does **not** trigger a re-render. Clicks
  appear to do nothing at all.

  **Exact fix in `customer-dashboard.tsx`:**
  Replace the broken derived-location approach with `useState` so that
  every click immediately triggers a re-render, and add a `popstate`
  listener so browser back/forward navigation also works:

  ```typescript
  const [, setLocation] = useLocation();              // keep for route changes
  const [activeView, setActiveView] = useState(() =>
    new URLSearchParams(window.location.search).get('view') || 'home'
  );
  useEffect(() => {
    const sync = () =>
      setActiveView(new URLSearchParams(window.location.search).get('view') || 'home');
    window.addEventListener('popstate', sync);
    return () => window.removeEventListener('popstate', sync);
  }, []);
  const navigate = useCallback((view: string) => {
    setActiveView(view);
    setLocation(`/dashboard?view=${view}`);
  }, [setLocation]);
  ```

  ### Rainbow icon palette
  Quick Actions, More Services, account-type icons, transaction icon
  containers, Bill Payments payee tiles, and Support category tiles
  each use a different vivid colour. Replace with a single neutral
  style: `bg-slate-100 text-[#0A2D5E]`.

  **Preserved**: transaction amount text stays green (credits) / red
  (debits) — standard banking convention, not decorative.

  ### Missing `page-transition` CSS rule
  The customer dashboard wraps every view in
  `<div className="page-transition">` but no CSS rule for this class
  exists, causing a layout flash on every navigation. Add a minimal
  fade-in keyframe rule.

  ## Done looks like
  - Clicking any bottom-nav tab, desktop link, or More-sheet item
    immediately renders the correct view.
  - The active item highlights correctly in the navbar and bottom bar.
  - Browser back/forward navigates between views correctly.
  - All Quick Actions use a uniform neutral button style.
  - More Services, account-type icons, transaction containers, Bill
    Payments tiles, and Support category tiles all use
    `bg-slate-100 text-[#0A2D5E]`.
  - View transitions have a smooth fade-in instead of a flash.
  - No coloured icon backgrounds remain in customer pages.

  ## Out of scope
  - Admin dashboard (Task #3).
  - Transaction amount text colour (kept as green/red by design).
  - Customer navbar — already correctly styled.
  - Backend changes.

  ## Tasks
  1. **Fix customer navigation** — Apply the `useState` + `popstate`
     pattern in `customer-dashboard.tsx` as described above. Verify
     all bottom-nav, desktop-nav, More-sheet, and in-component
     `onNavigate()` calls work correctly.

  2. **Add `page-transition` CSS** — Add a fade-in keyframe rule for
     `.page-transition` in `client/index.css`.

  3. **Overview icon cleanup** — In `customer-overview.tsx`, replace
     all coloured Quick Action backgrounds, account-type icon colours,
     More Services tile colours, and transaction icon container colours
     with the unified neutral scheme.

  4. **Bill Payments & Support icon cleanup** — In `bill-payments.tsx`
     and `customer-support.tsx`, replace all category-coded icon
     background/colour pairs with the neutral style.

  ## Relevant files
  - `client/src/pages/customer-dashboard.tsx`
  - `client/src/components/customer/customer-overview.tsx`
  - `client/src/components/customer/bill-payments.tsx`
  - `client/src/components/customer/customer-support.tsx`
  - `client/index.css`