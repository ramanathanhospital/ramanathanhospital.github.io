# SITE.md: Ramanathan Hospital website

The living record of the website: what exists, what has been decided and what comes next.
Any maintainer, human or AI, reads this file and AGENTS.md first.
Started 2026-12-23 18:43 IST. Proposals stay proposals until the owner (Dr K Prakash) says yes. Each yes is recorded below with its date.

## Status
- Live site: the 2017 Jekyll site (theme cayman) on `master`, served at https://ramanathanhospital.github.io.
- Work branch: `claude/site-revamp`. Nothing has been built yet.
- Push access: refused (403) on 2026-12-23. The Claude GitHub app is not installed on the `ramanathanhospital` account yet.
- Cloudflare: the owner has an account. A Pages-scoped API token is saved in the owner's cloud environment (Claude Code on the web), injected by its network proxy, never in this repo. It was checked on 2026-12-23: active, with Pages access and no Pages project yet. The `cf` CLI needs `CLOUDFLARE_API_TOKEN=proxy-injected` set as a placeholder there. Other agents use their own Cloudflare sign-in.
- Security: `locate.html` has a Google Maps API key in plain view. The owner should restrict or delete it in Google Cloud. The new site uses no key.

## Goal (the owner's words, 2026-12-23)
> "revamp the website. then keep the documents as downloadable links there.. so we can get patients accustomed to the website.. and eventually enable bookings there."
> "modern mobile first ... engaging, content, no AI slop ... loads quick but impactful."
> "agent agnostic ... Gemini or Chatgpt or Claude ... take over wherever needed."
> "settings page with admin login ... so I will be able to do it dynamically."

## Phases
- **S1:** the new site. Static, mobile first, Tamil and English.
- **S2:** leaflets as web pages at permanent links (`/leaflets/<topic>/`). A URL never changes once it has been sent.
- **S3:** live notices pushed from Avantage as a public JSON file with no patient names.
- **S4:** booking requests through the Hetzner relay, confirmed by the front desk.

## Proposed site sections (not yet approved)
| Section | URL (en / ta) | What it answers |
|---|---|---|
| Today (home) | `/` and `/ta/` | Is each site open now? Which doctors are in today? The current notice, Call / WhatsApp buttons and directions. |
| Doctors | `/doctors/` | Who the doctors are, their qualifications and specialty, and each doctor's weekly timetable at each site. |
| Timings | `/timings/` | The full week by site and doctor. On a phone, one day at a time. |
| Leaflets | `/leaflets/` and `/leaflets/<topic>/` | Patient leaflets by topic. Each leaflet is a full web page (Tamil and English) that prints cleanly as a handout. Timings strip shown. |
| Services | `/services/` | Family medicine, diabetes & thyroid, infectious diseases, dental, lab, pharmacy. Short and factual. |
| About | `/about/` | The history since 1951, Dr N. Ramanathan, "Visranthi", the family approach. |
| Contact & directions | `/contact/` | Both sites, a map link (no embed, no key), the landline, WhatsApp and email. |
| Notices | `/notices/` | Past and current notices (holidays, doctor away). |
| Book (S4, later) | `/book/` | A booking-request form. Nothing collected until the owner approves. |
| Admin (see below) | `/admin/` | The owner's editing screen. |

Old URLs (`/aboutus`, `/team`, `/locate.html`, `/services`, `/info`) get small redirect pages so old links keep working.

## Proposed design elements (not yet approved)
- **Type:** system fonts only. Android supplies Noto Sans Tamil, which keeps the page light. Base size 18 px, line height 1.6 for Tamil.
- **Colour:** a warm off-white "paper" background, one deep ink colour, and one accent taken from the hospital's own signage. Contrast at least WCAG AA, aiming for AAA on body text.
- **Status chip:** "Open now / Closes 1:30 PM / Closed today". Every notice shows its date, and a notice past its end date hides itself.
- **Doctor timetable:** printed-style rows of day, time and site, not profile cards.
- **Action bar:** Call, WhatsApp and Directions, fixed at the bottom of the screen on a phone. Tap targets at least 48 px.
- **Leaflet page:** large readable text, simple illustrations, a "Reviewed by Dr …, <date>" line, Share on WhatsApp and Print buttons. A print stylesheet turns it into an A4/A5 handout.
- **Language switch:** a plain link (EN ↔ தமிழ்) to the matching page. No cookies are needed.
- **Icons:** a few inline SVGs. No icon font and no emoji.
- **Images:** real photos only, as the owner gives them, compressed (AVIF/WebP) and lazy-loaded.
- **Budget:** the first view under about 100 KB, almost no JavaScript, Lighthouse checks on mobile, no trackers and no third-party scripts (cookie-free counting allowed, see the decisions log).

