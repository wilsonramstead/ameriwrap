# Ameriwrap — demo site

**Live:** https://wilsoninnovations.net/ameriwrap/
**Business:** Ameriwrap — vehicle wraps & graphics
**Service area:** Spring Hill, FL 34607 (Hernando County) — by appointment
**Phone (GBP, used everywhere):** (813) 786-5110 → tel:/sms:+18137865110
**Rating shown:** 4.8 ★ across 17 Google reviews (≥4.4, so displayed)
**Hours:** Mon–Fri 9:00 AM–5:00 PM; Sat–Sun by appointment (weekend "Closed" softened to "By appointment"; JSON-LD carries Mon–Fri 09:00–17:00)

## Address anomaly (handled)
The GBP address is a **plus-code only** ("GC37+652, Spring Hill, FL 34607") with **no street address**.
Per instructions, the site displays **service-area / city only** — "Spring Hill, FL 34607 · by appointment",
"Serving Spring Hill & Florida's Nature Coast". **No street address appears anywhere.** JSON-LD `PostalAddress`
is **locality-level only** (addressLocality / addressRegion / postalCode — NO streetAddress). The maps links
point to a Google search for the business name, not a street.

## Design system
- **Tier 2 — Showpiece / Night Shift** (vehicle wrap shop = image-conscious trade)
- **Fonts:** Schibsted Grotesk (display) + Manrope (body) — per manifest; no signs/wraps sibling uses this pair
- **Palette:** "Chrome & Colors" — near-black warm canvas (#08090c) with a **chrome** headline gradient
  (silver→white→steel, the vinyl look), a **red** primary signal (#e21d1d → #ff3b34) and an **electric-blue**
  counter-signal (#2f6bff / #6099ff), plus star-gold review stars. Deliberately red-white-blue-and-chrome to
  match Ameriwrap's own "AMERI · MADE IN THE USA" eagle branding, and distinct from the signs/wraps siblings:
  jr-graphics (hot-orange + electric-blue) and top-signs / stickystuff-signs (magenta + cyan "vinyl ink").
- Living red + blue + chrome aurora blobs + film grain, chrome gradient headline fills, giant outlined "WRAPS"
  ghost type behind the hero, glass cards, animated shine-sweep red CTAs, one-shot blur scroll reveals — all
  motion gated behind prefers-reduced-motion.

## Photos — ALL Ameriwrap GBP own / portfolio photos (Google Places API, PIL re-encoded ≤345KB)
No stock/Unsplash was used — the real GBP set was strong enough. (No Unsplash dedup download needed; index.html
carries zero `photo-…` IDs. Confirmed via grep over the shipped file.)

| File | Use | GBP source (author) | Painted-phone check |
| --- | --- | --- | --- |
| `hero.jpg` | Hero bg + CTA-band bg + og:image (black Expedition on chrome wheels at the Ameriwrap storefront) | GBP author *Misty M.* | Storefront banner reads **813-786-5110** — exact match to GBP ✓ |
| `mustang.jpg` | "The Work" feature (white Mustang, electric-blue racing stripes, in the shop bay) | GBP author *David* | No phone in frame — OK |
| `trike.jpg` | "Concept to install" feature (custom American-flag + eagle trike wrap, chrome) | GBP author *Ameri Wrap* (business's own photo) | No phone in frame — OK |
| `stripes.jpg` | Divider pull-quote bg, darkened (Mustang rear with blue/white stripes) | GBP author *David* | Bottom **cropped** to remove a novelty vanity plate; no phone — OK |
| `shop.jpg` | Visit media 1 (wide storefront banner: car/truck/trailer/boat/bike wraps + printing services) | GBP author *Herve Andrieu* | Banner reads **813-786-5110** — exact match ✓ |
| `banner.jpg` | Visit media 2 (AMERI WRAP eagle-seal banner close-up, "Made in the USA") | GBP author *David* | Banner reads **(813) 786-5110** — exact match ✓ |

Every image visually verified against its alt text.

### GBP photos deliberately EXCLUDED (painted-phone rule — customer phone ≠ GBP number)
Wrap-shop portfolio photos legitimately show customers' branding on wrapped vehicles, but any photo showing a
**phone number different from the GBP number** was excluded to avoid a wrong-number call:
- `p00` Extreme Pavers box-truck wrap — shows **352-263-7638** → excluded
- `p04` Little Saints Cleaning van magnet — shows **352.606.2067** → excluded
- `p08` Clean Air Duct trailer + Tundra — shows **352-678-3306** → excluded
- `p09` Little Saints Grand Caravan rear window — shows **352-606-2067** → excluded

(The banner shot `banner.jpg` does show the shop's own email on their signage; the site does **not** publish an
email as a contact field — GBP phone only.)

## Facts — sourced vs. left out
- **Owner Chris** referenced factually only (from reviews: "Chris and his team," "Chris did a great job," "Big
  thanks to Chris"). **No owner-personality section** (Wilson's ban respected).
- **Services** all come from Ameriwrap's own storefront banners (in `shop.jpg` / `banner.jpg`) + reviews: car /
  truck / trailer / boat / bike / food-trailer wraps, fleet magnets, graphic design / logos / branding, signs,
  banners, window perf, vinyl, stickers, decals, plus caps / flyers / business cards. Racing stripes and the
  one-day-turnaround / durable-material / concept-to-mockup claims come straight from the reviews. Nothing invented.
- **"Made in the USA · owner-operated"** — verifiable from their own eagle-seal banner ("MADE IN THE USA").
- **Reviews** are the 5 manifest reviews, verbatim with light normalization (trimmed a stray line, fixed spacing,
  Amanda's long review lightly condensed keeping her words). First name + last initial (David has no surname in the
  GBP data, shown as "David"). No fabricated review cards. The divider pull-quote reuses Shawn G.'s real words verbatim.
- **Left OUT (could not verify / withheld):** street address (plus-code only — service-area shown instead), email
  as a contact field, founding year/history, license numbers, specific pricing, exact turnaround guarantees
  (described generically as "often one day," matching the reviews).

## Shared hard rules
noindex + DEMO comment; absolute og: URLs at the live domain with og:image (hero); mobile header standard
(brand ≤2 lines, call CTA flush right, icon-only ≤600px); **no fixed bottom call bar**; "Website by Wilson
Innovations" footer; longhand section padding; JSON-LD `Store` with aggregateRating 4.8/17 + Mon–Fri hours +
locality-level address (no street) + tel. No contact form.

## Verify
puppeteer-core + Edge at true 390 / 1440 / 1366×768 / 1440×900. Zero horizontal overflow at every width.
Full hero stack (badge → headline → sub → CTA pair → 4.8★ note) fits with NO scroll at both 1440×900 and
1366×768 folds, and in the first mobile viewport at 390. Every section, image and both folds viewed.
