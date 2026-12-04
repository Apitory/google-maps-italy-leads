# Google Maps Italy Leads

Scrape Google Maps for Italian local businesses — dentisti, idraulici, elettricisti, ristoranti, parrucchieri and more — with the emails and phone numbers from their own websites. Searches run in Italian with an Italian exit IP, so categories and addresses render the way a local buyer sees them.

Pull **contactable leads for Italian local businesses** — dentists, plumbers, electricians, restaurants, hair salons, car garages, physiotherapists, bakeries and more — straight from Google Maps, with the public contact details from each business's own website attached.

You get one structured record per business: **place data** (name, category, address, phone, website, rating, review count) **plus the contacts published on the business's website** — emails, phone numbers and social profile links. The input comes prefilled with an Italian-language search pack covering Roma, Milano, Napoli, Firenze, Torino, Bologna, Venezia and Verona, and the proxy country is prefilled to **IT**, so categories and addresses render in Italian, the way a local buyer sees them.

Built for **agencies that sell to Italian local businesses** — web design, local marketing, booking systems, review management — and for anyone building a prospect list of Italian trades and services with working contact details.

## Quickstart

Default input — eight Italian trades/services across eight cities; swap in your own terms and cities:

```json
{
  "searchTerms": [
    "dentista a Roma",
    "idraulico a Milano",
    "elettricista a Napoli",
    "ristorante a Firenze",
    "parrucchiere a Torino",
    "officina auto a Bologna",
    "fisioterapista a Venezia",
    "panetteria a Verona"
  ],
  "maxPlaces": 200,
  "extractContacts": true,
  "proxyCountry": "IT"
}
```

One trade + one city per term, written in Italian exactly as a local customer would type it into Maps. To cover several markets, duplicate the pack per city. To go deep on one trade (say, every dental practice in Roma), keep a single term and raise `maxPlaces`. Businesses are deduplicated by Google place ID across all terms, so overlapping terms never double-charge you.

**Italian search wording that works well on Maps:** `dentista` (dentist), `idraulico` (plumber), `elettricista` (electrician), `officina auto` (car workshop), `parrucchiere` (hair salon), `ristorante`, `fisioterapista` (physiotherapist), `panetteria` (bakery), `falegname` (carpenter), `avvocato` (lawyer), `impresa di pulizie` (cleaning company), `climatizzazione` (air conditioning).

## Use cases

- **Agency prospecting in Italy** — web design, local marketing and booking-system sellers building lists of Italian trades and services.
- **Italian-language outreach** — records rendered in Italian, with Italian contact pages (/contatti, /chi-siamo) detected.
- **City-by-city territory lists** — the prefilled pack covers Roma, Milano, Napoli, Firenze, Torino, Bologna, Venezia and Verona; duplicate it per city.
- **Market research** — ratings and review counts for any Italian local niche.

## Pricing (pay per event)

| Event | Price | When it is charged |
|---|---|---|
| Actor start | $0.00005 per GB of memory | Once, when the run starts |
| **Place scraped** | **$0.004 / business** | For every business record in the dataset |
| **Lead scraped** | **$0.10 / lead** | **Only** when the business's website yields at least one public email or phone (`contactFound: true`) |

No contact found → no lead charge. No website → no lead charge. You never pay the premium for an empty record.

## How it works

