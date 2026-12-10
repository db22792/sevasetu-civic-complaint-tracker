# SevaSetu — Civic Complaint Tracker

**Day 1 · 10 December 2026 · Daily Full-Stack Projects (2/day) by Daksh Bisht**

A full-stack web app for Indian cities. Citizens file civic complaints and track them
with a tracking ID; officers manage and resolve them from a PIN-protected dashboard.

- **Live portfolio:** https://daksh-bisht-portfolio.vercel.app/
- **Live app:** hosted in Daksh's Muse workspace (artifact slug
  `sevasetu-civic-complaint-tracker`) — open it from the Muse sidebar/library.
  Full-stack Muse artifacts have no public URL, so the running app lives there,
  not on GitHub Pages.

> **Honest note about this repo:** the running full-stack code (server actions,
> database, UI) lives in the Muse artifact runtime and cannot be exported as
> local source files, so this repo does **not** contain a deployable copy of the
> code. It contains the complete project documentation, feature spec, data model
> and security notes — everything needed to rebuild or audit the app.

## What it does

- Citizens file a complaint: category (Pothole/Road, Garbage, Streetlight,
  Water Supply, Drainage, Other), ward/area, location, description, mobile number.
- They instantly get a **tracking ID** receipt and can track status
  **Submitted → In Progress → Resolved**, with a visual timeline and officer remarks.
- Tracking works by tracking ID **or** mobile number.
- **Officer dashboard:** category/status filters, total and per-status counts,
  per-category stats, status updates with remarks.
- Complaints persist in the database across reloads.

## Languages

Hindi, English, Hinglish and Marathi — a language switcher in the header, the
choice is saved on the device and applies to every screen (File, Track, Officer,
receipt, timeline, dashboard). Dates are formatted per language.

## Security (tested)

- Server-side validation and sanitisation of every input; parameterised
  (Drizzle) queries — no SQL injection.
- All user text rendered as plain text — a test complaint containing
  `<script>` and `onerror` payloads displays harmlessly as text (no XSS).
- Mobile numbers are only ever shown masked (e.g. `••••••3210`).
- Rate limiting: 5 complaint submissions per hour per mobile number
  (a 6th test submission was blocked), plus limits on search and PIN attempts,
  with a 15-minute lockout after 5 failed PIN attempts.
- Officer dashboard is protected by a PIN the first officer sets, stored only
  as a salted SHA-256 hash — no default PIN in code.
- Safe, generic error messages; no secrets, API keys or IP addresses in code.
- HTTPS-only, secure headers.

## Data model

- `complaints` — id, tracking ID, category, ward, location, description,
  mobile (stored, displayed masked), status, officer remark, timestamps.
- `officer_settings` — salted PIN hash.
- `rate_events` — per-number / per-action rate-limit counters.

## Tech

Full-stack web app (Muse artifact runtime): TypeScript/React frontend,
server actions, Drizzle ORM + database, PWA-style installability
(web app manifest + theme colour).

## Author

Daksh Bisht — Class XI. Portfolio: https://daksh-bisht-portfolio.vercel.app/ ·
GitHub: https://github.com/db22792 · Instagram: @bishtis.here
