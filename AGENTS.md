# AGENTS.md: rules for any AI maintainer (Claude, Gemini, ChatGPT/Codex or another)

This file is the single source of instructions. `CLAUDE.md` and `GEMINI.md` only point here. Everything an agent needs is in this repo. No tool-specific memory, skills or plugins are needed.

## Read first
1. `SITE.md`: status, decisions (with the owner's words and dates) and what is next.
2. `docs/`: briefs and design notes.

## The owner
Dr K Prakash, a doctor at the hospital. They decide; you propose.
- Build nothing without their yes. Work in chunks: change, check, screenshot, commit, then a short report ending in one question.
- Never push to `master`. Merging to master publishes the live site and needs the owner's explicit yes. Work on a branch.
- Timestamps in IST: `TZ='Asia/Kolkata' date '+%Y-%m-%d %H:%M IST'`.
- Record every decision in `SITE.md` with the date and the owner's words. Never claim something works unless you checked it.

## Hard rules
- No patient names, phone numbers, photos or any other patient data, ever. Doctor names and photos only as the owner provides them.
- No trackers, cookies, third-party scripts or embeds. The only analytics allowed is cookie-free page-view counting with no personal data (decided 2026-12-23, see SITE.md). No API keys in the repo.
- Facts (doctors, timings, phone numbers) come only from `content/*.yml`, which the owner confirms or edits. Never invent them.
- Leaflets are web pages (`content/leaflets/<topic>.md`), not PDFs. A leaflet's URL (`/leaflets/<topic>/`) never changes once published; a revision edits the same file and updates its "reviewed" date.
- No filler copy, stock photos, fake testimonials or statistics, emoji icons, or generic gradient "AI" styling.
- Performance budget: first view about 100 KB or less, little or no JavaScript, accessible (large text, AA contrast or better, 48 px tap targets).

## How to work (any agent)
- Edit content in `content/*.yml`, and layout and style in the site source. Use only standard tools (git, Node/npm), so any agent or human can run them.
- Before committing, run the build and the checks (commands to be added in S1 and listed here).
- Avantage (the clinic app, a separate repo) owns the leaflet-link field, the Predator push and the booking relay. When the site needs something from Avantage, tell the owner what to ask there.
