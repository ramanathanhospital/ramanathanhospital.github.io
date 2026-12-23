# Assessment of Gemini's reply (2026-12-23)

Source: `docs/gemini-reply-2026-12-23.md` (a verbatim copy of the Google Doc "23-Dec-26 Website Design Brief").
Gemini's advice is weighed on its merits; nothing here is a decision until the owner says yes.
Verdicts: **Adopt** · **Adapt** (right idea, changed detail) · **Reject** (with the reason) · **Owner** (a fact or choice only the owner can make).

## Part 1: Design critique

| # | Gemini says | Verdict | Why |
|---|---|---|---|
| 1 | Keep A (noticeboard); add a bottom tab bar from C; heritage as one line plus the About page | **Adopt** | Matches our PWA plan. Tabs work in plain HTML/CSS with no JavaScript. |
| 1 | Doctors need specialty and qualification shown next to their timetable, not a bare grid | **Adopt** | A fair hole in A: patients look for "who treats thyroid/teeth" first. |
| 2 | Tamil by default at `/`, English at `/en/`, separate pages, a plain-link toggle, `hreflang` | **Adopt** (owner to confirm) | Most patients read Tamil first, and a URL-based toggle needs no cookies. |
| 2 | Numbers, times and phone numbers in Latin digits on Tamil pages | **Adopt** | This is how patients read them. |
| 2 | Leaflet URLs language-neutral (`/leaflets/<slug>/`), with a notice when no English version exists | **Adopt** | Keeps the permanent-URL rule intact. |
| 3 | Above the fold: masthead, date and last-updated line, two site cards each with Call / Directions / WhatsApp, then the bottom tabs | **Adopt** | A better layout than one shared action bar: the patient calls the site they just checked. |
| 3 | Every notice has `valid_from` / `valid_until`, expires at build time and in the browser, and states the date in words | **Adopt** | Non-negotiable, as Gemini says. The build will refuse a notice without an expiry. |
| 3 | Treat `today.json` as stale after 7 days | **Adapt: 24 hours** | A "today" status a week old is exactly the harm we want to avoid. Older than about a day → show the regular timetable with "call to confirm". |
| 4 | Leaflet page: title and summary first, Share/Print at top and bottom, timings strip at the **bottom** | **Adopt** | This corrects my brief, which put the timings strip near the top. |
| 4 | Tamil body text 19–20 px, line height 1.75–1.85, 60ch measure, red-flag boxes that survive B&W photocopying | **Adopt** | |
| 4 | Print stylesheet: A4, black on white, a masthead with the doctor's details and the reviewed date, URL/QR at the foot | **Adopt** | The QR is generated at build time as inline SVG, so no third-party service. |
| 5 | Trust: since 1951, full real qualifications, **TNMC registration number**, "reviewed by" on leaflets, a "no patient data stored" line | **Adopt, with a caution** | Gemini quoted a specific TNMC number for Dr K Prakash. **Not used until the owner confirms it.** Qualifications are written by the owner, not copied from Gemini ("MMED (FM)" vs the old site's "MMED (CMC)"). |
| 6 | Font stack `"Noto Sans Tamil", "Nirmala UI", "Tamil Sangam MN", system-ui`; weight 600 for Tamil bold; `rem` sizes; no justify or letter-spacing on Tamil | **Adopt** | |
| 6 | Tamil Open Graph tags plus a small preview image on every page | **Adopt** | WhatsApp previews are the first thing patients see. |
| 6 | Timetables stack into day cards below 600 px; CSS inlined | **Adopt** | |
| 7 | Common mistakes (ghost doctors, PDFs, non-dialling numbers, Maps iframes, fake urgency, two-site confusion, slow updates) | **Adopt** | These become checks in the build where possible (`tel:` links, no iframes). |
| 8 | Host the static site on **Cloudflare Pages** (Chennai edge, free, allows commercial use, includes cookie-free analytics); Hetzner only for the relay and `today.json` | **Adapt → Owner** | The reasoning matches mine (static host, VPS isolated). Cloudflare Pages vs GitHub Pages is a trade-off: Cloudflare is faster in India and bundles the analytics we approved, but adds a second account. The repo stays on GitHub either way, so it can switch later. Decide together with the GitHub-account question. |
| 9 | A git CMS suits rare edits (doctors, timetables, leaflets) but is too slow for a 7 a.m. "on leave today" notice. Use **Sveltia** with dropdowns and time pickers, validate every save in CI, and give notices a fast path from the clinic app | **Adopt** | The fast path is already S3 (Avantage pushes notices). CI validation (phone formats, time ranges, expiry, unique slugs) blocks a bad deploy. Sveltia's mobile form and field widgets are a good reason to prefer it, at the cost of a small Cloudflare Worker for the sign-in (free). |
| 10 | Light PWA; network-first with a 3 s timeout for Today, cache-first for leaflets; an offline banner instead of a stale "Open" badge; install hint only after repeat visits | **Adopt** | Counting visits uses `localStorage` on the phone only. It is not a cookie and never leaves the device. |

**Top recommendation #1** (one step posts a leave notice to the website and produces the WhatsApp text) belongs to Avantage (S3). The owner should raise it in the Avantage session.

## Part 2: Leaflets

Gemini found its earlier chat ("Tamil Medical Educational Literature Design", 2026-12-08) and the seven v2_Dec2026 PDFs in the owner's Google Drive. It converted all seven. Each file is saved in `content/leaflets/<slug>.md` with `status: draft`, and nothing is published until the doctor fills in `reviewed_by` / `reviewed_on`.

**Missing (Gemini did not invent them):** `bp-salt` (Hypertension & Salt) and `gdm-pregnancy`. Their PDFs were made inside Gemini and never saved to Drive. Attach them in Gemini, or upload them here.

**Clinical points for the doctor** (Gemini's notes, copied so nothing is lost; the owner decides each one):
- **diabetes-diet:** this is the 4-page v2, not the 8-page v3. Oil/ghee is 4–5 tsp/day here, while earlier drafts said 3 tsp.
- **insulin-guide:** the 40 IU vs 100 IU syringe warning was dropped. Check the Awiqli wording and the 28-day room-temperature guidance for Thanjavur summers.
- **diabetic-foot-care:** the stray caption "வெறுங்கால் நடை (இது அறிகுறி அல்ல…)" in section 3 can go.
- **hypoglycaemia-sick-day:** add a "check with your doctor before stopping any tablet" line above the sick-day table. Keep or drop glucagon and the soft-drink option?
- **diabetic-kidney-diet:** guava (high potassium) should move to the High/Avoid row. Add the CKD hypoglycaemia warning.
- **exercise-weight:** the BMI table uses the 2009 cut-offs, not the 2025 Asian Indian classification. The delayed-hypoglycaemia and SGLT2 hydration notes are missing.
- **abc-targets-checkup:** align the BP emergency threshold (180/110 here, 180/120 in the BP leaflet) and the home-BP routine across leaflets. Liver screening is missing. The guideline years could be updated.
- **All:** the cross-references "(4/7)" etc. become links to the other leaflets' pages. The `[IMAGE: …]` placeholders need simple drawings (SVG) or are dropped.

Gemini says it fixed Tamil vowel-sign errors from the PDF extraction. The owner should still read each page once in Tamil before publishing.
