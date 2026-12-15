
## SEO audit — 2026-08-31 (PHB-20260831-001)

Ran `new-seo-90-days` (Day 0 of the 90-day arc). **58 → 80.5 / 100.**
Both endpoints scored by independent agents against one identical rubric on the
same source files — never self-scored. Client report is a Gmail **draft**
(`r1764463387395723691`) to Jim, BCC WES admins; pending Justin's review.

### Two defects that were live and are now fixed
1. **Silent lead loss on all 4 forms.** `form-notify` answers HTTP 200 with
   `{accepted:false}` on rejection; the handler checked only `res.ok`, so a real
   visitor with a low reCAPTCHA score saw the thank-you while the lead went to
   `form_rejections` and never reached `leads`. Reproduced live (`low_score:0.00`
   → /thank-you/ still shown). Success is now gated on `json.accepted`.
2. **Map coordinates 1.41 miles off** (27.823,-82.722 → 27.8303,-82.7004),
   verified against the US Census geocoder and OSM. Was wrong in 26 links across
   12 pages plus schema `geo`/`hasMap`/`sameAs`.

### Gotchas worth remembering here
- `components.js` is un-hashed and was on `max-age=86400`, so the lead-capture fix
  kept serving stale from browser cache. Assets are now versioned
  (`?v=20260831`) and css/js cache cut to 10 min. **Verify JS fixes in a browser,
  not with curl** — curl showed the fix live while the browser still ran the old file.
- The automated sitemap updater re-adds `/thank-you/` and `/waiver/`, which are
  `noindex` AND robots-disallowed. Removed again here; **it will come back** until
  the generator is fixed at the source.
- A file-reading-only audit scored this site 82.5; a pass that ran real Lighthouse
  + live endpoint probes + geocoder checks scored it 62.5 and caught everything
  above. Don't report a number from a files-only pass.

### Open / not done
- Mobile LCP measured 11.0s (desktop is 100). Fix = self-host fonts, defer
  reCAPTCHA + GTM to first interaction. Worth roughly +4 points.
- No Google Search Console verification on any page; sitemap not yet submitted.
- Thin content: /Beer-list/ (~95 words, tap list is a third-party embed),
  /tip/ (~74), /group-events/ (~191 vs the 500 target for a commercial page).
- `/Beer-list/` keeps its uppercase B (consistent across all refs + sitemap;
  changing a live indexed URL needs redirects — deliberately left alone).

## SEO audit, 2026-12-15 (PHB-20261215-001)

- **Lead capture.** reCAPTCHA now loads on the visitor's first interaction and `submitForm`
  awaits it, so a fast submitter never posts without a token (a real waiver signer hit
  `missing_recaptcha_token` twice on 2026-10-24 before getting through). Success is still
  gated on `json.accepted`.
- **Tracking lives in `components.js`, not GTM.** The shared container GTM-N4HF46N only sends
  page views and `directions_click`. `track()` sends `generate_lead`, `sign_up`,
  `waiver_signed`, `book_now_click` and `phone_click` straight to GA4 `G-84GVYHZ7XZ`. If
  someone adds GTM tags for these later, remove them here first or they count twice.
- **Consent Mode is region-scoped** (EU/UK/CH denied, everyone else granted).
- **Fonts are self-hosted** in `/fonts` (latin only), declared at the top of `styles.css`.
- **Barnyard Brawl is now static.** The promo blocks that `components.js` stripped out after
  Nov 16 caused a 0.28 layout shift, so they were removed from the HTML. The `PROMO` code is
  still there for next year: put the blocks back (see commit e9f6fc1) and move `endsAt`.
- **`*.md` is in `.vercelignore`.** This file used to be readable on the live domain.
- **WATL 2027 season dates** on `/watl-leagues/` come from WATL's own 2027 League Dates graphic
  (worldaxethrowingleague.com/2027-tournament-circuit/). They are WATL's season windows, not our
  start nights. WATL posts the next year's dates each September.
- **Waiting on Jim:** the barn's own 2027 league start nights and knife league dates, and the Big Axe
  Marathon date (the card says August 31 with no year). Do not guess new dates.

## Page improvements, 2026-12-15 (after PHB-20261215-001)

- **The group events FAQ is written twice**, once on the page and once in the FAQPage JSON-LD.
  Change both together or Google sees a mismatch.
- **Facts borrowed from the brewery site.** Catering ($20 per person, two proteins and two sides),
  full-venue rental Sunday to Tuesday, free parking, the no-outside-alcohol rule, trivia Thursday
  7 PM and live music Saturday 6 PM come from peepasgaragecraftbrewery.com (`/catering/`,
  `/event-faq/`, `/events/`). If Jim changes them there, change `/group-events/` and `/contact/` too.
- **Left off the site until Jim confirms:** whether a 12-year-old can join a league, the largest group
  the Barn can take, whether non-throwers pay, league nights (the brewery site says Monday and
  Wednesday, but the Barn is closed Monday), and lane prices (they are only on the Peek booking page).
