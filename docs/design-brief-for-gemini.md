# Design brief: Ramanathan Hospital website revamp

Paste everything below the first line (---) into Gemini, in the same Gemini account that made the leaflet PDFs.
If Gemini says it can't see those earlier chats, attach the leaflet PDFs to the message as well.
Bring back both parts of its reply: Part 1 (the critique) and Part 2 (the leaflet files).
Final version, 2026-12-23 19:25 IST.

---

I'm redesigning a small hospital's public website, and I have two tasks for you:
- **Part 1:** an expert critique of the design direction before anything is built. Please be blunt. Tell me what is wrong, what is missing and what you would do differently, and give reasons.
- **Part 2:** convert the patient leaflets you made for us earlier (as PDFs) into web-page source files.

Another AI agent will build the site from your answer, so be concrete.

# Part 1: Design critique

## The hospital
- Dr. Ramanathan Hospital, Thanjavur, Tamil Nadu, India. A family-run private hospital founded in 1951 by Dr. N. Ramanathan. Today it is mainly an outpatient practice (family medicine, a diabetes and thyroid centre, infectious diseases, a dental clinic), with a lab and a pharmacy.
- Two sites in the same town: the hospital on Trichy Road and a memorial clinic on East Main Street. Different doctors keep different hours at each site on different days.
- The old tagline is "healthcare. rehumanized." The founder's idea was to treat the whole person and the family, not "a case".

## Who uses the site
- Patients and their families in and around Thanjavur. Many read Tamil first. Many are older or are their elderly parents' caregivers. Most use cheap Android phones on patchy 4G, and they come from a WhatsApp link.
- Their questions, in order: Is the doctor in today? When, and at which site? How do I call or WhatsApp? How do I get there? Then: the patient leaflet the doctor sent me.

## Goals
1. Replace a 2017 Jekyll site (out-of-date timings, "under construction" pages) with something trustworthy and current.
2. Patient leaflets (mostly Tamil, e.g. "BP and salt") as web pages at permanent URLs, listed by topic. They are web pages rather than PDFs, so they can be kept up to date, searched and read on a phone, and they print as handouts. The clinic's records app sends these links over WhatsApp, so every leaflet sent brings a patient to the site.
3. Later: a live "today" notice (doctor away, closures, this week's timings) pushed from the clinic as a small public JSON file.
4. Later still: booking *requests* that the front desk confirms.
The habit we want: patients open the site to check "is the doctor in today?"

## Hard constraints
- A static site. Hosting is still open: GitHub Pages (free, no server to look after) or the owner's Hetzner VPS (one box for the site and the future booking relay). No database or server-side CMS, no third-party widgets, no trackers and no cookies (only cookie-free page-view counting with no personal data), and never any patient data.
- Fast: first view under about 100 KB in total and usable on slow 3G. Little or no client JavaScript.
- Accessible: large base text (about 18 px), strong contrast, big tap targets, works with the system font size turned up.
- Bilingual Tamil and English. To keep the page light, I plan to use system fonts (Android ships Noto Sans Tamil) and no web fonts.
- Honest content only: no stock photos of smiling models, no invented testimonials or statistics, no generic "AI website" look (purple gradients, glass cards, emoji icons, filler copy).

## Who edits it
- The owner is a busy doctor, not a developer. They want a "settings page" where they sign in and change doctors, timings, phone numbers, notices and leaflets themselves.
- The plan: all facts live in plain data files (YAML) in the git repo. The owner edits them through a git-based CMS form (Pages CMS or Sveltia CMS) with a GitHub sign-in, and the site rebuilds in about a minute.
- Maintenance must not depend on any one AI vendor. Claude, Gemini or ChatGPT should each be able to take over from the repo alone, using an AGENTS.md rules file and a SITE.md decision log.

## Pages
- **Home, "Today":** each site's status and hours for today, the doctors on duty, big Call and WhatsApp buttons, directions, and the current notice.
- **Doctors:** one entry per doctor with qualifications, specialty and the weekly timetable at each site.
- **Timings:** a full week grid by site and doctor. On a phone it collapses to one day at a time.
- **Leaflets:** a topic list; each leaflet is its own page with large text, a "reviewed by, date" line, and Share on WhatsApp and Print buttons. Every leaflet page also shows the timings strip.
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
4. Leaflet page UX for older users opening the link from WhatsApp: layout, reading level, illustrations, and how the print version should look as a clinic handout.
5. Trust signals that are real and not fluff, for a small Indian family hospital.
6. Anything in the performance or accessibility plan you would change, especially for Tamil text rendering.
7. Common mistakes on Indian clinic websites that we should avoid.
8. Hosting: GitHub Pages for the static site plus a separate small relay for bookings, versus everything on one Hetzner VPS (with Cloudflare in front). Which would you choose for a small hospital with no IT staff, and why?
9. Owner editing: is a git-based CMS the right "settings page" for a non-technical doctor? What would you change so that a stale timing or a wrong phone number is hard to publish by mistake?
10. App: we plan for the site to behave like an app from day one, as an installable PWA (home-screen icon, timings and saved leaflets work offline, "Today" always fetched fresh when online). A Play Store app would come only if push reminders or bookings need it. Is a PWA right for this audience? How would you prompt older users to install it without nagging them, and how do we stop an offline copy from showing wrong timings?

Answer each of the 10 questions under its number. Then give your own top 5 recommendations in order of importance.

# Part 2: The patient leaflets

You made a set of patient education leaflets for this hospital as PDFs: mostly Tamil, the first on blood pressure and salt. We are turning them into web pages so they can be kept current. Each leaflet becomes one Markdown file in the site's repository.

**Where the text comes from:**
1. If you can see the earlier conversations in which you made these leaflets, use the original text from them, and tell me which conversations you used.
2. Otherwise, use the PDFs attached to this message.
3. If neither is available, say so plainly, and don't write any leaflet from memory or invent one.

**For each leaflet, output one fenced code block in exactly this format:**

````
---
slug: bp-salt              # short English, lowercase, hyphens; becomes the URL /leaflets/bp-salt/ and must never change
lang: ta                   # language of the body: ta or en
title_ta: "..."            # Tamil title
title_en: "..."            # English title
topic: "Blood pressure"    # topic group, in English
summary_ta: "..."          # one sentence, for link previews and search
reviewed_by: ""            # leave empty: the doctor fills this in
reviewed_on: ""            # leave empty
source: "PDF: <file name> | chat: <date or title>"
---

(The body in Markdown: ## headings, short paragraphs, bullet lists, **bold** for the key actions. No HTML, no images, no emoji.
Where the PDF had a picture or a table that matters, write [IMAGE: what it shows] or rebuild the table in Markdown.)
````

**Rules:**
- Keep the medical content exactly as in the original. Fix only spelling and formatting.
- If you think something is medically outdated, unclear or risky, don't change it. List it under "For the doctor to check" after the code block.
- Plain, everyday Tamil at a level an older patient can read. Short sentences.
- No patient names or details of any kind.
- After the last leaflet, give a table with each slug, its English title, its source, and anything you couldn't read.
