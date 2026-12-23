# Gemini's reply to the design brief (2026-12-23)

Verbatim copy of the Google Doc "23-Dec-26 Website Design Brief", saved so any agent can read it. My assessment is in `docs/gemini-review-2026-12-23.md`.

---

# **Part 1: Design Critique**
## **1. Direction A vs. B and C**
**Direction A ("The clinic noticeboard") is the right core, but steal two specific pieces from C and one tiny piece from B.**
  - **Keep from A:** The paper-like off-white surface, single-column hierarchy, zero hero image, large readable type, and putting today's status at the very top. For a caregiver on a ₹10,000 Android phone in Thanjavur trying to find out if Dr. Prakash is in before booking an auto, anything else is friction.
  - **Steal from C (Utility shell):** A sticky bottom navigation bar on mobile (இன்று / Today, மருத்துவர்கள் / Doctors, கையேடுகள் / Leaflets, தொடர்பு / Contact) built with plain HTML/CSS (position: sticky or fixed, zero JS). Older Android users understand bottom tabs from WhatsApp, PhonePe, and YouTube; they do **not** reliably tap a top-right hamburger icon (☰). Four plain text-plus-simple-SVG tabs cost \<1 KB and eliminate the navigation menu entirely.
  - **Steal from B (Heritage):** Do **not** put heritage above the fold, and do **not** load a serif web font. Instead, put a single quiet trust line in the masthead (1951 முதல் தஞ்சாவூரில் · Since 1951) and put the founder's story + one real archival photo of Visranthi on /about/. Heritage is proof of permanence, not a front door.
  - **What is wrong in A as proposed:** Showing doctors *only* as a printed timetable risks hiding *who* to see for *what* (e.g., diabetes vs. dental vs. infectious diseases). Each doctor needs a scannable one-line specialty + qualification directly paired with their schedule, not a raw grid where patients have to guess which doctor treats thyroid or teeth.
## **2. Language Strategy (Tamil vs. English, URLs, Toggle)**
  - **Default language: Tamil (**/**)**, with English at /en/. Never show an interstitial "Choose your language" modal—that adds an extra tap on every WhatsApp click and breaks link previews. If a patient opens a Tamil leaflet link from WhatsApp, it must land directly on Tamil.
  - **Separate routes, not one bilingual page.** Putting Tamil and English stacked on the same page doubles scroll length, confuses screen readers, breaks lang="ta" hyphenation/line-height rules, and makes WhatsApp link previews messy. Use /ta/ (or / for Tamil and /en/ for English) with clean 1-to-1 mirrored URLs and \<link rel="alternate" hreflang="ta|en"\>.
  - **Exception for Leaflets:** Most leaflets are Tamil-only right now. Keep leaflet URLs language-neutral (/leaflets/bp-salt/) or under /ta/leaflets/bp-salt/ with a clean fallback notice if an English version doesn't exist yet, rather than 404ing when someone taps the language toggle on a leaflet page.
  - **How the toggle works with zero cookies and zero JS:**
      - Make the toggle a plain \<a href="/en/..."\>English\</a\> (and \<a href="/ta/..."\>தமிழ்\</a\>) pinned in the top bar—large, bordered, high-contrast pill, not a tiny globe icon.
      - Because every internal link on /en/\* stays inside /en/\* and every link on /ta/\* stays inside /ta/\*, the user's language choice is naturally "remembered" for the entire session via URL structure—no cookies, no localStorage, no JS required.
      - If they return later via a bookmarked URL or PWA home-screen shortcut, they land back in the language of the page they bookmarked/installed.
      - **Crucial detail:** Keep numbers, phone numbers, timings (9:30 AM – 1:30 PM), and doctor names readable in Latin numerals even on the Tamil pages—Tamil patients read 9:30 AM and 94861 71643 faster than Tamil numerals.
## **3. The "Today" Screen (360 × 640 Above the Fold & Trustworthy "Doctor Away" Notices)**
On a 360 × 640 screen (real usable viewport inside Chrome/WhatsApp in-app browser is \~360 × 520 px), you only have room for **four things** above the fold. Anything else pushes the answer off-screen:
1.  **Compact masthead (\~48 px):** Hospital name (டாக்டர் ராமநாதன் மருத்துவமனை) + English toggle pill. No large logo banner, no tagline paragraph.
2.  **Date + Freshness stamp (\~28 px):** இன்று: புதன், 23 டிசம்பர் 2026 (Today's day & date in bold) + a subtle கடைசியாகப் புதுப்பித்தது: காலை 8:15 (Last updated timestamp from the JSON/build).
3.  **Today's status for the two sites (the hero content, \~260–300 px):** Two compact stacked cards—**Hospital (Trichy Road)** and **Memorial Clinic (East Main St)**—each showing:
      - Status badge (e.g., இன்று திறந்துள்ளது · காலை 9:30 – மதியம் 1:30 or இன்று விடுமுறை / டாக்டர் இல்லை)
      - Which doctors are on duty today at that site
      - Two full-width or side-by-side 48 px+ tap buttons right inside each site card: அழைக்க (Call) (tel:) and வழி (Directions) (plain Google Maps deep link) + one WhatsApp button. Do **not** make patients scroll to a separate Contact page to call the site they just checked.
4.  **Sticky bottom nav (\~56 px).**
**How to prevent a stale "doctor is away" notice from doing harm:**
  - **Mandatory expiry (**valid\_from** and **valid\_until** ISO dates/timestamps) on every notice.** This is non-negotiable. A notice like *"Dr. Prakash is on leave"* must **never** be an untimed text string that stays up for three weeks because everyone got busy.
  - **Auto-expire client-side (tiny \~1 KB inline script) AND at build time:** If now \> valid\_until, the notice disappears automatically and reverts to the regular timetable.
  - **Explicit date inside the notice copy:** Never allow vague words like "Today" or "Tomorrow" without the date. Force the format: 24 டிசம்பர் (வியாழன்): டாக்டர் கே. பிரகாஷ் விடுப்பில் உள்ளார். மீண்டும் 25 டிசம்பர் காலை 9:30 மணிக்கு. (Date + Doctor + When they return).
  - **Staleness degradation:** If the live today.json fetch fails or its updated\_at is older than 7 days, show a calm amber note: *"வழக்கமான நேர அட்டவணை காட்டப்படுகிறது — வருவதற்கு முன் அழைத்து உறுதிப்படுத்தவும்"* ("Showing regular hours — please call to confirm before visiting"). Never pretend a cached/static schedule is live.
## **4. Leaflet Page UX for Older Users from WhatsApp**
  - **First 200 px must deliver the value, not hospital branding:** When a 65-year-old taps a WhatsApp link, they want to confirm they opened the right thing immediately. Put:
      - Compact top bar with back-to-leaflets link + hospital name
      - Large Tamil title (26–28 px, bold) + 1-sentence summary in plain Tamil
      - **Action bar right under the title AND repeated at the bottom:** WhatsApp-இல் பகிர்க (\[https://wa.me/?text=\](https://wa.me/?text=)... with title + permanent URL) and அச்சிடு (Print) (window.print()). Do **not** bury Share/Print at the bottom only.
  - **Do NOT put the full hospital timings strip at the top of a leaflet.** Put a slim 1-line clinic footer/timings strip at the **bottom** of the leaflet (after the medical content), with a tap-to-call button. Putting timings above the leaflet pushes the medical advice down and makes patients think they landed on the wrong page.
  - **Typography & reading level:**
      - Base size 19–20 px for Tamil body text (1.1875rem–1.25rem), line-height 1.75–1.85 (Tamil vowel signs above and below the baseline collide at 1.4–1.5).
      - Max line width 60ch (\~640 px on desktop), short paragraphs (2–3 lines max), generous vertical spacing between sections (28–32 px).
      - Red-flag emergency boxes (உடனே மருத்துவமனைக்குச் செல்லவும் / 108) must have a high-contrast left border + clear icon/text label (never color alone, so they survive B\&W photocopying).
  - **Illustrations:** Keep them minimal, flat SVG or compressed WebP (\<15–20 KB each) only where visual comprehension beats prose (e.g., the 9-inch plate, hand portion measures, insulin injection sites, sitting BP posture). Always provide full Tamil text alongside so the page still works at 0 images on 2G.
  - **Print stylesheet (**@media print**):**
      - Hide navigation bar, Share/Print buttons, language toggle, and background tints.
      - Force pure black text on white (\#000 on \#fff), 11 pt Tamil body (line-height: 1.55), A4 page size with 12 mm margins.
      - Add break-inside: avoid on tables and warning boxes so a callout never splits mid-sentence across two pages.
      - Print a compact **hospital masthead** at the top of page 1 (Hospital name, Dr. K. Prakash, MD (Physician), MMED (FM), PG Dip, both Thanjavur addresses, phone numbers, and reviewed\_by + reviewed\_on date) and a tiny URL/QR at the bottom so printed handouts always lead back to the live page.
## **5. Real Trust Signals (Zero Fluff)**
Skip star ratings, "10,000+ happy patients", stock photos, and generic mission statements. For a Thanjavur family hospital, real trust comes from **specificity and verifiability**:
1.  **Continuity & lineage:** *"1951 முதல் தஞ்சாவூரில் — டாக்டர் என். ராமநாதன் நிறுவியது"* plus one genuine archival photo of the original building / Visranthi on /about/.
2.  **Verifiable doctor credentials:** Full real qualifications (e.g., MD (Physician), MMED (FM), PG Dip), **TNMC Registration Number** (e.g., TNMC Reg. 103466 for Dr. K. Prakash), and actual specialty focus—no inflated titles.
3.  **Clinical authorship on every leaflet:** *"மருத்துவ சரிபார்ப்பு: டாக்டர் கே. பிரகாஷ் · டிசம்பர் 2026"* + guideline sources at the bottom (ADA 2026, KDIGO 2024, ISH 2026). Patients and referring doctors immediately recognize real clinical authorship vs. WhatsApp forwards.
4.  **Honest operational transparency:** Real phone numbers (landline + mobile/WhatsApp), clear landmarks in directions (*"next to Bank of Baroda, East Main St"*), and an explicit *"இன்று விடுமுறை"* notice when away—nothing builds more trust than a site that actually tells you **not** to waste a trip.
5.  **No dark patterns:** Clear statement on /about/ or footer: *"இணையதளத்தில் நோயாளி விவரங்கள் எதுவும் சேமிக்கப்படுவதில்லை"* (No patient data is stored on this website).
## **6. Performance & Accessibility Changes (Especially for Tamil)**
  - **System fonts for Tamil — mostly right, with one big caveat:** Android ships Noto Sans Tamil, iOS ships Tamil Sangam MN, and Windows ships Nirmala UI. That saves 150–300 KB and is the right call for a \<100 KB budget. **However**, Tamil Sangam MN and Nirmala UI have noticeably different cap heights and line metrics than Noto Sans Tamil, and bold weights in system Tamil fonts can look muddy at 700.
      - **Fix:** Set font-family: "Noto Sans Tamil", "Nirmala UI", "Tamil Sangam MN", system-ui, sans-serif; with line-height: 1.8, font-weight: 600 (not 700/800) for Tamil headings/bold, and test on a real budget Android phone (e.g., Redmi/Samsung A-series) with Android system font size set to **Largest**.
  - **Never use **px** for font sizes or fixed container heights:** Use rem everywhere (html { font-size: 100%; }, body 1.125rem–1.25rem) so when an older user turns up Android's system font scale, the layout scales cleanly without clipping text inside fixed-height cards or buttons.
  - **Avoid **text-align: justify** and **letter-spacing** on Tamil:** Justifying Tamil creates ugly gaps; non-zero letter-spacing breaks Tamil ligatures/glyph shaping (கொ, கை, க்ஷ) in several Android WebViews (especially WhatsApp's in-app browser).
  - **WhatsApp in-app browser & Open Graph tags:** Most patients open links inside WhatsApp first. Every page (especially every leaflet) **must** have clean \<meta property="og:title"\> and \<meta property="og:description"\> in Tamil (under 110 characters) and a tiny static OG image (\<40 KB), or WhatsApp link previews will look broken/generic.
  - **Table responsiveness:** Do not shrink weekly timing tables or food exchange tables horizontally on mobile. Stack them into day-by-day cards or definition lists (\<dl\>) below 600 px—horizontal scrolling tables fail older users.
  - **100 KB budget check:** Keep CSS inlined in \<head\> (\<12 KB minified) so there is zero render-blocking external stylesheet round-trip on slow 3G.
## **7. Common Mistakes on Indian Clinic Websites to Avoid**
1.  **Stale "Today" timings and ghost doctors:** Listing visiting consultants who left two years ago or forgetting to update festival/Sunday hours.
2.  **PDFs as the primary mobile experience:** Pinch-zooming a 2-column A4 PDF on a 5.5" screen inside WhatsApp is miserable. (Your move to HTML leaflets solves this—keep PDF only as an optional download or via @media print.)
3.  **WhatsApp/Call buttons that don't actually dial or prefill:** Phone numbers written as plain text or images instead of \<a href="tel:+919486171643"\>, or WhatsApp links without a prefilled Tamil/English prompt.
4.  **Heavy embedded Google Maps iframes:** An embedded Maps iframe alone downloads 400–800 KB of JS/tiles and stalls 3G. Your plain Google Maps deep link (\[https://maps.google.com/?q=\](https://maps.google.com/?q=)...) is much better—just make sure it uses the exact verified Google Place link, not a fuzzy address string.
5.  **WhatsApp-forward aesthetic & fake urgency:** Marquee scrolling red banners, flashing "Book Now\!" popups, auto-playing clinic videos, or unverified claims ("100% cure for diabetes").
6.  **Desktop-first two-site confusion:** Burying which doctor is at Trichy Road vs. East Main Street so a patient shows up at the wrong branch at 5:30 PM.
7.  **Unmaintained WordPress/Jekyll setups:** If updating a holiday takes more than 60 seconds on a phone, it won't happen.
## **8. Hosting: GitHub Pages vs. Hetzner VPS + Cloudflare**
**Choose GitHub Pages (or Cloudflare Pages) for the public static site, and keep the Hetzner VPS strictly for the future booking relay / clinic API.**
Why:
  - **Zero-IT-staff reliability:** A small hospital with no sysadmin should never have its public phone numbers and timings go down because an Ubuntu apt upgrade broke Nginx, a Certbot SSL cert failed to renew, or disk space filled up with logs on a VPS. GitHub Pages (or Cloudflare Pages) gives you global CDN edge caching in India (Chennai/Mumbai PoPs via Cloudflare), automatic TLS, DDoS protection, and 99.99% uptime for **₹0/month**.
  - **Blast-radius isolation:** When you later build the booking relay or live today.json push on Hetzner, if the VPS reboots or needs maintenance, the hospital website and all patient leaflets stay 100% online.
  - **Recommended architecture:**
      - Static site + leaflets: **GitHub repo → Cloudflare Pages** (slightly better than GitHub Pages for India because Cloudflare's Chennai edge PoP serves Thanjavur in \~20–40 ms, supports clean redirects, and includes free cookie-free Web Analytics).
      - Dynamic today.json (Phase 3) and booking requests (Phase 4): Hosted on the Hetzner VPS behind Cloudflare (e.g., api.ramanathanhospital.in/today.json) with Cache-Control: max-age=60, stale-while-revalidate=300, or pushed directly to the repo/Cloudflare R2 from your clinic app.
## **9. Owner Editing: Is a Git-Based CMS the Right "Settings Page"?**
**Honest answer: It's workable for editing leaflets and doctor bios once a month, but it is the WRONG UX for a busy doctor posting a 7:30 AM "I'm on leave today" notice.**
  - **Where Sveltia CMS (prefer Sveltia over Pages CMS—it's actively maintained, lightweight, single-file, and has much better mobile UI) works well:** Editing doctors, regular weekly timetables, addresses, and patient leaflets. Those change rarely and benefit from Git history + PR/commit auditability.
  - **Where a Git CMS fails:** At 7:15 AM when a doctor has an emergency or conference, logging into GitHub OAuth + 2FA, navigating a CMS form, saving a commit, and waiting 60–90 seconds for a rebuild is too much friction. They will skip it and just post on WhatsApp status—which kills your core habit (*"patients check the site to see if the doctor is in today"*).
  - **How to fix it & prevent bad publishes:**
    1.  **Schema validation in CI (GitHub Actions) before deploy:** Every commit runs a strict build check (Zod/JSON Schema or Python script) that **blocks deployment** if:
          - Any phone number doesn't match ^\[6-9\]\\d{9}$ or Thanjavur landline ^04362-\\d{6}$
          - Any time range is invalid (end \<= start or malformed)
          - A notice is missing valid\_until or has valid\_until in the past
          - A leaflet is missing slug, title\_ta, or has duplicate slugs
    2.  **Structured fields, never free-text YAML:** In Sveltia CMS, configure dropdowns for days (Mon–Sat), sites (hospital, clinic), and time pickers—never let the owner hand-edit raw YAML or Markdown tables for schedules.
    3.  **Fast path for "Today" notices (Phase 3):** Since you already have a clinic app / records workflow (and a WhatsApp notice workflow), push today.json from a 1-tap button inside your clinic tool (or a tiny PIN-protected single-purpose form on your VPS) that updates today.json in \<2 seconds *and* generates the matching WhatsApp status text at the same time—enter the leave once, update both WhatsApp and the website together.
## **10. PWA Strategy: Right for This Audience?**
**Yes, a lightweight PWA is a good fit—with one major caveat: do NOT rely on a Service Worker to cache the "Today" screen aggressively, and do NOT expect older Thanjavur patients to install it on their own.**
  - **Reality check on adoption:** Most older patients will *never* intentionally install a PWA from a browser menu; they will keep tapping links from WhatsApp. The real PWA users will be **caregivers** (adult children) and **regular diabetes/thyroid patients** who visit every 1–3 months. That's still worth supporting because adding a manifest.json + tiny Service Worker costs \<3 KB.
  - **How to prompt without nagging:**
      - Never show an install banner on the first visit or on a leaflet page.
      - Only show a quiet, dismissible inline card at the bottom of the **Home ("Today")** screen *after* the user has visited at least twice (or via a static "Add to Home Screen / முகப்புத் திரையில் சேர்க்க" link in the footer) using the native beforeinstallprompt event on Android Chrome, with a simple 1-line Tamil explanation: *"இன்றைய மருத்துவமனை நேரத்தை எளிதாகப் பார்க்க முகப்புத் திரையில் சேர்க்கவும்."*
  - **How to stop an offline PWA from showing wrong timings (critical):**
      - **Leaflets & static assets (**/leaflets/\***, CSS, icons):** Use **Stale-While-Revalidate** or **Cache-First**—leaflets are safe to read offline on a bus or in a waiting room.
      - **Home ("Today") and **today.json**:** Use **Network-First with a short timeout (3 seconds)**.
      - **Offline honesty rule:** If the network fetch fails (device is offline), **never** silently display yesterday's "Open today" badge as if it's live. Instead, hide the live status badge and show a clear banner: *"இணைய இணைப்பு இல்லை — வழக்கமான நேர அட்டவணை மட்டும் காட்டப்படுகிறது. வருவதற்கு முன் அழைத்து உறுதிப்படுத்தவும்: 94861 71643."* (Offline — showing regular timetable only; call to confirm). And never cache a notice past its valid\_until timestamp—check Date.now() against valid\_until even when offline.
