---
title: Production Readiness & Vercel Deployment
---
# Production Readiness & Vercel Deployment

  ## What & Why
  The app is currently only configured for the Replit development environment.
  Deploying to Vercel requires several changes:

  1. **Vercel config** — A `vercel.json` that routes `/api/*` to the
     Express server and serves the Vite-built static frontend.

  2. **WebSocket caveat** — Vercel's serverless runtime terminates idle
     connections and does not support persistent WebSocket servers natively.
     The real-time chat and transfer-hold overlay use WebSockets. These
     will be adapted to degrade gracefully when WebSockets are unavailable
     (fall back to polling / page refresh), so the rest of the app remains
     fully functional on Vercel.

  3. **Environment variable hardening** — Production needs correct
     `DATABASE_URL`, `SESSION_SECRET`, and optional `RESEND_API_KEY`
     / `TWILIO_*` vars. A `.env.example` file documents every required
     variable. The app must fail fast (startup error, not silent crash)
     if critical vars are missing.

  4. **Security & CORS** — Add `helmet` for HTTP security headers.
     Lock the CORS origin to the production domain in production mode
     (currently it allows all origins). Rate limiting already exists
     but needs the production domain added to the allowed-host list.

  5. **Build & start scripts** — Confirm the `npm run build` (vite + esbuild)
     and `npm start` (node dist/index.js) scripts produce a working
     production bundle. Verify the Vite build outputs to the path the
     Express static middleware expects.

  6. **Drizzle migrations** — Add a `db:migrate` script that runs
     `drizzle-kit migrate` so the production database schema can be
     applied before first deploy, without the `db:push` dev shortcut.

  7. **`page-transition` CSS** — The customer dashboard wraps every view
     in a `<div className="page-transition">` but this class has no
     corresponding CSS rule. Add a minimal fade-in rule so no "flash"
     occurs when switching views.

  ## Done looks like
  - `vercel.json` is present and correctly routes requests.
  - Running `npm run build` then `npm start` on a clean machine (no
    Replit-specific env) boots the server and serves the frontend with
    no errors.
  - `.env.example` lists every environment variable the app reads.
  - Starting the server without `DATABASE_URL` or `SESSION_SECRET`
    prints a clear error and exits instead of crashing silently later.
  - HTTP responses include security headers (X-Frame-Options, CSP, etc.).
  - The real-time chat and hold overlay show a graceful "reconnecting…"
    state when WebSockets are unavailable rather than a white screen.
  - `page-transition` produces a smooth fade instead of a flash.
  - Deploy to Vercel succeeds from a `vercel deploy` CLI command with
    the documented environment variables set.

  ## Out of scope
  - Migrating the WebSocket layer to a fully serverless solution
    (e.g., Pusher, Ably) — that is a larger architectural change.
  - Paid Twilio / Resend integration testing in production.
  - Custom domain configuration (documented in the README).

  ## Tasks
  1. **Vercel config + build verification** — Write `vercel.json` with
     correct `builds` and `routes`. Verify `npm run build` produces
     the expected output paths that Express's static middleware serves.

  2. **Environment hardening** — Add startup validation for required env
     vars (`DATABASE_URL`, `SESSION_SECRET`). Write `.env.example`.
     Lock CORS to `process.env.ALLOWED_ORIGIN` in production mode.

  3. **Security headers** — Install and configure `helmet` middleware
     in the Express app. Ensure it doesn't break the existing Vite
     dev proxy or WebSocket upgrade.

  4. **WebSocket graceful degradation** — Wrap the WS connection logic
     in `enhanced-chat.tsx` and the hold-overlay WebSocket in
     `transfer-center.tsx` with a try/catch + polling fallback so
     Vercel's serverless environment doesn't produce a broken white screen.

  5. **CSS `page-transition` + db:migrate script** — Add the missing
     CSS rule and add a `db:migrate` npm script for production schema
     setup.

  ## Relevant files
  - `server/index.ts`
  - `server/routes.ts`
  - `vite.config.ts`
  - `package.json`
  - `client/src/components/customer/enhanced-chat.tsx`
  - `client/src/components/customer/transfer-center.tsx`
  - `client/index.css`