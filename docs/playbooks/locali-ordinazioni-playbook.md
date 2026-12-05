# Locali & Ordinazioni — build playbook

**Why this file exists.** On 2026-12-05 Ash retired four Locali & Ordinazioni projects that never sold: **Sergio Bar**, **Caffè delle Carrozze**, **Zen Recovery** (the cupping-therapy site) and **Bella Scarf**. Zen's code was removed from this repo to stop it taking space; the other three never had code here (they were built in the Higgsfield website builder and on Cloudflare directly). This playbook keeps what we learned, so the next client gets the same result in a fraction of the time.

**Getting the old code back.** Nothing is truly gone from git. The full Zen Recovery source (Worker, admin, 30 migrations, test suites, deploy workflow) is in this repo's history: the last commit that has it is `0013df7` (`git show 0013df7:sites/zen/README.md`, or `git checkout 0013df7 -- sites/zen .github/workflows/deploy-zen.yml` to restore it all). Copying it is much faster than rebuilding from this page.

---

## 1. What we built, in one paragraph each

| Project | Kind | Built on | Status when retired |
|---|---|---|---|
| **Sergio Bar** (Florence) | Bar site + table/QR ordering demo | Higgsfield website builder (`sergiobar-firenze.higgsfield.app`) + a Cloudflare Worker watched by Guardiano | Demo only, never sold (confirmed by Ash 2026-09-11) |
| **Caffè delle Carrozze** | Café site + ordering demo | Higgsfield (`carrozze-ordina.higgsfield.app`) + Cloudflare Worker | Demo only, never sold |
| **Bella Scarf** | Demo site (contents not captured: the page couldn't be read from the session that wrote this) | Higgsfield (`bellascarf.higgsfield.app`) | Demo only, never sold |
| **Zen Recovery** (Cairo · Dahab · Florence) | Booking + payments platform for a therapy team, with a platform fee to us | Hand-written Cloudflare Worker + D1, deployed from GitHub Actions (`zenrecovery.club`) | Live 2026-09-12 → never signed / paid |

**Sergio Bar + Carrozze: the ordering core.** Both ran on a shared ordering-system core: sala/table management, kitchen order flow, conto + split-bill, and a planned bridge to Italian fiscal receipts. It was never turned into a deployable template. The draft spec of what a reusable version needs is in Notion: [Locali & Ordinazioni — Reusable Ordering System Template](https://app.notion.com/p/3cb828450aff81bcb0c1e13082902527).

**Zen Recovery: the full platform.** A one-Worker booking business: public site, client accounts, team admin, payments with an automatic cut for us. This is the most complete thing we've built and the best template for any service business (therapists, barbers, trainers, tours).

---

## 2. The recipe: a new client site, step by step

### Step 0: before writing any code (this is where all four failed)
None of the four projects had a signed client before the build started, so none of them earned anything. Next time:
1. **Agree the money first, in writing.** A setup fee, a monthly fee, a platform %, or a mix. The Zen build ran for weeks on a 2%, then 10% platform fee that was never collected, because the client never finished Stripe onboarding.
2. **Get the client to do their part up front.** Stripe onboarding (ID + bank), prices, addresses, opening hours, photos, the WhatsApp number. Zen's launch was blocked for weeks on exactly these.
3. **Build a demo in 1–2 days, not 3 weeks.** Use Higgsfield or a copy of the Zen code with their logo and prices. Show it, get a yes, *then* build the deep features.
4. **Scope by what they asked for.** Zen grew to 25 database tables (captains, waitlist, pain log, chat, gift cards, packs, partner codes, three languages) before a single real booking. Ship booking + payment + admin first; add the rest only when the client uses it.

### Step 1: pick the build path
| Client needs | Use |
|---|---|
| A good-looking site, menu, contact, maybe a simple order form | **Higgsfield website builder** (like Sergio Bar / Carrozze / Bella Scarf). Fast, hosted, no infra of ours. |
| Accounts, bookings, payments, an admin, our cut on every payment | **Copy the Zen Worker** (restore from `0013df7`, rename, strip what isn't needed). |

### Step 2: the stack (Zen pattern)
- **One Cloudflare Worker** serving the static site (`public/`) *and* the whole API (`src/worker.js`). No separate backend.
- **D1** (SQLite) for everything: users, bookings, services and prices, admins, settings, credits, messages. Schema in `schema.sql`; changes after launch as numbered files in `migrations/`.
- **R2** for photos (optional; falls back to D1 when R2 isn't enabled).
- **Resend** for email, from `booking@<client-domain>` (4 DNS records: DKIM TXT, MX + SPF TXT on `send.`, CNAME).
- **Hourly cron trigger** for reminders the day before, "how do you feel?" follow-ups, birthday credits, monthly statements.
- **Auth with no dependencies**: WebCrypto PBKDF2 passwords, signed HttpOnly cookies (12 h admins / 30 days clients), magic-link sign-in by email, optional Google/Apple sign-in.
- **The account is on the paid Workers plan** (since 2026-09-12), so D1 read quotas aren't a concern any more.

### Step 3: the money (Stripe Connect, direct charges + application fee)
The design that lets us take a cut automatically without ever holding the client's money:
1. Our Stripe account (`AmicoMioFlorence`) is a **Connect platform** (already switched on during the Zen build).
2. The client gets a **connected Standard account** under our platform via an onboarding link: they enter ID + bank, they get their own dashboard, payouts and refunds.
3. On each booking the Worker creates a Checkout Session **on the client's account** (`Stripe-Account` header) with `application_fee_amount = round(price × fee)`. Stripe splits it at settlement. The fee shows up under Connect → Collected fees; refunds refund the fee proportionally.
4. **Prices are always server-side**: the Worker reads the price from the `services` table, never from the browser.
5. One constant controls the fee (`PLATFORM_FEE_BPS` in `catalog.js`: 1000 = 10%).
6. Test end to end in Stripe **test mode** with card `4242 4242 4242 4242` before live keys.

Known limits:
- **Stripe doesn't open accounts for businesses based in Egypt.** For Egyptian rooms we added **Fawry** (EGP, settled to an Egyptian bank). There the fee can only be *recorded* and invoiced, not taken automatically.
- **Bookings entered by hand** (cash, walk-in) carry no automatic fee. Agree a monthly invoice or a flat software fee for these *before* launch.
- **Keep the domain in Ash's GoDaddy/Cloudflare**, never the client's. It's what keeps the site, and the fee, under our control.

### Step 4: roles in the admin (one `/admin.html`, enforced in the Worker, not by hiding buttons)
- **platform** (Ash / Amico Mio): numbers and fees only, gets no operational emails, and alone can switch rooms and sign-ins on or off.
- **owner** (client): everything operational (cities, prices, team, reward rules); never sees our fee.
- **partner / employee per city**: only that city's bookings, clients and money.
- Unique sign-in names across email + username, the first owner created from bootstrap secrets, throttling on sign-in and magic links.

### Step 5: features that were worth it (in the order to add them)
1. Services and prices editable in the admin (DB-driven catalog).
2. Booking: city → service → day → time window, then **exact time slots** once opening hours exist; one booking per therapist per slot (unique index).
3. Confirmation email + add-to-calendar; reminder the day before.
4. Client account by magic link: session history, book again.
5. Team / therapist profiles with "book with this person".
6. Admin month calendar, days off, needs-review queue.
7. Rewards (every Nth session free, invite credit), gift cards, packs, partner codes: only once there's real traffic.
8. Languages (EN/IT/AR with RTL): a dictionary in `i18n.js` keyed by the English text.

### Step 6: deploy pipeline
- Claude web sessions **cannot reach `api.cloudflare.com` for the business account**, so deploy runs on **GitHub Actions** (`wrangler deploy` on every push touching the site folder).
- GitHub secrets: `CLOUDFLARE_API_TOKEN` (Workers Scripts, D1, Routes, Zone Read, DNS Edit), `RESEND_API_KEY`, `ADMIN_BOOTSTRAP_PASSWORD`, later `STRIPE_SECRET_KEY` + `STRIPE_WEBHOOK_SECRET`.
- The workflow: applies the schema (idempotent), deploys, sets Worker secrets, generates `SESSION_SECRET` once, adds the Resend DNS records, then curls the main routes as a live check.
- Domain: add the zone to Cloudflare, point the registrar's nameservers at it, and the `routes` block in `wrangler.toml` attaches the custom domain.
- **Never paste API tokens in chat.** One had to be rolled during Zen.

### Step 7: testing that actually caught bugs
- An offline smoke test runs the Worker against in-memory SQLite built from `schema.sql`.
- An **e2e server** routes `/api/*` into the real Worker, so pages are tested against the real API, not demo data. A demo-data-only suite hid real API bugs.
- An admin sweep (Playwright) opens every tab and presses every button.
- A demo mode (`demo.js`) answers from sample data, so a preview works before the API exists: useful for the sales demo in Step 0.

### Step 8: go-live checklist
- [ ] Money agreed in writing (Step 0)
- [ ] Client's Stripe connected account **fully onboarded** (charges + payouts enabled)
- [ ] Connect webhook for `checkout.session.completed` / `expired` → `/api/stripe-webhook`
- [ ] Prices, addresses, hours, team, photos from the client
- [ ] Domain in Ash's accounts; Resend verified
- [ ] Privacy page (health data, if any, needs explicit consent)
- [ ] Owner password changed after first sign-in
- [ ] Guardiano watching `/api/health`
- [ ] A row in Notion "Siti" + Site Ops knows about it

---

## 3. Lessons, short
- **Sell first, build second.** Four projects, zero revenue: every one of them was built before a client said yes.
- **Demos that stay "live" cost attention.** Sergio Bar and Carrozze generated daily Guardiano incidents for weeks (2026-09-02 → 09-11) and even ate the shared D1 quota that broke amicomiotour.com's `/admin`, all for sites nobody paid for. Take a demo down once the pitch is over.
- **Small slices with Ash's sign-off beat big batches.** The Zen features Ash asked for in one sentence ("only I can switch it", "keep Egypt hidden") were the ones that mattered.
- **Hide, don't delete, while a client is live** (Zen's rooms switch and sign-in switch). Delete only when the project is truly over, like now.