## **Top 5 Recommendations (In Order of Importance)**
1.  **Unify the "Today" leave/timing notice with your WhatsApp workflow (single source of truth with mandatory expiry).** A static site with stale timings is worse than no site. Build the today.json schema with mandatory valid\_until timestamps from Day 1, and design the update flow so posting a leave notice updates the website and generates the Tamil WhatsApp text in one step—otherwise the website will drift out of date within two months.
2.  **Default to Tamil (**/**) with a zero-JS URL-based toggle to **/en/**, mobile bottom navigation, and immediate Call + Directions buttons inside each site card on the Home screen.** Eliminate every unnecessary tap between a WhatsApp click and calling the right branch (Trichy Road vs. East Main Street).
3.  **Enforce strict CI schema validation on all YAML data files and leaflet frontmatter.** Before any Sveltia CMS commit deploys, automatically validate phone numbers, time ranges, notice expiry dates, and permanent leaflet slugs so a rushed edit on a phone can never publish a broken number or blank schedule.
4.  **Engineer the leaflet template for both 3G WhatsApp reading and A4 black-and-white clinic printing.** Use 19–20 px system Tamil fonts (line-height: 1.8, zero letter-spacing), Tamil Open Graph metadata for crisp WhatsApp link cards, top-and-bottom Share/Print actions, and a dedicated @media print stylesheet that turns every web leaflet into a clean, branded handout.
5.  **Host the static site on Cloudflare Pages (free, Chennai edge PoP, zero maintenance) and isolate future dynamic features on the Hetzner VPS.** Keep the public site indestructible and sub-50 KB; use the VPS only for today.json / booking requests later, with Network-First caching and an explicit "offline — call to confirm" fallback in the PWA.
# **Part 2: The Patient Leaflets**
### **Sources Checked & Missing Leaflets (Plain Disclosure)**
  - **Conversation found:** Tamil Medical Educational Literature Design (2026-12-08).
  - **Files retrieved in full:** All **7 complete **v2\_Dec2026** Tamil PDFs** saved in your Google Drive (created 9 Dec 2026) — covering Diet, Insulin, Foot Care, Hypoglycaemia & Sick-Day, Diabetic Kidney Diet, Exercise & Weight, and ABC Targets & Annual Checkup. I have converted all 7 below, preserving the exact medical content while fixing PDF Tamil vowel-sign extraction glitches and Markdown formatting.
  - **Not available here (not invented or reconstructed from memory):**
    1.  **Brochure \#9 — Blood pressure and salt (**Hypertension\_Salt\_2026\_Tamil\_Dr\_Prakash.pdf**)**: Created inside the sandbox of Tamil Medical Educational Literature Design, not uploaded to Google Drive; the chat transcript only retains brief summaries, not the full Tamil body text.
    2.  **Brochure \#8 — Gestational diabetes (**GDM\_Pregnancy\_Diabetes\_2026\_Tamil\_Dr\_Prakash.pdf**)**: Same—only summarized in the chat transcript, not in Drive.
    3.  **v3 8-page expanded **Diabetes\_Diet** (**DRH-KP-01**)** and **v3 **Hypoglycaemia\_SickDay** (**DRH-KP-02**)**: Only the v2\_Dec2026 PDFs are in Drive.
Attach the **BP & Salt** and **GDM** PDFs (and the 8-page v3 Diet PDF if you want that version instead of v2) in a follow-up message and I will convert them in the exact same format.
### **1. Diabetes Diet (diabetes-diet)**
``` Unset
---
slug: diabetes-diet
lang: ta
title_ta: "நீரிழிவுக்கு ஏற்ற உணவு முறை"
title_en: "Diet for Diabetes"
topic: "Diabetes"
summary_ta: "காய்கறி பாதி தட்டு, சாதம் கால் தட்டு, புரதம் கால் தட்டு என்ற எளிய தட்டு முறையால் பட்டினியின்றி சர்க்கரையைக் கட்டுக்குள் வைப்பதற்கான வழிகாட்டி."
reviewed_by: ""
reviewed_on: ""
source: "PDF: Diabetes_Diet_2026_Tamil_Dr_Prakash_v2_Dec2026.pdf | chat: Tamil Medical Educational Literature Design (2026-12-08)"
---

**காய்கறி பாதி தட்டு · சாதம் கால் தட்டு · புரதம் கால் தட்டு**

பட்டினி இருக்கத் தேவையில்லை. எதை, எவ்வளவு, எப்போது சாப்பிடுகிறோம் என்பதைச் சரி செய்தாலே சர்க்கரை கட்டுக்குள் வரும்.

## 1. தட்டு முறை

[IMAGE: Balanced diabetes plate showing half plate vegetables, quarter plate rice/tiffin, and quarter plate protein]

படத்தில் சாதமும் சப்பாத்தியும் ஒரே தட்டில் உள்ளன. நீங்கள் ஏதாவது ஒன்றை மட்டும் எடுக்கவும்.

- **பாதி தட்டு — காய்கறி:** பொரியல், கூட்டு, கீரை, சாலட் (வெள்ளரி, கேரட், முட்டைகோஸ், பீன்ஸ், அவரை, கத்தரி, புடலை, சுரைக்காய்).
- **கால் தட்டு — சாதம் அல்லது டிபன்:** 1 கப் சாதம், அல்லது 2 சப்பாத்தி, அல்லது 2–3 இட்லி. **இரண்டு வகையைச் சேர்த்துச் சாப்பிட வேண்டாம்.**
- **கால் தட்டு — புரதம்:** பருப்பு, சுண்டல், முட்டை, மீன், தோல் நீக்கிய கோழி, பனீர், தயிர்.
- **குடிக்க:** தண்ணீர் அல்லது மோர். **இனிப்பு பானம் வேண்டாம்.**

## 2. அளவு — உங்கள் கையே அளவுகோல்

[IMAGE: Five hand portion guides — palm, fist, cupped hand, thumb, fingertip]

- **உள்ளங்கை:** மீன், கோழி, பனீர் — ஒரு வேளைக்கு அதிகபட்சம்
- **மூடிய கை:** சமைத்த சாதம் / தானியம் — 1 கப்
- **குவித்த கை:** சுண்டல் அல்லது பழத் துண்டுகள் — ½ கப்
- **கட்டைவிரல்:** நட்ஸ் / வறுத்த கடலை — 15 கி (சுமார் 10 பாதாம்)
- **விரல் நுனி:** எண்ணெய் / நெய் — 1 டீஸ்பூன்

## 3. அரிசி — எந்த வகை?

[IMAGE: Four rice and millet bowls comparing white rice, parboiled rice, red/hand-pounded rice, and millets]

- **வெள்ளை அரிசி:** குறைவாக
- **புழுங்கல் அரிசி:** அளவோடு
- **சிவப்பு / கைக்குத்தல் அரிசி:** நல்லது
- **சிறுதானியம் (தினை, வரகு, சாமை):** நல்லது

**எந்த அரிசியானாலும் அளவுதான் முக்கியம்:** ஒரு வேளைக்கு மூடிய கை அளவு (1 கப்).

## 4. பழம் சாப்பிடுங்கள் — சாறு வேண்டாம்

[IMAGE: Comparison showing whole fruit recommended vs. fruit juice avoided]

- **ஒரு நாளைக்கு 1–2 பழம்:** கொய்யா, ஆரஞ்சு, ஆப்பிள், பப்பாளித் துண்டுகள். **உணவுடன் அல்ல, இடைவேளையில்.**
- **மாம்பழம், பலா, சப்போட்டா, வாழைப்பழம், திராட்சை:** பாதி அளவு மட்டும், எப்போதாவது.
- **வேண்டாம்:** பழச்சாறு, மில்க் ஷேக், பேரீச்சை, உலர் திராட்சை.
- சிறுநீரகப் பாதிப்பு இருந்தால், பழத் தேர்வை சிறுநீரக உணவு கையேடு (5/7)-இல் பார்க்கவும்.

## 5. உணவுப் பட்டியல் — எதை எவ்வளவு

| தாராளமாக | அளவோடு | தவிர்க்கவும் |
| --- | --- | --- |
| எல்லா காய்கறிகள், கீரைகள் | சாதம், சப்பாத்தி, இட்லி, தோசை | சர்க்கரை, வெல்லம், தேன், கருப்பட்டி |
| வெள்ளரி, தக்காளி, முட்டைகோஸ் | பொங்கல், உப்புமா, கேழ்வரகு | இனிப்பு, பாயசம், கேக் |
| சுரைக்காய், புடலை, பாகற்காய் | உருளை, சேனை, சேப்பங்கிழங்கு | பழச்சாறு, குளிர்பானம் |
| முருங்கைக்காய், வெங்காயம் | பழங்கள் (1–2 / நாள்) | மைதா, பிஸ்கட், பேக்கரி பொருட்கள் |
| மோர், எலுமிச்சை நீர் | பால், தயிர் (2 கப் / நாள் வரை) | வடை, பஜ்ஜி, சிப்ஸ், பொரித்தவை |
| சர்க்கரை இல்லாத காபி / டீ | நட்ஸ், எண்ணெய், நெய் | டால்டா / வனஸ்பதி |

**வெல்லம், தேன், நாட்டுச் சர்க்கரை, கருப்பட்டி — எல்லாமே சர்க்கரைதான்.** "சுகர் ஃப்ரீ" பிஸ்கட், இனிப்புகளிலும் மைதா, எண்ணெய் உண்டு.

## 6. புரதம் — ஒரு பங்கு = இவற்றில் ஏதாவது ஒன்று

| உணவு | ஒரு பங்கு |
| --- | --- |
| சமைத்த பருப்பு / சாம்பார் பருப்பு | ¾ கப் |
| சுண்டல் (கொண்டைக்கடலை, பாசிப்பயறு, காராமணி) | ½ கப் |
| முட்டை | 1 |
| மீன் / தோல் நீக்கிய கோழி | 30 கி |
| பனீர் | 30 கி |
| கொழுப்பு நீக்கிய பால் / தயிர் | 150 மி.லி. |

- **ஒவ்வொரு வேளையிலும் 1–2 பங்கு புரதம் சேர்க்கவும்.**
- பால், தயிரில் இயற்கையான சர்க்கரை (லாக்டோஸ்) உண்டு — ஒரு நாளைக்கு 2 கப் வரை போதும்.
- மீன், கோழி: குழம்பாக அல்லது குறைந்த எண்ணெயில்; வறுவல், பிரியாணி எப்போதாவது.
- சிறுநீரகப் பாதிப்பு இருந்தால் புரத அளவை மருத்துவர் சொல்வார் (5/7).

## 7. ஒரு நாள் மாதிரி உணவு அட்டவணை

| நேரம் | உணவு |
| --- | --- |
| காலை 7:00 | சர்க்கரை இல்லாத காபி / டீ |
| காலை 8:00 | 2–3 இட்லி அல்லது 2 தோசை + சாம்பார் + சட்னி; அல்லது காய்கறி உப்புமா / கேழ்வரகு தோசை |
| காலை 11:00 | 1 பழம் (கொய்யா / ஆரஞ்சு) அல்லது ஒரு டம்ளர் மோர் |
| மதியம் 1:00 | 1 கப் சாதம் + பருப்பு / சாம்பார் + 2 வகை காய்கறி + கீரை + மோர். அசைவம்: மீன் / கோழிக் குழம்பு (வறுவல் அல்ல) |
| மாலை 4:30 | ½ கப் சுண்டல் அல்லது 15 கி வறுத்த கடலை + சர்க்கரை இல்லாத டீ |
| இரவு 8:00 | 2 சப்பாத்தி அல்லது 2–3 இட்லி + காய்கறி குருமா; அல்லது தினை / வரகு உப்புமா |

## எளிய பழக்கங்கள்

- **தினமும் ஒரே நேரத்தில் சாப்பிடவும்.**
- **சாப்பிட்ட பின் 10–15 நிமிடம் நடக்கவும்.**
- **உப்பு:** ஒரு நாளைக்கு 1 டீஸ்பூன் (5 கி) — எல்லா சமையலும் சேர்த்து.
- **எண்ணெய் / நெய்:** ஒரு நாளைக்கு 4–5 டீஸ்பூன் வரை.

## மாத்திரை / இன்சுலின் எடுப்பவர்கள்

கிளிமிபிரைடு, கிளிக்லைசைடு போன்ற மாத்திரை அல்லது இன்சுலின் எடுப்பவர்கள் **உணவைத் தவிர்க்கக் கூடாது; தாமதிக்கவும் கூடாது.** சர்க்கரை திடீரெனக் குறையலாம்.

## தாழ்வு சர்க்கரை (70 mg/dL-க்குக் கீழ்) — உடனே செய்ய வேண்டியது

வியர்வை, நடுக்கம், படபடப்பு, தலைசுற்றல் வந்தால்: **15 கிராம் குளுக்கோஸ் = 3 நிறைந்த டீஸ்பூன் (அல்லது 4 தட்டையான டீஸ்பூன்) குளுக்கோஸ் / சர்க்கரையை நீரில் கலந்து குடிக்கவும்.** 15 நிமிடம் கழித்து மீண்டும் சோதிக்கவும்; இன்னும் 70-க்குக் கீழ் என்றால் மீண்டும் ஒருமுறை. சரியானதும் சிறு உணவு சாப்பிடவும்.

**மயக்க நிலையில் வாயில் எதுவும் கொடுக்காதீர் — பக்கவாட்டில் படுக்க வைத்து 108 அழைக்கவும்.**

## இவை இருந்தால் உடனே மருத்துவமனையை அழைக்கவும்

- சர்க்கரை அடிக்கடி 70-க்குக் கீழ், அல்லது தொடர்ந்து 300-க்கு மேல்
- காரணமின்றி எடை குறைதல், அதிக தாகம், அடிக்கடி சிறுநீர்
- வாந்தி அல்லது சாப்பிட முடியாத நிலை (நோய் நாள் விதிகள் — 4/7)

ஆதாரம்: ADA Standards of Care 2026; RSSDI-ESI பரிந்துரைகள்; ICMR-NIN இந்தியர்களுக்கான உணவு வழிகாட்டி 2024. இது பொதுவான வழிகாட்டி — உங்கள் மருத்துவர் குறிப்பிட்ட அளவுகளையே பின்பற்றவும்.
```
**For the doctor to check (**diabetes-diet**):**
  - This is the 4-page v2\_Dec2026 PDF from Drive (not the 8-page v3 expanded edition with full fruit/veg/protein/fat exchange lists built later in chat).
  - Daily oil/ghee limit says 4–5 டீஸ்பூன் here (earlier v1/v3 draft used 3 டீஸ்பூன் / ½ litre per person per month)—confirm which figure you want on the website.
  - Cross-references (5/7) and (4/7) should be converted into web links to /leaflets/diabetic-kidney-diet/ and /leaflets/hypoglycaemia-sick-day/.
### **2. Insulin Guide (insulin-guide)**
``` Unset
---
slug: insulin-guide
lang: ta
title_ta: "இன்சுலின் — பயமின்றிப் பயன்படுத்த"
title_en: "Using Insulin Safely"
topic: "Diabetes"
summary_ta: "இன்சுலின் பற்றிய தவறான நம்பிக்கைகள், வகைகள், பேனா ஊசி போடும் 6 படிகள், இடம் மாற்றம் மற்றும் சேமிப்பு முறைகள்."
reviewed_by: ""
reviewed_on: ""
source: "PDF: Insulin_Guide_2026_Tamil_Dr_Prakash_v2_Dec2026.pdf | chat: Tamil Medical Educational Literature Design (2026-12-08)"
---

**சரியான அளவு · சரியான நேரம் · சரியான இடம்**

இன்சுலின் "கடைசி மருந்து" அல்ல. சர்க்கரையைக் கட்டுக்குள் வைக்கும் பாதுகாப்பான வழி. உடல் தானே சுரக்கும் இன்சுலினைப் போலவே இதுவும் வேலை செய்கிறது.

## 1. தவறான நம்பிக்கைகளும் உண்மைகளும்

| நம்பிக்கை | உண்மை |
| --- | --- |
| "இன்சுலின் கிட்னியைக் கெடுக்கும்" | இல்லை. கட்டுப்படாத சர்க்கரைதான் கிட்னியைக் கெடுக்கும். இன்சுலின் கிட்னியைப் பாதுகாக்கிறது. |
| "இது ஒரு ரசாயனம்" | உடலின் சொந்த இன்சுலினைப் போலவே தயாரிக்கப்படுகிறது. ஆவின் பால் பாக்கெட்டில் வந்தாலும் பசும்பால்தானே — அது போலத்தான். |
| "ஒருமுறை போட்டால் வாழ்நாள் முழுவதும்" | சிலருக்குச் சர்க்கரை கட்டுக்குள் வந்ததும் அளவைக் குறைக்கலாம் அல்லது மாத்திரைக்குத் திரும்பலாம். இதை மருத்துவர் முடிவு செய்வார். |
| "உடலின் சொந்த இன்சுலின் நின்றுவிடும்" | நிற்காது. சர்க்கரை குறைவதால் கணையத்தின் சுமை குறைகிறது. |
| "ஊசி மிகவும் வலிக்கும்" | பேனா ஊசி 4–5 மி.மீ. நீளம்தான். பெரும்பாலோருக்கு லேசான உணர்வு மட்டுமே. |

## 2. இன்சுலின் வகைகள்

| வகை | உதாரணங்கள் | எப்போது போடுவது |
| --- | --- | --- |
| வேகமானது (தெளிவானது) | Actrapid, Huminsulin R; Novorapid, Humalog, Apidra, Fiasp | Actrapid / R: உணவுக்கு 30 நிமிடம் முன்; மற்றவை: உணவுக்கு 0–15 நிமிடம் முன் (Fiasp: சாப்பிடத் தொடங்கும் போது) |
| நடுத்தரம் (கலங்கலானது) | Insulatard, Huminsulin N (NPH) | மருத்துவர் சொன்ன நேரத்தில்; போடும் முன் உருட்டிக் கலக்கவும் |
| நீண்ட நேரம் (தெளிவானது) | Lantus, Basalog, Glaritus, Toujeo, Tresiba | தினமும் ஒரே நேரத்தில், ஒருமுறை |
| கலவை (கலங்கலானது) | Mixtard 30, Huminsulin 30/70, NovoMix 30, Humalog Mix 25 / 50 | காலை, இரவு உணவுக்கு முன்; உருட்டிக் கலக்கவும் |
| கலவை (தெளிவானது) | Ryzodeg 70/30 | முக்கிய உணவுடன் (1 அல்லது 2 முறை) |
| வாரம் ஒருமுறை | Awiqli | வாரத்தின் ஒரே நாளில் |

## 3. பேனா ஊசி போடும் முறை — 6 படிகள்

[IMAGE: Six-step visual guide for injecting with an insulin pen]

1. **கைகளைக் கழுவவும்.** கலங்கலான இன்சுலின் என்றால் பேனாவை உள்ளங்கைகளுக்கு இடையில் 10 முறை உருட்டி, 10 முறை மேலும் கீழும் சாய்க்கவும். **குலுக்க வேண்டாம்.**
2. **புதிய ஊசியைப் பொருத்தவும்.** ஒவ்வொரு முறையும் புதிய ஊசி.
3. **2 யூனிட் திருப்பி, ஊசியை மேல் நோக்கி வைத்து அழுத்தவும்;** ஒரு துளி வர வேண்டும். பிறகு உங்கள் அளவைத் திருப்பவும்.
4. **தோலுக்கு நேராக (90°) ஊசியைச் செலுத்தி,** பட்டனை முழுவதும் அழுத்தவும்.
5. **பட்டனை அழுத்தியபடியே 10 வரை எண்ணி,** பிறகு ஊசியை எடுக்கவும்.
6. **ஊசியைக் கழற்றி, மூடியுடன் ஒரு கட்டியான டப்பா / பாட்டிலில் போடவும்.** நேரடியாகக் குப்பையில் போட வேண்டாம்.

## 4. எங்கே போடுவது

[IMAGE: Body diagram showing insulin injection sites — abdomen, thighs, upper arms, buttocks]

- **வயிறு:** தொப்புளைச் சுற்றி 2 விரல் (5 செ.மீ.) தள்ளி. இங்கு இன்சுலின் சீராக உறிஞ்சப்படும்.
- **தொடை:** முன் / வெளிப்பக்கம். **மேல் கை:** பின்பக்கம். **பிட்டம்:** மேல் வெளிப்பகுதி.
- **ஒவ்வொரு முறையும் இடத்தை 1–2 செ.மீ. தள்ளி மாற்றவும்.** ஒரே இடத்தில் தொடர்ந்து போட்டால் தோலுக்கடியில் மென்மையான கொழுப்புக் கட்டி வரும்; அங்கு இன்சுலின் சரியாக வேலை செய்யாது.
- கட்டி, சிவப்பு, காயம், தழும்பு உள்ள இடத்தில் போட வேண்டாம்.

## 5. இன்சுலினைச் சேமிப்பது

- **திறக்காத பேனா / குப்பி:** குளிர்சாதனப் பெட்டியின் உள் அறையில் அல்லது கதவில் (2–8°C). உறைவிப்பான் (freezer) அருகில் வைக்க வேண்டாம். **உறைந்த இன்சுலினைப் பயன்படுத்தக் கூடாது.**
- **பயன்பாட்டில் உள்ள பேனா:** அறை வெப்பநிலையில் (30°C-க்குக் கீழ்) பொதுவாக 28 நாள்; சில பேனாக்கள் 6–8 வாரம். மருந்துடன் வரும் துண்டுச்சீட்டைப் பார்க்கவும். **திறந்த தேதியைப்பேனாவில் எழுதவும்.**
- குளிர்சாதனப் பெட்டியிலிருந்து எடுத்த பேனாவை 15–30 நிமிடம் அறை வெப்பநிலைக்கு வந்த பின் போடவும் — வலி குறையும்.
- வெயில், மூடிய காரின் உள்ளே, அடுப்பருகே வைக்க வேண்டாம். மின்சாரம் இல்லாதபோது ஈரமான மண் பானையில் வைக்கலாம்.
- பயணத்தில் கைப்பையில் வைக்கவும்; பெரிய பெட்டியில் (லக்கேஜ்) வேண்டாம்.

## 6. ஒரு டோஸ் மறந்துவிட்டால்

- **இரண்டு டோஸ்களை ஒன்றாகப் போட வேண்டாம்.** சர்க்கரையைச் சோதித்து, சந்தேகம் இருந்தால் மருத்துவமனையை அழைக்கவும்.
- **உணவுக்கு முந்தைய இன்சுலின்** மறந்து, சாப்பிட்டு முடித்துவிட்டால்: மருத்துவர் சொல்லாமல் கூடுதல் அளவு போட வேண்டாம்.
- **Tresiba:** நினைவு வந்ததும் போடலாம்; இரண்டு டோஸ்களுக்கு இடையில் குறைந்தது 8 மணி நேரம் இருக்க வேண்டும்.
- **Awiqli (வாரம் ஒருமுறை):** வழக்கமான நாளிலிருந்து 3 நாட்களுக்குள் என்றால் நினைவு வந்ததும் போட்டு, வழக்கமான நாளிலேயே தொடரவும். 3 நாட்களுக்கு மேல் என்றால் நினைவு வந்ததும் போட்டு, அந்த நாளையே புதிய வார நாளாக்கவும்; மருத்துவரிடம் சொல்லவும்.

## தாழ்வு சர்க்கரை (70 mg/dL-க்குக் கீழ்) — உடனே செய்ய வேண்டியது

வியர்வை, நடுக்கம், படபடப்பு, தலைசுற்றல் வந்தால்: **15 கிராம் குளுக்கோஸ் = 3 நிறைந்த டீஸ்பூன் (அல்லது 4 தட்டையான டீஸ்பூன்) குளுக்கோஸ் / சர்க்கரையை நீரில் கலந்து குடிக்கவும்.** 15 நிமிடம் கழித்து மீண்டும் சோதிக்கவும்; இன்னும் 70-க்குக் கீழ் என்றால் மீண்டும் ஒருமுறை. சரியானதும் சிறு உணவு சாப்பிடவும்.

**மயக்க நிலையில் வாயில் எதுவும் கொடுக்காதீர் — பக்கவாட்டில் படுக்க வைத்து 108 அழைக்கவும்.**

## இவை இருந்தால் உடனே மருத்துவமனையை அழைக்கவும்

- தவறான அளவு போட்டுவிட்டால் (உதா: இரண்டு முறை போட்டது) — உடனே அழைத்து, அடிக்கடி சர்க்கரை பார்க்கவும்
- சர்க்கரை தொடர்ந்து 300-க்கு மேல், அல்லது அடிக்கடி 70-க்குக் கீழ்
- ஊசி போட்ட இடத்தில் வீக்கம், சூடு, சீழ்
- வாந்தி அல்லது சாப்பிட முடியவில்லை — **இன்சுலினை நிறுத்தாமல் அழைக்கவும்** (4/7)

ஆதாரம்: ADA Standards of Care 2026; FIT India (Forum for Injection Technique) பரிந்துரைகள்; மருந்து நிறுவனத் துண்டுச்சீட்டுகள். இது பொதுவான வழிகாட்டி — உங்கள் மருத்துவர் குறிப்பிட்ட அளவுகளையே பின்பற்றவும்.
```
**For the doctor to check (**insulin-guide**):**
  - The v1 PDF had a syringe strength safety warning (40 IU red cap vs 100 IU orange cap), which is omitted in this v2\_Dec2026 PDF—worth checking if any Thanjavur patients still use vial-and-syringe.
  - The pen-fillable எனது இன்சுலின் (மருத்துவர் நிரப்புவார்) table was omitted from the Markdown body per your earlier decision to drop doctor-filled blanks for digital use.
  - Verify Awiqli (once-weekly insulin) and 28 நாள் room-temperature guidance for Thanjavur summer (\>30°C).
### **3. Diabetic Foot Care (diabetic-foot-care)**
``` Unset
---
slug: diabetic-foot-care
lang: ta
title_ta: "நீரிழிவு — பாதங்களைக் காப்போம்"
title_en: "Diabetic Foot Care"
topic: "Diabetes"
summary_ta: "நீரிழிவு உள்ளவர்கள் தினமும் செய்ய வேண்டிய 4 பாதப் பராமரிப்புப் பழக்கங்கள், தவிர்க்க வேண்டியவை மற்றும் உடனே மருத்துவரை அணுக வேண்டிய அபாய அறிகுறிகள்."
reviewed_by: ""
reviewed_on: ""
source: "PDF: Diabetic_Foot_Care_2026_Tamil_Dr_Prakash_v2_Dec2026.pdf | chat: Tamil Medical Educational Literature Design (2026-12-08)"
---

**தினமும் பாருங்கள் · வெறுங்காலில் நடக்காதீர்கள்**

நீரிழிவில் பாதத்தில் உணர்ச்சி குறையலாம். சிறு காயம்கூடத் தெரியாமல் பெரிய புண்ணாகலாம். தினமும் 5 நிமிடம் போதும்.

## 1. தினமும் 4 பழக்கங்கள்

[IMAGE: Four daily foot care panels — inspect with mirror, wash and dry between toes, moisturize heels/feet only, wear protective footwear indoors and outdoors]

1. **பாருங்கள்:** மேல்பாதம், அடிப்பாதம், விரல் இடுக்கு. கண்ணாடி அல்லது வீட்டாரின் உதவியுடன்.
2. **கழுவுங்கள்:** வெதுவெதுப்பான நீர் (37°C-க்குக் கீழ்; முழங்கையால் சோதிக்கவும்). **விரல் இடுக்கையும் துடைத்து உலர்த்தவும்.**
3. **ஈரப்பதம்:** பாதத்தில் கிரீம் / தேங்காய் எண்ணெய். **விரல் இடுக்கில் வேண்டாம்.**
4. **காலணி:** வீட்டிலும் செருப்பு. வெளியே சாக்ஸ் + மூடிய ஷூ. **அணியும் முன் உள்ளே தட்டிப் பார்க்கவும்.**

## 2. செய்யக் கூடாதவை

- **வெறுங்காலில் நடத்தல்** — வீடு, கோயில், கடற்கரை, சூடான தரை
- **கால் ஆணியை பிளேடு / ஆசிட் மருந்தால் நீக்குதல்**
- **சூடுநீர் ஒத்தடம், ஹீட்டிங் பேட், அடுப்பருகே பாதம் காட்டுதல்**
- **நகத்தை ஆழமாக / ஓரங்களில் வெட்டுதல்** — நேராக வெட்டி, முனையை அரத்தால் தேய்க்கவும்
- **இறுக்கமான அல்லது தேய்ந்த காலணி**
- **புகைப்பிடித்தல்** — பாதத்துக்கு ரத்த ஓட்டம் குறையும்

## 3. ஆபத்து அறிகுறிகள் — உடனே காட்டுங்கள்

[IMAGE: Warning signs panels — wound/blister/ulcer, redness/swelling/warmth/pus, numbness/tingling/cracks]

- **காயம், கொப்புளம், புண்** — வலி இல்லாவிட்டாலும்
- **சிவப்பு, வீக்கம், சூடு** — விரலில் / நகத்தைச் சுற்றி; சீழ்
- **மரத்துப் போதல், எரிச்சல்** — ஊசி குத்துவது போல் உணர்வு; தோல் வெடிப்பு
- **வெறுங்கால் நடை** *(இது அறிகுறி அல்ல — தவிர்க்க வேண்டிய பழக்கம்)*
- இவற்றுடன்: **பாதம் குளிர்ந்து கருப்பாக / நீலமாக மாறுதல், நடக்கும் போது கெண்டைக்கால் வலி** — அன்றே மருத்துவமனைக்கு வரவும்.

## 4. பாதப் பரிசோதனை — எத்தனை முறை?

மருத்துவமனையில் பாதத்தின் உணர்ச்சி (மெல்லிய நைலான் இழை, அதிர்வுக் கருவி), நாடித் துடிப்பு, தோல், நகம், காலணி பரிசோதிக்கப்படும். முடிவைப் பொறுத்து:

| உங்கள் நிலை | பரிசோதனை |
| --- | --- |
| ஆபத்து இல்லை — உணர்ச்சி, ரத்த ஓட்டம் சரி | ஆண்டுக்கு ஒருமுறை |
| குறைந்த ஆபத்து — உணர்ச்சிக் குறைவு அல்லது ரத்த ஓட்டக் குறைவு | 6–12 மாதத்திற்கு ஒருமுறை |
| நடுத்தர ஆபத்து — இரண்டும் சேர்ந்து, அல்லது இவற்றுடன் பாத வடிவ மாற்றம் | 3–6 மாதத்திற்கு ஒருமுறை |
| அதிக ஆபத்து — இவற்றுடன் முன்பு புண், விரல் / கால் நீக்கம், அல்லது டயாலிசிஸ் | 1–3 மாதத்திற்கு ஒருமுறை |

## இவை இருந்தால் அன்றே மருத்துவமனைக்கு வரவும்

- **புண், சீழ், கொப்புளம், சிவந்த வீக்கம்** — வலி இல்லாவிட்டாலும்
- **காய்ச்சலுடன் பாத வலி அல்லது வீக்கம்**
- **பாதம் குளிர்ந்து நிறம் மாறுதல் (கருப்பு / நீலம்)**

ஆதாரம்: IWGDF நீரிழிவு பாத வழிகாட்டி 2023; ADA Standards of Care 2026. இது பொதுவான வழிகாட்டி — உங்கள் மருத்துவர் குறிப்பிட்ட அளவுகளையே பின்பற்றவும்.
```
**For the doctor to check (**diabetic-foot-care**):**
  - In Section 3, வெறுங்கால் நடை (இது அறிகுறி அல்ல — தவிர்க்க வேண்டிய பழக்கம்) is a leftover caption from the 4-panel PDF illustration; on the web page it can be removed from Section 3 since barefoot walking is already covered in Section 2.
  - Confirm you're comfortable keeping தேங்காய் எண்ணெய் alongside cream in Section 1.
### **4. Hypoglycaemia & Sick-Day Rules (hypoglycaemia-sick-day)**
``` Unset
---
slug: hypoglycaemia-sick-day
lang: ta
title_ta: "தாழ்வு சர்க்கரையும் நோய் நாள் விதிகளும்"
title_en: "Low Blood Sugar & Sick-Day Rules"
topic: "Diabetes"
summary_ta: "இரத்த சர்க்கரை 70 mg/dL-க்குக் கீழ் குறைந்தால் செய்ய வேண்டிய 15–15 விதி மற்றும் காய்ச்சல், வாந்தி நாட்களுக்கான மருந்து விதிகள்."
reviewed_by: ""
reviewed_on: ""
source: "PDF: Hypoglycaemia_SickDay_2026_Tamil_Dr_Prakash_v2_Dec2026.pdf | chat: Tamil Medical Educational Literature Design (2026-12-08)"
---

**70-க்குக் கீழ் → 15 கிராம் சர்க்கரை → 15 நிமிடம் → மீண்டும் சோதனை**

மாத்திரை அல்லது இன்சுலின் எடுப்பவர்களுக்குச் சர்க்கரை திடீரெனக் குறையலாம். காய்ச்சல், வாந்தி நாட்களில் சர்க்கரை ஏறவும் இறங்கவும் செய்யலாம்.

## 1. தாழ்வு சர்க்கரையின் அறிகுறிகள் (70 mg/dL-க்குக் கீழ்)

[IMAGE: Four symptom panels — sweating, trembling, dizziness/confusion, palpitations]

- **வியர்வை**
- **நடுக்கம்**
- **தலைசுற்றல், குழப்பம்**
- **படபடப்பு**
- மேலும்: திடீர் பசி, மங்கலான பார்வை, எரிச்சல், இரவில் வியர்வை / கெட்ட கனவு, காலையில் தலைவலி.

**அறிகுறி இல்லாமலும் வரலாம்:** வயதானவர்கள், நீண்ட நாள் நீரிழிவு உள்ளவர்கள், சில BP மாத்திரை (பீட்டா-பிளாக்கர்) எடுப்பவர்களுக்கு. சந்தேகம் வந்தால் சோதிக்கவும்; **மீட்டர் இல்லையென்றால் சர்க்கரை எடுத்துக் கொள்ளவும்.**

## 2. 15–15 விதி

1. **சர்க்கரையைச் சோதிக்கவும்:** 70 mg/dL-க்குக் கீழ்.
2. **15 கிராம் வேகமான சர்க்கரை — இவற்றில் ஏதாவது ஒன்று:**
   - 3 நிறைந்த டீஸ்பூன் (அல்லது 4 தட்டையான டீஸ்பூன்) குளுக்கோஸ் / சர்க்கரை, அரை டம்ளர் நீரில்
   - 150 மி.லி. சாதாரணக் குளிர்பானம் (டயட் / சுகர் ஃப்ரீ அல்ல) அல்லது பழச்சாறு
   - குளுக்கோஸ் மாத்திரைகள் — உறையில் உள்ள அளவுப்படி 15 கிராம்
3. **15 நிமிடம் ஓய்வெடுத்து மீண்டும் சோதிக்கவும்.**
4. **இன்னும் 70-க்குக் கீழ் என்றால் மீண்டும் 15 கிராம்.** 2 முறைக்குப் பிறகும் சரியாகவில்லை என்றால் மருத்துவமனைக்கு வரவும்.
5. **சரியானதும்,** அடுத்த உணவுக்கு 1 மணி நேரத்துக்கு மேல் இருந்தால் சிறு உணவு: 1 இட்லி அல்லது ஒரு டம்ளர் பால்.

- **சாக்லேட், பிஸ்கட், நட்ஸ் வேண்டாம்** — கொழுப்பு இருப்பதால் மெதுவாக வேலை செய்யும்.
- **வாக்லிபோஸ் / அகார்போஸ் எடுப்பவர்கள்:** சாதாரணச் சர்க்கரைக்குப் பதில் **குளுக்கோஸ் மட்டுமே** எடுக்கவும்.
- **மயக்கம் / வலிப்பு:** வாயில் எதுவும் கொடுக்க வேண்டாம். பக்கவாட்டில் படுக்க வைத்து **108 அழைக்கவும்.** மருத்துவர் குளூகாகன் கொடுத்திருந்தால் அதைச் செலுத்தவும்.
- எப்போதும் கையில் சர்க்கரைப் பொட்டலமும் "நான் நீரிழிவு நோயாளி" அட்டையும் வைத்திருக்கவும்.

## 3. நோய் நாள் விதிகள் — காய்ச்சல், வாந்தி, வயிற்றுப்போக்கு

[IMAGE: Three sick-day action panels — test sugar frequently, fluids and simple food, call the doctor]

- **சர்க்கரையை அடிக்கடி சோதிக்கவும்** — இன்சுலின் எடுப்பவர் 4 மணி நேரத்துக்கு ஒருமுறை. அளவுகளை எழுதி, மருத்துவரை அழைக்கும் போது சொல்லவும்.
- **இன்சுலினை நிறுத்த வேண்டாம்.** சாப்பிடாவிட்டாலும் நீண்ட நேர இன்சுலின் தேவை. அளவை மாற்ற மருத்துவரை அழைக்கவும்.
- **ஒவ்வொரு மணி நேரமும் ஒரு டம்ளர் (200–250 மி.லி.):** நீர், மோர், ORS, ரசம், கஞ்சி. சிறுநீரகம் / இதய நோயால் நீர்க் கட்டுப்பாடு இருந்தால் மருத்துவர் சொன்ன அளவு மட்டும்.
- சாதாரண உணவு முடியாவிட்டால்: கஞ்சி, இட்லி, பால், பழம் — சிறிது சிறிதாக.

### வாந்தி, வயிற்றுப்போக்கு, சாப்பிட முடியாத நாட்களில் — மருத்துவர் குறிப்பிட்ட மருந்துகளை நிறுத்தவும்

உடல்நிலை சரியாகி, வழக்கம் போல் சாப்பிடத் தொடங்கி 24–48 மணி நேரத்தில் மீண்டும் தொடங்கவும்.

| மருந்து | என்ன செய்வது |
| --- | --- |
| Metformin | நிறுத்தவும் |
| SGLT2 — Dapagliflozin, Empagliflozin, Canagliflozin | நிறுத்தவும் (கீட்டோஅசிடோசிஸ் ஆபத்து) |
| Sulfonylurea — Glimepiride, Gliclazide, Glipizide | சாப்பிடவில்லை என்றால் நிறுத்தவும் |
| Voglibose / Acarbose | சாப்பிடவில்லை என்றால் நிறுத்தவும் |
| BP மாத்திரை — Ramipril, Enalapril, Telmisartan, Losartan | நிறுத்தவும் |
| சிறுநீர் மாத்திரை — Furosemide, Torsemide, HCTZ, Chlorthalidone | நிறுத்தவும் |
| GLP-1 — Semaglutide, Liraglutide, Dulaglutide | வாந்தி இருந்தால் நிறுத்தவும் |
| வலி மாத்திரை — Diclofenac, Ibuprofen, Aceclofenac | வேண்டாம்; காய்ச்சல், வலிக்கு Paracetamol |
| இன்சுலின் | நிறுத்த வேண்டாம் — மருத்துவரை அழைக்கவும் |

## இவை இருந்தால் உடனே மருத்துவமனைக்கு வரவும்

- **தொடர் வாந்தி** — நீர்கூட வயிற்றில் நிற்கவில்லை
- **சர்க்கரை தொடர்ந்து 300-க்கு மேல்,** அல்லது 2 முறை சிகிச்சைக்குப் பிறகும் 70-க்குக் கீழ்
- **பழ வாசனை / வேகமான மூச்சு, வயிற்று வலி, அதிக தூக்கம், குழப்பம்** (SGLT2 எடுப்பவர்களுக்குச் சர்க்கரை சாதாரணமாக இருந்தாலும் வரலாம்)
- **ஒரு நாளுக்கு மேல் காய்ச்சல் / வயிற்றுப்போக்கு; சிறுநீர் குறைதல்**

ஆதாரம்: ADA Standards of Care 2026; RSSDI-ESI பரிந்துரைகள்; UK நோய் நாள் மருந்து வழிகாட்டல் (SADMANS). இது பொதுவான வழிகாட்டி — உங்கள் மருத்துவர் குறிப்பிட்ட அளவுகளையே பின்பற்றவும்.
```
**For the doctor to check (**hypoglycaemia-sick-day**):**
  - On a web page, there is no doctor's pen tick (✓) next to the SADMANS medication-pause table. Consider adding a bold warning right above the table instructing patients to confirm with the doctor before stopping BP or diabetes pills so they don't pause the wrong drug.
  - Mentions குளூகாகன் (Glucagon) (rarely stocked at home in Thanjavur) and 150 மி.லி. சாதாரணக் குளிர்பானம் / பழச்சாறு—confirm if you want to keep those or simplify to glucose/sugar water only.
### **5. Diabetic Kidney Diet (diabetic-kidney-diet)**
``` Unset
---
slug: diabetic-kidney-diet
lang: ta
title_ta: "நீரிழிவும் சிறுநீரகமும் — உணவு வழிகாட்டி"
title_en: "Diabetic Kidney Diet"
topic: "Kidney & Diabetes"
summary_ta: "நீரிழிவுடன் சிறுநீரகப் பாதிப்பு உள்ளவர்களுக்கு உப்பு, புரதம், நீர், பாஸ்பரஸ் மற்றும் பொட்டாசியம் கட்டுப்பாட்டு வழிகாட்டி."
reviewed_by: ""
reviewed_on: ""
source: "PDF: Diabetic_Kidney_Diet_2026_Tamil_Dr_Prakash_v2_Dec2026.pdf | chat: Tamil Medical Educational Literature Design (2026-12-08)"
---

**உப்பு குறைவு · புரதம் அளவோடு · பொட்டாசியம், நீர் — மருத்துவர் சொன்னால் மட்டும் கட்டுப்பாடு**

இந்த அறிவுரைகள் உங்கள் பரிசோதனை முடிவுகளைப் பொறுத்தவை. **மருத்துவர் குறிப்பிட்ட பகுதிகளை மட்டும் பின்பற்றவும்.** நீரிழிவு உணவு முறையில் (1/7) உள்ள மற்ற விதிகள் தொடரும்.

## 1. உப்பு — அனைவருக்கும்

- **ஒரு நாளைக்கு 5 கிராமுக்குக் குறைவு** (1 டீஸ்பூன் — எல்லா சமையலும் சேர்த்து). மேஜையில் தனி உப்பு வேண்டாம்.
- **தவிர்க்கவும்:** ஊறுகாய், அப்பளம், வடாம், கருவாடு, சிப்ஸ், பாக்கெட் / இன்ஸ்டன்ட் உணவு, சாஸ், பேக்கரி பொருட்கள்.
- **"லோ-சோடியம் உப்பு" (பொட்டாசியம் உப்பு) மருத்துவரிடம் கேட்காமல் பயன்படுத்த வேண்டாம்.**

## 2. புரதம் — அளவோடு

- **டயாலிசிஸ் இல்லாத நிலை 3–5:** ஒரு நாளைக்கு உடல் எடை கிலோவுக்கு 0.8 கிராம். உதா: 60 கிலோ → சுமார் 48 கிராம்.
- புரோட்டீன் பவுடர், தினமும் அதிக இறைச்சி வேண்டாம். **மிகக் குறைவாகவும் வேண்டாம் — உடல் மெலியும்.**
- டயாலிசிஸ் செய்பவர்களுக்குப் புரதம் அதிகம் தேவை — மருத்துவர் / உணவியலாளர் சொல்லும் அளவு.

| உணவு | புரதம் |
| --- | --- |
| முட்டை (1) | 6 கி |
| சமைத்த பருப்பு (¾ கப்) | 7 கி |
| மீன் / கோழி (30 கி) | 7 கி |
| பால் 1 கப் (200 மி.லி.) | 6 கி |
| சாதம் (1 கப்) | 4 கி |

## 3. நீர் எவ்வளவு?

- **கட்டுப்பாடு இல்லையென்றால் (பெரும்பாலோருக்கு):** தாகத்துக்கு ஏற்ப சாதாரணமாகக் குடிக்கவும். கட்டாயப்படுத்தி அதிகம் குடிக்கவும் வேண்டாம்.
- **மருத்துவர் கட்டுப்பாடு சொன்னால் (வீக்கம், டயாலிசிஸ், நிலை 5):** மருத்துவர் குறிப்பிட்ட அளவு மட்டுமே — எல்லா திரவமும் சேர்த்து. சிறிய டம்ளர் பயன்படுத்தவும். தினமும் காலையில் ஒரே நேரத்தில் எடை பார்த்து எழுதவும்.
- **நீர் கட்டுப்பாடு இருந்தால் காபி, டீ, ரசம், மோர், கஞ்சி, குழம்பு — எல்லாமே நீர் கணக்கில் சேரும்.**

## 4. பாஸ்பரஸ் — மருத்துவர் சொன்னால்

கோலா குளிர்பானம், பதப்படுத்திய / பாக்கெட் உணவு, பேக்கரி பொருட்கள், சீஸ், அதிகப் பால் பொருட்கள் குறைக்கவும். பாஸ்பேட் மாத்திரை கொடுத்திருந்தால் **உணவுடன் எடுக்கவும்.**

**ஸ்கேன் / ஆஞ்சியோகிராம் (சாய ஊசி) எடுக்கும் முன்:** உங்களுக்கு நீரிழிவும் சிறுநீரகப் பாதிப்பும் உள்ளது என்றும், நீரிழிவு மருந்துகள் (குறிப்பாக Metformin) என்ன எடுக்கிறீர்கள் என்றும் சொல்லவும்.

## 5. பொட்டாசியம் — மருத்துவர் சொன்னால் மட்டும்

**ரத்தத்தில் பொட்டாசியம் அதிகமாக உள்ளவர்களுக்கு மட்டும்.** மற்றவர்கள் காய்கறி, பழங்களைக் குறைக்கத் தேவையில்லை.

| நிலை | உணவுகள் |
| --- | --- |
| குறைவு — சாப்பிடலாம் | ஆப்பிள், பேரிக்காய், அன்னாசி, சுரைக்காய், புடலை, பீர்க்கங்காய், வெள்ளரி, வெங்காயம், முட்டைகோஸ், குடைமிளகாய் |
| நடுத்தரம் — சிறிய அளவு | ஆரஞ்சு, பப்பாளி, மாதுளை, கொய்யா (½ பழம்), நெல்லிக்காய், கேரட், பீன்ஸ், காலிஃபிளவர், கத்தரி, வெண்டை, தக்காளி, நட்ஸ் (15 கி) |
| அதிகம் — தவிர்க்கவும் | வாழைப்பழம், இளநீர், பழச்சாறு, பேரீச்சை, உலர் திராட்சை, உருளை, சேனை, சேப்பங்கிழங்கு, முருங்கைக்காய், முருங்கைக் கீரை, பசலை, அரைக்கீரை போன்ற கீரைகள் |

- **காய்கறியில் பொட்டாசியம் குறைக்க:** தோல் நீக்கி, சிறு துண்டாக்கி, 2 மணி நேரம் நீரில் ஊற வைத்து, அதிக நீரில் வேக வைத்து, நீரை வடிகட்டவும்.
- **சிறுநீரகத்தைக் காக்க:** வலி மாத்திரைகள் (Diclofenac, Ibuprofen), நாட்டு / மூலிகை மருந்துகள் வேண்டாம்.

## இவை இருந்தால் உடனே மருத்துவமனையை அழைக்கவும்

- கால் / முகம் வீக்கம் அதிகரித்தல், சிறுநீர் குறைதல்
- மூச்சுத் திணறல், படுத்தால் மூச்சு வாங்குதல்
- படபடப்பு, தசை பலவீனம் (பொட்டாசியம் அதிகமாக இருக்கலாம்)
- 2 நாளில் 2 கிலோவுக்கு மேல் எடை கூடுதல்

ஆதாரம்: KDIGO 2024 CKD வழிகாட்டி; KDIGO 2022 நீரிழிவு-CKD வழிகாட்டி; ADA Standards of Care 2026; USDA FoodData Central (பொட்டாசியம் அளவுகள்). இது பொதுவான வழிகாட்டி — உங்கள் மருத்துவர் குறிப்பிட்ட அளவுகளையே பின்பற்றவும்.
```
**For the doctor to check (**diabetic-kidney-diet**):**
  - **Guava (**கொய்யா ½ பழம்**)** is still listed under Medium (நடுத்தரம்) in this v2\_Dec2026 PDF, whereas in your earlier clinical review you noted guava is high-potassium (\~417 mg/100 g) and should be moved to High/Avoid when potassium is restricted.
  - **CKD hypoglycaemia warning** (insulin and sulfonylureas clear more slowly as eGFR drops) was agreed in chat but is not in this v2 PDF—worth adding.
  - Cross-reference (1/7) should link to /leaflets/diabetes-diet/.
### **6. Exercise & Weight (exercise-weight)**
``` Unset
---
slug: exercise-weight
lang: ta
title_ta: "உடற்பயிற்சியும் சரியான எடையும்"
title_en: "Exercise and Healthy Weight"
topic: "Diabetes"
summary_ta: "வாரம் 150 நிமிட நடை, வாரம் 2–3 நாள் தசைப் பயிற்சி, உட்காருவதை உடைத்தல் மற்றும் இந்தியர்களுக்கான BMI, இடுப்பு அளவு வழிகாட்டி."
reviewed_by: ""
reviewed_on: ""
source: "PDF: Exercise_Weight_2026_Tamil_Dr_Prakash_v2_Dec2026.pdf | chat: Tamil Medical Educational Literature Design (2026-12-08)"
---

**வாரம் 150 நிமிடம் நடை · வாரம் 2–3 நாள் தசைப் பயிற்சி · நீண்ட நேரம் உட்கார வேண்டாம்**

உடற்பயிற்சி இன்சுலின் நன்றாக வேலை செய்ய உதவுகிறது; சர்க்கரை, BP, கொலஸ்ட்ரால் மூன்றும் குறையும். செலவில்லாத மருந்து.

**தொடங்கும் முன் மருத்துவரிடம் கேட்கவும்:** இதய நோய், நெஞ்சு வலி, கண்ணில் ரத்தக் கசிவு, பாதப் புண் இருந்தால். 2–4 வாரங்களில் மெதுவாக அதிகரிக்கவும் — முதல் வாரம் தினமும் 10 நிமிடம் போதும்.

## 1. மூன்று வகைப் பயிற்சி

[IMAGE: Three exercise panels — brisk walking, home strength training, and breaking up sitting time]

1. **நடை / சைக்கிள் / நீச்சல்:** வாரம் குறைந்தது 150 நிமிடம் (5 நாள் × 30 நிமிடம்). **பேச முடியும், பாட முடியாத வேகம்.** தொடர்ந்து 2 நாள் இடைவெளி வேண்டாம்.
2. **தசைப் பயிற்சி:** வாரம் 2–3 நாள், **அடுத்தடுத்த நாட்களில் அல்ல.** நாற்காலியில் உட்கார்ந்து எழுதல், சுவரில் கை ஊன்றி தண்டால், தண்ணீர் பாட்டில் தூக்குதல்: 10–15 முறை × 2–3 சுற்று.
3. **உட்காருவதை உடைக்கவும்:** 30 நிமிடத்துக்கு ஒருமுறை எழுந்து 3 நிமிடம் நடக்கவும் / உடலை நீட்டவும். **சாப்பிட்ட பின் 10–15 நிமிட நடை.**

**வயதானவர்கள்:** சமநிலைப் பயிற்சி / யோகா வாரம் 2–3 முறை — கீழே விழாமல் இருக்க உதவும்.

## 2. பாதுகாப்பாகப் பயிற்சி செய்ய

- **சாக்ஸ் + சரியான ஷூ அணியவும்.** பயிற்சிக்குப் பின் பாதத்தைப் பார்க்கவும் (3/7).
- **இன்சுலின் / Glimepiride போன்ற மாத்திரை எடுப்பவர்கள்:** பயிற்சிக்கு முன் சர்க்கரை 100-க்குக் கீழ் என்றால் 15 கிராம் உணவு எடுத்துத் தொடங்கவும். **கையில் சர்க்கரை வைத்திருக்கவும்.**
- நீர் குடிக்கவும். **கடும் வெயிலில் (காலை 10 – மாலை 4) வேண்டாம்.**
- **சர்க்கரை 300-க்கு மேல் அல்லது உடல்நிலை சரியில்லை என்றால் அன்று பயிற்சி வேண்டாம்.**
- பயிற்சியின் போது வியர்வை, நடுக்கம், தலைசுற்றல் வந்தால்: உடனே நிறுத்தி 15 கிராம் சர்க்கரை எடுக்கவும் (4/7).
- **நெஞ்சு வலி, மூச்சுத் திணறல், மயக்கம்:** நிறுத்தி **108 அழைக்கவும்.**

## 3. சரியான எடை — இந்தியர்களுக்கான அளவுகள்

| BMI | நிலை |
| --- | --- |
| 18.5 – 22.9 | சரியான எடை |
| 23 – 24.9 | அதிக எடை |
| 25 அல்லது அதற்கு மேல் | உடல் பருமன் |

- **இடுப்புச் சுற்றளவு:** ஆண் 90 செ.மீ.-க்குக் குறைவு, பெண் 80 செ.மீ.-க்குக் குறைவு. கடைசி விலா எலும்புக்கும் இடுப்பு எலும்புக்கும் நடுவில், மூச்சை விட்ட பின் அளக்கவும்.
- **இலக்கு:** அதிக எடை உள்ளவர்கள் **5–7% எடை குறைத்தாலே சர்க்கரை குறையும்.** உதா: 80 கிலோ → 4–6 கிலோ குறைப்பு.
- **BMI = எடை (கிலோ) ÷ உயரம் (மீட்டர்) ÷ உயரம் (மீட்டர்).** உதா: 70 கிலோ, 1.6 மீ → 70 ÷ 1.6 ÷ 1.6 = 27.3

### எடை குறைக்க எளிய வழிகள்

- தட்டு முறையைப் பின்பற்றவும் — காய்கறி பாதி தட்டு (1/7).
- இனிப்பு பானம், பொரித்த தின்பண்டம், இரவு தாமதமான உணவு வேண்டாம்.
- தினமும் 7 மணி நேரம் தூக்கம்; டிவி / மொபைல் பார்த்தபடி சாப்பிட வேண்டாம்.
- வாரம் ஒருமுறை ஒரே நேரத்தில் எடை பார்த்து எழுதவும்.

## இவை இருந்தால் உடனே மருத்துவமனையை அழைக்கவும்

- **நெஞ்சு வலி, மூச்சுத் திணறல், மயக்கம் — 108**
- பயிற்சியின் போது அடிக்கடி தாழ்வு சர்க்கரை
- நடந்த பின் பாதத்தில் கொப்புளம், புண், வீக்கம்

ஆதாரம்: ADA Standards of Care 2026; WHO உடற்பயிற்சி வழிகாட்டி 2020; ஆசிய இந்தியர்களுக்கான உடல் பருமன் ஒருமித்த அறிக்கை (Misra மற்றும் பலர், 2009). இது பொதுவான வழிகாட்டி — உங்கள் மருத்துவர் குறிப்பிட்ட அளவுகளையே பின்பற்றவும்.
```
**For the doctor to check (**exercise-weight**):**
  - **BMI table** in this v2\_Dec2026 PDF still uses the 2009 Misra et al. categories (23–24.9 அதிக எடை, ≥25 உடல் பருமன்) rather than the Jan 2025 revised Asian Indian obesity classification (\>23 = obesity requiring treatment in diabetes) you had approved in chat.
  - **Delayed hypoglycaemia warning** (12–24 hrs after prolonged/vigorous exercise; check bedtime sugar on insulin) and **extra hydration on SGLT2 inhibitors** in Thanjavur heat are missing from this v2 PDF.
  - Cross-references (1/7), (3/7), (4/7) should become internal links.
### **7. ABC Targets & Annual Checkup (abc-targets-checkup)**
``` Unset
---
slug: abc-targets-checkup
lang: ta
title_ta: "ABC இலக்குகளும் ஆண்டுப் பரிசோதனையும்"
title_en: "ABC Targets & Annual Checkups"
topic: "Diabetes"
summary_ta: "நீரிழிவில் HbA1c, இரத்த அழுத்தம், LDL கொலஸ்ட்ரால் இலக்குகள் மற்றும் ஆண்டுதோறும் செய்ய வேண்டிய உறுப்புப் பாதுகாப்புப் பரிசோதனை அட்டவணை."
reviewed_by: ""
reviewed_on: ""
source: "PDF: ABC_Targets_Annual_Checkup_2026_Tamil_Dr_Prakash_v2_Dec2026.pdf | chat: Tamil Medical Educational Literature Design (2026-12-08)"
---

**A — சர்க்கரை (HbA1c) · B — ரத்த அழுத்தம் (BP) · C — கொலஸ்ட்ரால்**

இந்த மூன்றையும் இலக்கில் வைத்திருந்தால் கண், சிறுநீரகம், இதயம், பாதம் பாதுகாக்கப்படும்.

## 1. உங்கள் ABC இலக்குகள்

[IMAGE: Three icons representing A — Blood Sugar, B — Blood Pressure, C — Cholesterol/Heart]

| அளவு | பொதுவான இலக்கு |
| --- | --- |
| A — HbA1c (3 மாத சராசரி) | 7%-க்குக் குறைவு |
| வெறும் வயிற்றுச் சர்க்கரை | 80 – 130 mg/dL |
| சாப்பிட்டு 2 மணி நேரம் கழித்து | 160 mg/dL-க்குக் குறைவு |
| B — ரத்த அழுத்தம் | 130/80-க்குக் குறைவு |
| C — LDL கொலஸ்ட்ரால் | 100-க்குக் குறைவு (குறைந்த ஆபத்து); 70-க்குக் குறைவு (பெரும்பாலோருக்கு); 55-க்குக் குறைவு (இதய நோய் / பக்கவாதம் வந்தவர்கள்) |

வயதானவர்கள், அடிக்கடி தாழ்வு சர்க்கரை வருபவர்களுக்கு மருத்துவர் தளர்வான இலக்கு வைக்கலாம் (உதா: HbA1c 8%-க்குக் குறைவு). **புகைப்பிடிக்க வேண்டாம் — இதுவும் இலக்குதான்.**

## 2. பரிசோதனை அட்டவணை

[IMAGE: Five organ checkup icons — Eye, Kidney, Foot, Heart, Dental]

| பரிசோதனை | எத்தனை முறை |
| --- | --- |
| HbA1c | 3 மாதத்திற்கு ஒருமுறை; இலக்கில் நிலையாக இருந்தால் 6 மாதத்திற்கு ஒருமுறை |
| ரத்த அழுத்தம், எடை | ஒவ்வொரு வருகையிலும் |
| கொலஸ்ட்ரால் (லிப்பிட் பரிசோதனை) | ஆண்டுக்கு ஒருமுறை |
| சிறுநீரகம்: கிரியாட்டினின் (eGFR) + சிறுநீர் ஆல்புமின் (UACR) | ஆண்டுக்கு ஒருமுறை; பாதிப்பு இருந்தால் அடிக்கடி |
| கண்: விழித்திரைப் பரிசோதனை | ஆண்டுக்கு ஒருமுறை |
| பாதம்: உணர்ச்சி, நாடித் துடிப்பு | ஆண்டுக்கு ஒருமுறை; ஆபத்து இருந்தால் அடிக்கடி (3/7) |
| ECG | தொடக்கத்தில்; பிறகு மருத்துவர் சொன்னபடி |
| வைட்டமின் B12 (நீண்ட நாள் Metformin எடுப்பவர்) | அவ்வப்போது — மருத்துவர் சொன்னபடி |
| பல் | 6 மாதத்திற்கு ஒருமுறை |
| தடுப்பூசி: ஃப்ளூ; நிமோனியா, ஹெபடைடிஸ் B | ஃப்ளூ ஆண்டுதோறும்; மற்றவை மருத்துவரிடம் கேட்கவும் |

## HbA1c — நம்பகமான ஆய்வகம்

ஆய்வகத்திடம் கேளுங்கள்: **"HPLC முறையா? NGSP சான்றிதழ் பெற்ற கருவியா?"**

ரத்த சோகை, ஹீமோகுளோபின் மாறுபாடு, சிறுநீரக நோய், சமீபத்தில் ரத்தம் ஏற்றியது இருந்தால் HbA1c தவறாகக் காட்டலாம் — மருத்துவரிடம் சொல்லவும்.

## வீட்டில் BP பார்ப்பது

5 நிமிடம் அமைதியாக உட்கார்ந்து, முதுகு சாய்த்து, கை இதய மட்டத்தில். காலை, மாலை தலா 2 முறை, ஒரு வாரம். குறிப்பேட்டில் எழுதிக் கொண்டு வரவும்.

## இவை இருந்தால் உடனே மருத்துவமனையை அழைக்கவும்

- **BP 180/110-க்கு மேல்** — தலைவலி, நெஞ்சு வலி, பார்வை மங்கல், கை கால் பலவீனத்துடன்: **108**
- **பார்வை திடீரென மங்குதல், கண்முன் கருப்புப் புள்ளிகள் / திரை** — அன்றே
- **நெஞ்சு வலி, மூச்சுத் திணறல்** — **108**

ஆதாரம்: ADA Standards of Care 2026; RSSDI-ESI பரிந்துரைகள்; ESC/EAS 2019 கொலஸ்ட்ரால் வழிகாட்டி; ISH 2020 ரத்த அழுத்த வழிகாட்டி. இது பொதுவான வழிகாட்டி — உங்கள் மருத்துவர் குறிப்பிட்ட அளவுகளையே பின்பற்றவும்.
```
**For the doctor to check (**abc-targets-checkup**):**
  - **BP emergency threshold** says 180/110-க்கு மேல் here, whereas your Hypertension leaflet uses ≥180/120—align both across the site.
  - **Home BP protocol** says காலை, மாலை தலா 2 முறை, ஒரு வாரம் here, whereas in your Hypertension leaflet revision you preferred ஒரு நாள் விட்டு ஒரு நாள் (alternate days), உணவுக்கு முன்—align if you want consistent instructions.
  - **Liver screening (**ALT/AST + Platelet**)** and **Fasting vs. 2-hr PP medication-timing explanation** from your earlier chat edits are not present in this v2\_Dec2026 PDF.
  - Guideline citation years (ISH 2020, ESC/EAS 2019) can be updated if desired.
### **Summary Table of Leaflets**
|  |  |  |  |
| :- | :- | :- | :- |
| **Slug** | **English Title** | **Source** | **Unreadable / Missing Notes** |
| diabetes-diet | Diet for Diabetes | Diabetes\_Diet\_2026\_Tamil\_Dr\_Prakash\_v2\_Dec2026.pdf (Drive) + chat Tamil Medical Educational Literature Design (2026-12-08) | All text read; PDF Tamil vowel-sign glitches fixed. Note: this is the 4-page v2 PDF, not the later 8-page v3 expanded edition. |
| insulin-guide | Using Insulin Safely | Insulin\_Guide\_2026\_Tamil\_Dr\_Prakash\_v2\_Dec2026.pdf (Drive) + chat Tamil Medical Educational Literature Design (2026-12-08) | All text read; PDF Tamil vowel-sign glitches fixed. |
| diabetic-foot-care | Diabetic Foot Care | Diabetic\_Foot\_Care\_2026\_Tamil\_Dr\_Prakash\_v2\_Dec2026.pdf (Drive) + chat Tamil Medical Educational Literature Design (2026-12-08) | All text read; PDF Tamil vowel-sign glitches fixed. |
| hypoglycaemia-sick-day | Low Blood Sugar & Sick-Day Rules | Hypoglycaemia\_SickDay\_2026\_Tamil\_Dr\_Prakash\_v2\_Dec2026.pdf (Drive) + chat Tamil Medical Educational Literature Design (2026-12-08) | All text read; PDF Tamil vowel-sign glitches fixed. |
| diabetic-kidney-diet | Diabetic Kidney Diet | Diabetic\_Kidney\_Diet\_2026\_Tamil\_Dr\_Prakash\_v2\_Dec2026.pdf (Drive) + chat Tamil Medical Educational Literature Design (2026-12-08) | All text read; PDF Tamil vowel-sign glitches fixed. |
| exercise-weight | Exercise and Healthy Weight | Exercise\_Weight\_2026\_Tamil\_Dr\_Prakash\_v2\_Dec2026.pdf (Drive) + chat Tamil Medical Educational Literature Design (2026-12-08) | All text read; PDF Tamil vowel-sign glitches fixed. |
| abc-targets-checkup | ABC Targets & Annual Checkups | ABC\_Targets\_Annual\_Checkup\_2026\_Tamil\_Dr\_Prakash\_v2\_Dec2026.pdf (Drive) + chat Tamil Medical Educational Literature Design (2026-12-08) | All text read; PDF Tamil vowel-sign glitches fixed. |
| bp-salt *(not generated)* | Hypertension & Salt Control | Referenced in chat Tamil Medical Educational Literature Design (2026-12-08) as Hypertension\_Salt\_2026\_Tamil\_Dr\_Prakash.pdf | **Missing:** PDF is not in Google Drive and full text is not in the chat transcript. Attach the PDF to convert. |
| gdm-pregnancy *(not generated)* | Gestational Diabetes (Pregnancy) | Referenced in chat Tamil Medical Educational Literature Design (2026-12-08) as GDM\_Pregnancy\_Diabetes\_2026\_Tamil\_Dr\_Prakash.pdf | **Missing:** PDF is not in Google Drive and full text is not in the chat transcript. Attach the PDF to convert. |

