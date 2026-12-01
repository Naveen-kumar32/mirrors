# Mercy Medical Care — website

Physician & Dental Office · 686 Bay Street, Staten Island, NY 10304 · (718) 630-5520

React + Vite multi-page site with GSAP / Lenis scroll animation, online booking with live time
slots, a guided chat assistant ("Aura"), patient reviews, a blog and a private staff area.

## Run

```bash
npm install
npm run dev      # website http://localhost:5173 + API http://localhost:3001
npm run build    # production build in dist/
```

## Pages

| Route | Content |
| --- | --- |
| `/` | Home: hero, services, how a visit works, care team, insurance, reviews, blog, booking |
| `/about` | The practice, care team, values, the office |
| `/treatments` · `/treatments/:slug` | Medical and dental services, one page per service |
| `/gallery` | Photos of the office (uploaded by staff) |
| `/reviews` | Patient reviews + the review form |
| `/blog` · `/blog/:slug` | Health articles (written by staff in `/admin`) |
| `/social` | Social media posts and videos |
| `/faqs` | Frequently asked questions |
| `/contact` | Call / email / chat, booking, map, hours |
| `/policies` | Website privacy policy, terms, medical disclaimer |

## Chat assistant (Aura)

`src/chat/flow.js` defines the conversation: booking an appointment, service info, fees & insurance,
hours & location, questions, call-back requests and contact options. Any button can open the
chat at a specific step, e.g. `chat.open('book', { concern: 'Dental Cleanings & Exams' })`.
Emergency words (chest pain, can't breathe …) show a "call 911 / 988" card.

## Confirm with the client before launch

These were set from public listings or as placeholders — check each one with Mercy Medical Care:

- [ ] **Opening hours** — currently Mon–Fri 9 am – 5 pm, weekends closed. Change them in
      `server/booking-rules.js` (booking slots, open/closed badge) **and** `HOURS` in `src/data/site.js`.
- [ ] **Email** (`hello@mercymedicalcare.com`) and **domain** (`mercymedicalcare.com`) — placeholders.
      Used in `src/data/site.js`, `index.html`, `.env` (`NOTIFY_EMAIL`, `SITE_URL`).
- [ ] **Phone** — the sign shows (718) 630-5520; one directory lists (718) 630-5552.
- [ ] **WhatsApp** — set to 1-718-630-5520; remove the WhatsApp buttons if the office doesn't use it.
- [ ] **Doctor & dentist names, credentials and photos** — none are shown yet (no names are invented).
- [ ] **Services list** — `src/data/services.js`; remove anything the office doesn't offer.
- [ ] **Insurance plans accepted** — `src/data/` (shown on the site); none are confirmed yet.
- [ ] **Google listing / review link** for 686 Bay Street — `GOOGLE` in `src/data/site.js`
      (rating and count are left empty until confirmed), or set `GOOGLE_PLACES_API_KEY`.
- [ ] **Social media links** (Instagram, Facebook, YouTube) — empty in `src/data/site.js`.
- [ ] **Photos** — the storefront photo is the client's own; everything else is free stock
      (see *Images & permissions*). Swap in real office photos when available.
- [ ] **Policies** — `src/data/policies.js` is a website-only draft; have it reviewed, and link the
      office's HIPAA Notice of Privacy Practices.

## Backend: reviews, blog and staff area

A small Node server in `server/` (Express + SQLite) stores patient reviews and blog posts, and
runs the private staff area at `/admin`.

| What | Where |
| --- | --- |
| Patient reviews | Anyone can post on `/reviews` (name, phone, email, rating, review). Only the name, rating and review are public; phone and email are visible to admins only. 10 per page with pagination. |
| Blog | Posts load from the database. Staff write, edit, publish or unpublish them at `/admin`. |
| Staff area | `/admin` — **Admin** (owner): posts, reviews (hide/delete), staff accounts. **Employee**: write posts and edit their own. Not linked from the public site. |

### First-time setup

```bash
cp .env.example .env         # then set ADMIN_EMAIL and ADMIN_PASSWORD (8+ characters)
npm install
npm run dev                  # website http://localhost:5173 + API http://localhost:3001
```

The owner's admin account is created from `ADMIN_EMAIL` / `ADMIN_PASSWORD` on the first start.
You can also create accounts from the command line:

```bash
npm run create-admin -- "Owner Name" owner@example.com "strong-password"
npm run create-admin -- "Staff Name" staff@example.com "strong-password" employee
```

After that, the owner adds employees from **Staff accounts** in `/admin`.

### Appointments & time slots

1. A patient books on the website (name, contact number, date of birth, preferred date & time).
   They see an instant confirmation; the request appears under **Appointments → New requests**
   in `/admin`, and (if SMTP is set in `.env`) the clinic gets an email.
2. Staff call the patient, then press **Confirm booking** — adjusting the date/time and adding a
   note if needed. The slot is now taken: on the website it shows as **Booked** and can't be chosen.
3. **Reschedule**, **Visited** or **Cancel** (cancelling frees the slot). Staff can also
   **Book appointment** directly for patients who phone in.

Opening days, hours, time zone, slot length (30 min), notice (same day) and how far ahead patients can
book (60 days) are set in `server/booking-rules.js` — the website, the open/closed badge and the server all read it.

### Data & backups

Everything (database `mercy.db` + uploaded cover images in `uploads/`) is in `server/data/`,
or in `DATA_DIR` if set. **Back up this folder regularly.** It is git-ignored. The four starter
articles are loaded from `server/seed-posts.json` the first time the database is created.

## Images & permissions

- The storefront photo (`public/images/mercy/`) is the client's own. Other photos come from **Unsplash** (free for commercial use, no credit
  required — https://unsplash.com/license). Each photo's Unsplash ID is recorded in
  `public/images/site/SOURCES.json` (view one at `https://images.unsplash.com/photo-<ID>`).
  Only use photos listed there, or the clinic's own.
- Stock photos are illustrations only — the Medical disclaimer on `/policies` says so. Replace
  them with the clinic's own photos as they arrive.
- **Patient photos (including before/after) must be the clinic's own, with the patient's written
  consent.** The gallery upload in `/admin` requires staff to confirm ownership and consent.

## Deploying

### Option A — Vercel only: website without the server

Vercel serves the pages but cannot run the Node server or keep a database. The site handles this:

- Blog shows the built-in articles (posts written in `/admin` will not appear).
- The booking form sends the patient to WhatsApp with their details pre-filled.
- Reviews page shows a “Review us on Google” button instead of the form.
- `/admin` shows a notice that the staff area needs the server.

### Option B — full site with the server (recommended)

Host on a service that runs Node **and** keeps files between restarts. Easiest: **Render**
(`render.yaml` is included — New → Blueprint → choose this repo, enter `ADMIN_EMAIL` and
`ADMIN_PASSWORD`). Railway with a volume, or any VPS, also works:

```bash
npm ci
npm run build     # builds the website into dist/
npm start         # serves the website AND the API on $PORT
```

Set `DATA_DIR` to the persistent disk and `NODE_ENV=production` (needs HTTPS for secure
cookies). Then point the domain (mercymedicalcare.com — confirm) at the new host.

Bookings, call-back requests and questions appear for staff under **Appointments** in `/admin`.
# mercymedicalcare
