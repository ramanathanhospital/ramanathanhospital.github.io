# Design brief: Ramanathan Hospital website revamp

Paste everything below the line into Gemini. Written 2026-12-23 18:43 IST.

---

I'm redesigning a small hospital's public website and want an expert critique of the direction before anything is built. Please be blunt. Tell me what is wrong, what is missing and what you would do differently, and give reasons.

## The hospital
- Dr. Ramanathan Hospital, Thanjavur, Tamil Nadu, India. A family-run private hospital founded in 1951 by Dr. N. Ramanathan. Today it is mainly an outpatient practice (family medicine, a diabetes and thyroid centre, infectious diseases, a dental clinic), with a lab and a pharmacy.
- Two sites in the same town: the hospital on Trichy Road and a memorial clinic on East Main Street. Different doctors keep different hours at each site on different days.
- The old tagline is "healthcare. rehumanized." The founder's idea was to treat the whole person and the family, not "a case".

## Who uses the site
- Patients and their families in and around Thanjavur. Many read Tamil first. Many are older or are their elderly parents' caregivers. Most use cheap Android phones on patchy 4G, and they come from a WhatsApp link.
- Their questions, in order: Is the doctor in today? When, and at which site? How do I call or WhatsApp? How do I get there? Then: the patient leaflet the doctor sent me.

## Goals
1. Replace a 2017 Jekyll site (out-of-date timings, "under construction" pages) with something trustworthy and current.
2. Patient leaflets (PDFs, mostly Tamil, e.g. "BP and salt") at permanent URLs, listed by topic. The clinic's records app sends these links over WhatsApp, so every leaflet sent brings a patient to the site.
3. Later: a live "today" notice (doctor away, closures, this week's timings) pushed from the clinic as a small public JSON file.
4. Later still: booking *requests* that the front desk confirms.
The habit we want: patients open the site to check "is the doctor in today?"

## Hard constraints
- Static site on GitHub Pages. No backend, no CMS, no third-party widgets, no trackers or analytics, no cookies, and never any patient data.
- Fast: first view under about 100 KB in total and usable on slow 3G. Little or no client JavaScript.
- Accessible: large base text (about 18 px), strong contrast, big tap targets, works with the system font size turned up.
- Bilingual Tamil and English. To keep the page light, I plan to use system fonts (Android ships Noto Sans Tamil) and no web fonts.
- Honest content only: no stock photos of smiling models, no invented testimonials or statistics, no generic "AI website" look (purple gradients, glass cards, emoji icons, filler copy).

## Pages
- **Home, "Today":** each site's status and hours for today, the doctors on duty, big Call and WhatsApp buttons, directions, and the current notice.
- **Doctors:** one entry per doctor with qualifications, specialty and the weekly timetable at each site.
- **Timings:** a full week grid by site and doctor. On a phone it collapses to one day at a time.
- **Leaflets:** a topic list, each leaflet with a title in Tamil and English, its size and a download button. Every leaflet page also shows the timings strip.
- **About:** the 1951 history, the founder and the "Visranthi" building (meaning "a peaceful abode").
- **Contact and directions:** both sites, with a plain map link (no embedded map).

## Proposed direction (A): "The clinic noticeboard"
The site is a well-kept noticeboard. The first screen answers today's question in large type. It has a warm, paper-like off-white background, one deep ink colour, and one accent taken from the hospital's own signage. The layout is a single column, typography-led, with no hero image. Doctors are shown as a printed-style timetable rather than profile cards. The 1951 heritage appears as a quiet line ("Since 1951") and a real archival photo if the family has one, not as decoration.

## Alternatives
- **(B) Heritage-led:** opens with the founder's story and an archival photograph, uses a serif display face for English, and places the practical information second. It has more character, but the practical answer sits one scroll away.
- **(C) Utility app shell:** a bottom tab bar (Today, Doctors, Leaflets, Contact) that feels like an app and is ready for bookings later. It is efficient, but it risks looking generic and tends to need more JavaScript.

## What I want critiqued
1. Is A right for this audience, or would you blend in B or C? Which parts?
2. Language: open in Tamil by default, English by default, or ask on the first visit? One page carrying both languages, or separate /ta/ and /en/ pages? How should the toggle work and be remembered without cookies or JavaScript?
3. The "Today" screen: what goes above the fold on a 360 × 640 phone, and how should we show "the doctor is away" so that patients trust it and a stale notice does no harm?
4. Leaflet page UX for older users opening a PDF from WhatsApp: should there be an HTML summary as well as the PDF?
5. Trust signals that are real and not fluff, for a small Indian family hospital.
6. Anything in the performance or accessibility plan you would change, especially for Tamil text rendering.
7. Common mistakes on Indian clinic websites that we should avoid.
