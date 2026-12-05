# Website to-do list

From the site audit on 2026-12-05. Check items off as they're done.
Plan: use drone work as the way in with contractors, then grow into other
services. **Don't add services to the site until you're actually doing them.**

## Fix now (broken)

- [ ] **www.rampupcreative.com shows error 522.** Pages project → Custom domains →
      add `www.rampupcreative.com`, or add a redirect rule www → `rampupcreative.com`.
- [ ] **Email to tyler@rampupcreative.com bounces.** MX still pointed at Hostinger.
      Finish Cloudflare Email Routing (delete the Hostinger MX + SPF records, enable
      routing to Gmail), then send a test email from another account.

## Contractor strategy (biggest gap)

- [ ] Add **Construction** to the header menu (it's only in the footer right now).
- [ ] Build out the **Construction page** once there are real jobs:
  - [ ] Gallery / before-and-after progress sequence from a real site
  - [ ] What they get: flight frequency, turnaround, delivery format
  - [ ] "Starting at" pricing or packages (e.g. monthly progress flights)
  - [ ] Who it's for: GCs, home builders, developers, roofers
  - [ ] Consider a "free first flight" offer for local builders
- [ ] Rewrite the home page service blurbs (Real Estate / Construction / Events)
      as one benefit-focused sentence each. Current ones read like placeholders.

## Soon

- [ ] Shrink the background videos (home hero 27 MB; proposal/event videos
      24–37 MB) to about 3–6 MB each for phone speed and SEO.
- [ ] Add reviews/testimonials (2–3 quotes, or Google review stars).
- [ ] Set up a **Google Business Profile** and start asking clients for reviews.
- [ ] Turn on **Cloudflare Web Analytics** (free, no cookie banner).
- [ ] Pick one voice, "I" or "we". The contact page says "Contact Us / We're Ready",
      the rest of the site says "I".
- [ ] Confirm the **"Licensed & Insured"** claim is true. Get liability insurance
      before contractors ask for a certificate of insurance.

## Contact form and notifications

- [x] Real Turnstile key + server-side verification
- [x] Phone number required
- [x] Fixed the form script (it was broken from the Proposals update)
- [x] Phone push notifications via ntfy
- [ ] Email copies of inquiries: set up Resend (verify domain, add `RESEND_API_KEY`
      as a Pages secret, set `NOTIFY_EMAIL`). Optional now that ntfy works.
- [ ] Optional: generate a new Turnstile secret key (the current one was shared in a
      chat) and update the `TURNSTILE_SECRET` Pages secret.
- [ ] Auto-reply to new leads ("thanks, I'll call you shortly"), the "fast lead
      follow-up" idea, tried on this business first.

## Housekeeping

- [ ] Put Cloudflare Access in front of `/admin` (DEPLOY.md step 8).
- [ ] Update Wrangler to v4 (`npm install --save-dev wrangler@4`).