1. **Maps phase (browser).** For each search term, the Actor opens `google.com/maps/search/<term>` in Chromium through Apify Proxy (residential by default, exit IP pinned to Italy unless you change `proxyCountry`), dismisses the EU consent dialog if shown, scrolls the results feed and harvests every result card. It then navigates to each place page directly and reads the detail panel. Places are deduplicated by Google place ID across all search terms.
2. **Contact phase (plain HTTP, no browser).** For every business with a website, the Actor fetches the homepage plus up to 3 likely contact pages (discovered from the homepage's own links — `/contatti`, `/chi-siamo`, `/note-legali`, …) and extracts:
   - **emails** — `mailto:` links first, then a text pass with placeholder / image-filename / tracker-address filtering and light de-obfuscation (`name [at] domain [dot] com`);
   - **phones** — `tel:` links first, then a conservative text pass;
   - **social links** — Facebook, Instagram, LinkedIn, Twitter/X, YouTube profile URLs (share/intent/post URLs excluded).

   Websites shared by several locations (chains and franchises) are fetched once.

If Google serves its bot-detection "sorry" page for a search (rare through residential IPs), the Actor detects it, marks that term `BLOCKED_BY_GOOGLE` in the run metrics and finishes honestly with whatever it has — it does not crash or fabricate results.

## Inputs

| Input | Type | Default | Notes |
|---|---|---|---|
| `searchTerms` | string array | eight-term Italian pack (Roma / Milano / Napoli / Firenze / Torino / Bologna / Venezia / Verona) | One trade + one city per term, in Italian, typed exactly as in Google Maps. |
| `maxPlaces` | integer | `200` | Cap on unique businesses across all terms (max 1000). |
| `extractContacts` | boolean | `true` | Turn off for place data only (no lead events are charged). |
| `proxyGroup` | string | `RESIDENTIAL` | Apify Proxy group for the Maps browser phase. Residential is strongly recommended. |
| `proxyCountry` | string | `IT` | Exit-IP country. Prefilled to Italy; change only when retargeting the pack to another Italian-speaking market (CH). |
| `useApifyProxy` | boolean | `true` | Off only for local diagnostics. |

## Output — one record per business

| Field | Description |
|---|---|
| `name` | Business name. |
| `category` | e.g. "Dentista", "Ristorante" (renders in the exit IP's Google UI language — Italian with `proxyCountry: IT`). |
| `address` | Address as shown on Maps. |
| `phone` | Phone as shown on Maps (website phones are in `_contact.phones`). Every record with a Maps listing phone is callable even without a website hit. |
| `website` | Website URL listed on Maps, or `null`. |
| `rating` / `reviewsCount` | Rating and review count from Maps — your prioritisation signal (a 4.9-star practice with 600 reviews is a different prospect from a 3.9 with 12). |
| `mapsUrl` | Link to the place on Google Maps. |
| `featureId` | Maps feature id (`0x…:0x…`). |
| `placeId` | Google `ChIJ…` place id — the deduplication key. |
| `searchTerm` | Which search produced this business. |
| `contactFound` | `true` when the website yielded ≥ 1 email or phone (the **lead** condition). |
| `_contact` | `{ website, emails[], phones[], socialLinks[], pagesFetched[] }`, or `null` when the business has no website. |

A run summary (businesses found, websites visited, contact and email hit rates, per-search states such as `RENDERED` / `BLOCKED_BY_GOOGLE`) is stored in the key-value store record `metrics` and printed at the end of the run log.

### Sample record (real output)

From the pre-publish test run (`dentista a Roma`, 10-place cap): **10 businesses returned, 8 of them with a public contact found on their own website — an 80% contact rate** (7 with email). One of the 10, verbatim:

```json
{
  "name": "Studio dentistico Biodental - Dentista Roma Centocelle",
  "category": "Dentista",
  "address": "Largo dei Glicini, 5, 00172 Roma RM",
  "phone": "06 231 6431",
  "website": "http://www.biodentalroma.it/",
  "rating": 4.9,
  "reviewsCount": 597,
  "mapsUrl": "https://www.google.com/maps/place/Studio+dentistico+Biodental+-+Dentista+Roma+Centocelle/data=!4m7!3m6!1s0x132f6242776aaa0f:0x6c573ea39e833422!8m2!3d41.8795806!4d12.5704721!16s%2Fg%2F11f_c0bspv!19sChIJD6pqd0JiLxMRIjSDnqM-V2w?authuser=0&hl=it&g_ep=EgoyMDI2MTEyMy4wIJJjKgBIAVAD&rclk=1",
  "featureId": "0x132f6242776aaa0f:0x6c573ea39e833422",
  "placeId": "ChIJD6pqd0JiLxMRIjSDnqM-V2w",
  "searchTerm": "dentista a Roma",
  "contactFound": true,
  "_contact": {
    "website": "http://www.biodentalroma.it/",
    "emails": [
      "biodental.roma.lt@gmail.com",
      "biodentalconcadoro@gmail.com"
    ],
    "phones": [
      "062316431",
      "0690185391",
      "+390690185391",
      "+39062316431",
      "3920139453",
      "12269221003"
    ],
    "socialLinks": [],
    "pagesFetched": [
      "http://www.biodentalroma.it/"
    ]
  }
}
```

One of its listed phones (`12269221003`) is a text-derived fragment — an 11-digit VAT-style number picked up from the site text, not a phone — while the real numbers are the Maps phone `06 231 6431`, also present as `062316431` / `+39062316431`. Treat text-only phone fragments as unverified. The first record of the same run carried even noisier fragments (date strings like `20261220261202` among its phones) — Italian practice sites publish long number strings, so the text pass needs the usual caution. All ten records returned a rating with a review count this time (no `reviewsCount: null` quirk on this draw).

**Cost per lead, in plain numbers:** a 200-business run costs $0.80 in place events. At the test run's 80% contact rate, about 160 of those 200 would also carry the $0.10 lead charge ($16.00) — roughly $0.105 per usable lead, all-in. The lead charge applies only to businesses whose website yields a public contact. Every run's summary reports its actual hit rate, so you can price your client report or your resale list from real numbers, not promises.

## Run it on a schedule

Italian local businesses change details constantly. Run this Actor on a monthly schedule per trade and city, and diff the fresh list against the last one.

## FAQ

**Chains and multi-location businesses — do I get duplicates?** Two kinds, two answers. The *same location* surfaced by several of your search terms is deduplicated by Google place ID before anything is pushed or charged — you never pay twice for one business. *Different locations* of a chain are separate records on purpose: each location has its own phone, its own reviews and its own manager, and for local outreach the location is the buying unit. If several locations share one chain website, that site is fetched once and its public contact may appear on each location's record — filter by website domain if you want one row per chain.

**Do you charge for duplicates?** No. Deduplication by place ID happens before pushing and charging.

**What if a business has no website?** You get the place record (with the Maps phone, if listed) and pay only the $0.004 place event. For web-design agencies, those records are often the best prospects of all — a busy tradesperson with no website is a pitch waiting to happen.

**Can I use it from the API / n8n / Make / Zapier?** Yes — like every Apify Actor it runs via the Apify API and the official integrations. Send the input JSON, read the default dataset when the run finishes. Run it on a schedule to rebuild a city's trade list monthly and diff against last month's for new businesses and closed ones.

**Which countries are supported?** Anywhere Google Maps has listings. This pack is tuned for Italy (Italian terms, `proxyCountry: IT`, `/contatti` page discovery); for another Italian-speaking market, change the cities in the terms and the `proxyCountry` code to match (CH).

## Limitations (stated plainly)

- **DOM-based extraction.** Google Maps changes its markup regularly; the Actor leans on the most stable hooks available (`div[role="feed"]`, `data-item-id` attributes, the panel `h1`), but a field coming back `null` usually means a selector drifted, not that the data does not exist. Report it and it gets fixed.
- **Website fetching is plain HTTP.** A minority of sites block datacenter IPs or hide contacts behind JavaScript; those come back with empty `_contact` arrays and are **not** charged as leads.
- **Text-derived phones can include false positives.** `tel:`-link phones are reliable; treat text-only numbers as unverified.
- **Public data only — and your responsibility under Italian law.** The Actor collects contact details that businesses publish on Google Maps and on their own websites. It does not access private data. Business contact details published for commercial purposes are public data, but **cold outreach to Italian businesses is regulated** (Italian Privacy Code, D.Lgs. 196/2003 art. 130 — marketing emails generally require the recipient's consent; the email in a business's note legali is not consent to marketing mail). Use the output for research, enrichment and consented outreach, and take your own legal advice before running cold email campaigns in Italy.

## Support

Questions, trade-pack requests, or a field that came back empty? Contact: **support@apitory.com** — issues are answered publicly in the Actor's Issues tab whenever possible.

---

*If this Actor saved you a morning of manual list-building, please leave a review — it helps other Italian-market agencies find it.*

## More from Apitory

Same family, different cut:

- [Google Maps Contacts & Leads](https://github.com/Apitory/google-maps-contacts) — run it on Apify: https://apify.com/apitory/google-maps-contacts
- [Google Maps Home Services Leads](https://github.com/Apitory/google-maps-home-services-leads) — run it on Apify: https://apify.com/apitory/google-maps-home-services-leads
- [Google Maps Dentist Leads](https://github.com/Apitory/google-maps-dentist-leads) — run it on Apify: https://apify.com/apitory/google-maps-dentist-leads
- [Google Maps Lead Extractor for Spain](https://github.com/Apitory/leads-negocios-google-maps) — run it on Apify: https://apify.com/apitory/leads-negocios-google-maps
- [Google Maps Real Estate Lead Extractor](https://github.com/Apitory/google-maps-real-estate-leads) — run it on Apify: https://apify.com/apitory/google-maps-real-estate-leads
- [Google Maps Business Contacts for Germany](https://github.com/Apitory/firmen-kontakte-google-maps) — run it on Apify: https://apify.com/apitory/firmen-kontakte-google-maps
- [Google Maps Restaurant & Hospitality Leads](https://github.com/Apitory/google-maps-restaurant-leads) — run it on Apify: https://apify.com/apitory/google-maps-restaurant-leads
- [Google Maps Law Firm Leads](https://github.com/Apitory/google-maps-law-firm-leads) — run it on Apify: https://apify.com/apitory/google-maps-law-firm-leads
- [Google Maps Coffee Shop Leads](https://github.com/Apitory/google-maps-coffee-shop-leads) — run it on Apify: https://apify.com/apitory/google-maps-coffee-shop-leads
- [Google Maps Gym Leads](https://github.com/Apitory/google-maps-gym-leads) — run it on Apify: https://apify.com/apitory/google-maps-gym-leads
- [Google Maps Salon Leads](https://github.com/Apitory/google-maps-salon-leads) — run it on Apify: https://apify.com/apitory/google-maps-salon-leads
- [Google Maps Auto Repair Leads](https://github.com/Apitory/google-maps-auto-repair-leads) — run it on Apify: https://apify.com/apitory/google-maps-auto-repair-leads
- [Google Maps Vet Leads](https://github.com/Apitory/google-maps-vet-leads) — run it on Apify: https://apify.com/apitory/google-maps-vet-leads
- [Google Maps Hotel Leads](https://github.com/Apitory/google-maps-hotel-leads) — run it on Apify: https://apify.com/apitory/google-maps-hotel-leads
- [Google Maps France Leads](https://github.com/Apitory/google-maps-france-leads) — run it on Apify: https://apify.com/apitory/google-maps-france-leads

- [Google Maps No-Website Leads](https://github.com/Apitory/google-maps-no-website-leads) — run it on Apify: https://apify.com/apitory/google-maps-no-website-leads

Full catalogue: https://apitory.com · All Actors: https://apify.com/apitory · All projects: https://github.com/Apitory
