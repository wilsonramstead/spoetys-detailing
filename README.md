# Spoety's Next Level Detailing — demo site

Demo build for **Spoety's Next Level Detailing**, mobile auto detailing in Winter Haven, FL (Polk County).

- **Live demo:** https://wilsoninnovations.net/spoetys-detailing/
- **Tier:** 2 — Showpiece / Night Shift (image-conscious trade)
- **Theme:** "Sunburst" — near-black graphite canvas, living sunburst-orange aurora, film grain
- **Fonts:** Holtwood One SC (display) + Public Sans (body)
- **Status:** DEMO — `noindex` is set. Remove it when the site goes live.

## Business facts used (all sourced, nothing invented)

| Field | Value | Source |
|---|---|---|
| Phone | (863) 268-3420 | Google Business Profile **and** lettered on their own service vehicle (verified match) |
| Rating | 5.0 from 51 reviews | Google Business Profile |
| Hours | Mon 8–5, Tue 7–5, Wed–Fri 8–5, Sat/Sun closed | Google Business Profile |
| Owner | "Spoety" (nickname / trading name only) | Reviews — no surname is published anywhere, none invented |
| Services | Ceramic Coating, Hand Wax, Seat Shampoo, Headlight Restoration, Bug Removal | Lettered on their own service vehicle in their own GBP photos |
| Tagline | "Get Your Shine On" | Lettered on their own service vehicle |
| Reviews | 5 cards, verbatim (light punctuation normalization only), first name + last initial | Google Business Profile |

## Address handling — RESIDENTIAL / MOBILE

The GBP address (`702 Holt Cir, Winter Haven`) is a **residential circle**, and the reviews confirm a
mobile operation ("Spoety came out and did a great job on our company van"). Per the wave-60 build brief:

- The street address is **not published anywhere** — not in display copy, not in JSON-LD, not as a map pin.
- There is **no map embed** on the page.
- JSON-LD `address` is **locality level only** (`addressLocality` / `addressRegion` / `addressCountry`).
- Copy uses service-area framing throughout and states plainly that there is no shop to visit and no drop-off.

## Images

**All 9 photos are the business's own**, pulled from their Google Business Profile via the Places API
(every one attributed to "Spoety's Next Level Car Wash and Detailing"). Re-encoded with PIL, all ≤ 350 KB.

**Zero stock photography is used on this site — there are no Unsplash image IDs in this repo.**
The mandatory portfolio dedup grep (`(premium_)?photo-[0-9]+-[0-9a-zA-Z_-]{8,}` across
`websites/*/index.html`, `websites/*/README.md` and `templates/*/`) was run before download and before
commit; because no stock was downloaded there is no collision surface and no phash comparison was needed.

| File | Subject |
|---|---|
| `assets/hero-bmw-detail.jpg` | Black BMW 5 Series, mirror gloss, customer driveway (hero + og:image) |
| `assets/mobile-service-porsche.jpg` | Spoety working on a white Porsche Macan, branded rig alongside |
| `assets/jeep-grand-cherokee.jpg` | White Jeep Grand Cherokee, branded rig across the street |
| `assets/corvette-exterior.jpg` | Yellow 1962 Corvette on a paver driveway |
| `assets/corvette-interior.jpg` | Same Corvette, cream leather interior |
| `assets/ram-dually-truck.jpg` | Lifted white Ram dually |
| `assets/honda-hrv-red.jpg` | Red Honda HR-V |
| `assets/hyundai-sonata.jpg` | White Hyundai Sonata |
| `assets/nissan-altima.jpg` | White Nissan Altima |

One further GBP photo (a Jeep interior with visible debris on the floor mat) was a **before** shot with no
matching after, so it was deliberately excluded rather than presented as finished work.

**Painted-phone check:** the number lettered on their service vehicle reads **863-268-3420** — an exact
match to the GBP number. The site ships the GBP number only.

## Left out on purpose

- Street address / map pin (residential — see above).
- Pricing, turnaround times, years in business, email, certifications — none are published by the business.
- Any surname for "Spoety" — none exists in any public source.
- The "Car Wash" half of the GBP name (dropped for a cleaner brand); it still appears inside Jim W.'s
  verbatim review, which is correct.

---

Website by [Wilson Innovations](https://wilsoninnovations.net)
