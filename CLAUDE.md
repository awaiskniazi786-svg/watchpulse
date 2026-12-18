# WatchPulse — Master Agent & AdSense Recovery Handbook

> **Local-only file:** Do NOT commit `CLAUDE.md` to git so it is never deployed to `watchpulse.online`.

---

## 1. Project Overview & Identity
- **Live URL:** `https://watchpulse.online/`
- **Hosting:** Cloudflare Pages (auto-deploys on push to `main` of `https://github.com/awaiskniazi786-svg/watchpulse.git`).
- **Owner / Author:** **Awais K** (`Founder & Editor`, `contact@watchpulse.online`) — transparent one-person independent publication.
- **STRICTLY BANNED:** Never use `"Alex Mercer"`, `"Lead Editor"`, `"WatchPulse Editorial Team"`, or imply a multi-person newsroom. Never expose personal `@gmail.com` in HTML (Contact form uses private FormSubmit hash token `d2c9dfd6f5df82804650dedfb7db65dd`).
- **Active 3-Week AdSense Recovery Plan:**
  `C:\Users\Awais K\.gemini\antigravity\brain\02c543a0-8090-4f8c-99d8-2c5c5fa33525\adsense-3-week-recovery-plan.md`
  Always read this file first to see today's scheduled task, and mark completed days `✅ DONE`.

---

## 2. Why AdSense Rejected Us Previously & How We Win on Jan 4, 2027
- **Previous Rejections:** Rejected twice in Month 1 (latest: Dec 13, 2026) with **`Low value content`**.
- **Root Causes Already Fixed (Dec 14, 2026):**
  1. AdSense script was loading on ~190 thin `/movie/*`, `/tv/*`, filtered catalog, and legal pages → **Fixed:** AdSense now loads ONLY on editorial pages (`guide-*.html`, `review-*.html`, `guides.html`, `about.html`, and conditionally on `index.html` ONLY when not on `/movie/*`, `/tv/*`, or filtered URLs).
  2. Author pen name `"Alex Mercer"` + `"Editorial Team"` conflicted with real profiles → **Fixed:** Switched to **`Awais K` (Founder & Editor)** across all 40 files with an honest solo bio.
  3. Homepage hid editorial writing below the catalog → **Fixed:** Added sleek `Latest Guide` bar above Trending Movies (keeping the clean WatchPulse app aesthetic).
  4. Repetitive AI-style guide templates (`Editorial Analysis:` / `Key Details:` / `Verdict:`) → **In Progress (our 3-week plan):** All 6 homepage guides + 3 Batch 1 guides + 2 new guides are already 100% upgraded; **13 remaining older pages** are scheduled across Dec 18–28.
- **Re-Application Target:** **Monday, January 4, 2027** (after 4-day code freeze Dec 31 – Jan 3 so Googlebot re-crawls all updated `lastmod` pages cleanly).
- **Never delete `watchpulse.online` from AdSense** — keep the existing site entry (`Ads.txt: Authorized`, GDPR CMP `European regulations: 1 active`) and simply click **Request review** on Jan 4.
- **Never add other ad networks** (Ezoic, Monetag, Adsterra, etc.) before AdSense approval.
- **Never rush to 50 guides:** Target **`36` total articles** (`33` guides + `3` reviews) by Dec 30 — natural solo pacing (`2` new guides/week) beats mass-publishing every time.

---

## 3. Repository Architecture & Key Files
- `index.html` — Homepage: 10-second Mood Finder → `Latest Guide` bar → Trending Movies/TV catalog + Search Scanner → 6-card Editorial Guides showcase → Watchlist strip → Editor's Spotlight → SEO/FAQ bento.
- `guides.html` — Full directory of all editorial guides & reviews (4-column desktop grid — **keep 4-column grid**, user prefers it!).
- `guide-*.html` & `review-*.html` — Static editorial articles (currently `32` total: `29` guides + `3` reviews).
- `movie-finder.html` — Standalone 30-second interactive quiz (NO AdSense script).
- `about.html`, `contact.html`, `privacy.html`, `terms.html`, `404.html` — Legal & trust pages (`about.html` has AdSense; `contact`, `privacy`, `terms`, `404` MUST NOT have AdSense).
- `style.css` — Shared stylesheet (currently `?v=20261214b` on `index.html`, `?v=20261130c` on subpages). Always bump `?v=YYYYMMDDx` when editing `style.css` or `app.js`.
- `app.js` — Homepage SPA logic, Mood Finder, Search Scanner (`#searchScannerBar`), guide auto-scroll (`/?q=...`), TVmaze & Wikipedia/Wikidata fetchers, local Watchlist.
- `consent-ui.js` — Floating frosted-glass cookie consent banner synced with Google Consent Mode v2.
- `functions/api/catalog.js` — Cloudflare Pages Function proxying Wikipedia/Wikidata & TVmaze metadata.
- `_redirects` — `/guide -> /guides 301`, `/movie/* -> /index.html 200`, `/tv/* -> /index.html 200`.
- `robots.txt`, `sitemap.xml`, `ads.txt`, `llms.txt`, `README.md`.

---