## App behaviour (proposal, 2026-12-23: owner says "site should function as an app")
- **Now (S1): an installable PWA.** A web manifest plus a small service worker (a few KB): home-screen icon, opens full screen, works offline.
- **Caching:** Today, notices and timings are network-first (an offline copy is shown with "last updated <time>"). Leaflets and pages are cache-first. Leaflets the patient opened stay available offline.
- **Phone layout:** a bottom tab bar (Today, Doctors, Leaflets, Contact) in the installed app and on small screens.
- **Later:** web push reminders (Android Chrome; iPhone only once the app is installed). A Play Store app (a wrapper around the same PWA) only if bookings or reminders need it. No separate codebase.

## SEO and local search (proposal)
Visit counting measures; it does not rank the site. What ranks a local clinic:
- **Google Business Profile** for each site (hospital, clinic, dental). This is what shows in "doctor near me" and on Maps. The owner claims it; the hours and phone number must match the website.
- **The same name, address and phone everywhere** (site, Google profile, JustDial/Practo if listed).
- **Structured data** (schema.org `MedicalClinic` / `Physician`, `openingHoursSpecification`, `geo`) on every page, generated from `content/*.yml`.
- **Tamil and English pages** linked with `hreflang`. Tamil searches have little competition.
- **Leaflets as web pages** so "BP salt Tamil"-style searches can find them.
- **Speed and mobile** (Core Web Vitals count towards ranking), titles and descriptions per page, `sitemap.xml`, `robots.txt`, and the custom domain `ramanathanhospital.in` when the owner chooses.
- **Google Search Console** (free; ownership verified by a meta tag or DNS, nothing loaded in visitors' browsers) shows which searches bring people in.

## Editing the content: the "settings page with admin login" (proposal)
GitHub Pages serves static files only, so a login cannot live on the site itself. The answer is to keep all editable facts in plain data files in this repo:

    content/doctors.yml   content/sites.yml   content/timings.yml
    content/notices.yml   content/leaflets/<topic>.md (one per leaflet)   content/contact.yml

These are edited through a git-based CMS: a form screen where the owner signs in with GitHub. Saving commits the file, and the site rebuilds in about a minute.
- **Option A (recommended to start): Pages CMS.** Open source, hosted, no server to run. One config file (`.pages.yml`) defines the forms. Sign-in is with GitHub, so only accounts with write access to this repo can edit.
- **Option B: Sveltia CMS at `/admin/`** on the site itself. Needs a small free Cloudflare Worker for the GitHub sign-in.
- **Fallback:** edit the YAML on github.com, from a phone if need be.
- **Later (S3):** notices and the week's timings come from Avantage automatically. The CMS keeps doctors, leaflets and pages.

All three keep the data as plain files in this repo, so any AI agent can edit the same files.

## Avantage integration (future, owned by the Avantage session)
- **S2:** each health-information topic in Avantage stores a leaflet URL from this site (`/leaflets/<topic>/`) and sends it on WhatsApp.
- **S3:** Predator writes `notices.json` / `today.json` (no patient names) and pushes it here or to the relay. The site reads it with a few lines of JavaScript and falls back to the static timings. Nothing on the internet connects to Predator.
- **S4:** the booking form posts to the Hetzner relay. Predator pulls the requests and the desk confirms. Needs the owner's privacy decision first.

## Decisions log
- 2026-12-23 19:23 IST: cookie-free visit counting allowed. Owner: "yeah" (to "Allow cookie-free visit counting?"). It records page views only, never people: no cookies, no personal data. Which tool (Cloudflare Web Analytics, GoatCounter or self-hosted Umami) is still open.
- 2026-12-23 19:23 IST: leaflets are web pages, not PDFs. Owner: "instead of PDF, shall we serve as static pages? that way, we can keep it uptodate as well". Each leaflet is a Markdown file edited in the CMS; a print stylesheet makes the page into a handout. Existing PDFs are converted by retyping the text (Tamil OCR is unreliable), checked by the owner.

## Next
1. Gemini's reply is in (`docs/gemini-reply-2026-12-23.md`); my assessment is in `docs/gemini-review-2026-12-23.md`. Owner: approve or change the verdicts.
2. Owner decides: the GitHub account (backup copy vs new main repo), the host (GitHub Pages vs Cloudflare Pages), Tamil at `/`, and Sveltia CMS.
3. Owner: confirm the facts (doctors, qualifications, TNMC numbers, timings, phones) and review the 7 draft leaflets in `content/leaflets/` (clinical points listed in the review). Attach the BP & salt and GDM PDFs.
4. Then: mockups (screenshots), followed by S1 in chunks.