## 4. Strict AdSense & Data Compliance Rules
- **Publisher ID:** `ca-pub-5022914500809430` (must match `ads.txt`: `google.com, pub-5022914500809430, DIRECT, f08c47fec0942fa0`).
- **Data Attribution:** WatchPulse uses **TVmaze API (CC BY-SA)**, **Wikipedia (CC BY-SA)**, **Wikidata (CC0)**, and **YouTube** (`youtube-nocookie.com`).
- **BANNED Claims:** Never mention `TMDB`, `Availability Checked`, `Check Live Regional Streaming`, or imply live per-country streaming availability tracking. Never imply WatchPulse hosts, streams, or distributes downloadable media files.
- **Noindex Protection:** Keep `/movie/*`, `/tv/*`, `?q=`, `?genre=`, `?lang=`, `?region=`, `?type=`, `?watchlist=`, `?page=2+` strictly `noindex, follow` (handled dynamically in `index.html`).

---

## 5. Editorial Writing & Anti-Template Rules (CRITICAL)
Every rewritten or new guide MUST read like a real, opinionated human critic (**Awais K**):
1. **First-Person Voice:** Use natural `"I"` / `"my"` perspective — real watching habits, specific scene/cinematography/audio craft notes, honest flaws, and *"Skip it if..."* warnings.
2. **BANNED Boilerplate Labels:** Never use repetitive `Editorial Analysis:`, `Key Details:`, `Strengths & Limitations:`, or `Verdict:` boxes across entries.
3. **Unique Structure Per Guide:** Every guide must have its own distinct angle (e.g., intensity dial, time-commitment tiers, completed-vs-ongoing buckets, head-to-head tie-breakers, Fact vs. Hollywood License notes, double-feature pairings, "when it clicks" episode hooks).
4. **Word Count & Fact-Checking:** Target `1,150–1,600+` words per guide. Verify all runtimes, release years, directors, cast, and awards — zero contradictions (e.g., never call a 92-min film "under 90 minutes").
5. **Hero Stills:** Every guide must use a **unique**, verified `HTTP 200` `1280×720` `maxresdefault.jpg` official YouTube trailer frame — **0 duplicates** across all articles.
6. **Visible FAQs:** Every `FAQPage` JSON-LD question MUST appear visibly in the HTML body (`<h2>Frequently Asked Questions...</h2>`).
7. **Consistent Counts Everywhere:** Whenever publishing new guides, update the exact count (`X` articles: `Y` guides + `3` reviews) consistently across `index.html` (including `<noscript>`!), `guides.html`, `about.html`, `llms.txt`, `README.md`, and `sitemap.xml`.

---

## 6. UI Preferences & Technical Rules
- **Clean URLs:** Zero `.html` extensions in internal `<a href="...">` links (`/guides`, `/about`, `/guide-...`).
- **UI Conventions:** Frameless `×` close buttons app-wide; support both Dark Mode and Light Mode (`[data-theme="light"]`); mobile-first `44×44px` tap targets; `All Guides` button without `←` arrow.
- **Strict UTF-8 (No BOM):** On Windows PowerShell 5.1, ALWAYS read/write files using `[System.Text.UTF8Encoding]::new($false)` (`[IO.File]::ReadAllText` / `WriteAllText`) — NEVER use PowerShell `Get-Content` / `Set-Content` for batch HTML edits (causes `â€` mojibake).

---

## 7. Mandatory Pre-Deploy QA, Git Push & Post-Deploy Verification
Before reporting ANY task complete, ALWAYS run:
1. **UTF-8 Mojibake Check:** Confirm `0` occurrences of `[char]0x00E2 + [char]0x20AC` across edited HTML files.
2. **JSON-LD Check:** Parse every `<script type="application/ld+json">` block (`0` errors).
3. **JS/CSS Check (if touched):** Run `node --check app.js` and verify balanced `{` / `}` braces in `style.css`.
4. **Sitemap `lastmod`:** Update `<lastmod>YYYY-MM-DD</lastmod>` in `sitemap.xml` for every edited or newly added URL.
5. **Git Push (Windows OpenSSL TLS fix):**
   ```powershell
   git -c http.sslBackend=openssl push origin main
   ```
6. **Live Verification:** Wait ~8 seconds for Cloudflare Pages deploy, verify every edited/new URL returns `HTTP 200` live on `https://watchpulse.online/...`, and ping **IndexNow** (`https://api.indexnow.org/indexnow`) using the 32-char hex `.txt` key file in the repo root.
7. **Update Plan:** Mark the completed day `✅ DONE` in `adsense-3-week-recovery-plan.md`.

---

## 8. Off-Page & DA Context (For Reference)
- **Live High-DA Profiles/Links:** Product Hunt (`DR 90`), SaaSHub (`DR 74`), Peerlist (`DA 65`), Uneed (`DA 60+`, scheduled free), Quora (`DR 93`), Flipboard (`DR 92`), Substack (`DR 92`), Pinterest (`DR 94`, always link to Substack URLs — Pinterest auto-blocks `.online` directly!), Medium (`DR 95`), Indie Hackers (`DR 80`), Letterboxd (`DR 85`), About.me (`DR 91`), GitHub (`DR 96`), AlternativeTo (in review).
- **Reddit (`u/Stunning_Victory1557`):** 3-year-old account with low karma — only post link-free helpful comments on `r/MovieSuggestions/new/` until karma reaches `50–100+`.
- **Paid Directories:** NEVER pay for BetaList, Uneed fast-track, or Product Hunt ads.
