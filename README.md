# freediQ by Bahijix — Free YouTube Research, SEO, Competitor Studio & AI Creator Workspace

**freediQ by Bahijix** is a bilingual (**Arabic RTL / English LTR**) YouTube research, SEO, competitor teardown, and AI video production workspace. It combines live public YouTube market analytics, real YouTube & Google autocomplete intent discovery, a Google Studio-style **Competitor Video Studio** with **AI Vision thumbnail analysis**, a synced **AI Script & Video Director** shot table, a **Thumbnail Studio** with mobile/competitor feed previews, and a persistent **Priority Basket & Video Projects Hub** with Excel (`.csv`), Text (`.txt`), and printable HTML/PDF exports.

> **Suggested GitHub repository description:** Bilingual YouTube creator toolkit for market & competitor research, exact video tag spying, AI Vision thumbnail teardown, YouTube/Google autocomplete intent, A/B title scoring, synced AI scripts & shot planning, and video project briefs.

[GitHub repository](https://github.com/bahijixx/FreediQ) · **Live app:** [https://bahijixx.github.io/FreediQ/](https://bahijixx.github.io/FreediQ/) · **Author:** [Bahijix](https://www.youtube.com/@bahijix)

## GitHub Topics

Add these as repository **Topics** in GitHub repository settings. Topics are separate from README text; listing them here does not apply them automatically.

`youtube` · `youtube-analytics` · `youtube-seo` · `youtube-keyword-research` · `youtube-creator-tools` · `competitor-analysis` · `content-gap-analysis` · `ai-content-creation` · `youtube-script-generator` · `video-planning` · `thumbnail-design` · `multimodal-ai` · `arabic` · `bilingual` · `react` · `typescript` · `vite` · `tailwindcss`

### Target Search Terms

YouTube competitor analysis, YouTube SEO tool, YouTube tag extractor, YouTube keyword research Arabic, bilingual Arabic English YouTube tool, YouTube autocomplete search intent, AI YouTube script writer, video shot list planner, YouTube thumbnail analyzer AI Vision, YouTube title A/B analyzer, 1of10 outlier multiplier, YouTube creator project planner.

---

## Screenshots

> Add real PNG captures from the running app under `docs/screenshots/` using the filenames below so they render automatically on GitHub and improve image search discovery.

| Screen | Preview |
| --- | --- |
| **Market Explorer & Quick AI Card** | `![freediQ Market Explorer showing YouTube demand, difficulty, opportunity scores, outlier videos, and Quick AI recommendations](docs/screenshots/01-market-explorer.png)` |
| **Competitor Video Studio (AI Vision Teardown)** | `![freediQ Competitor Video Studio comparing competitor title score, tags, description, and AI Vision thumbnail critique side-by-side](docs/screenshots/02-competitor-studio.png)` |
| **Exact Video Tag & SEO Spy Modal** | `![freediQ exact video tag spy modal showing extracted tags, 500-character YouTube quota bar, hashtags, and full description](docs/screenshots/03-video-seo-spy.png)` |
| **Keywords, Autocomplete Intent & Tag Gap Finder** | `![freediQ Keywords Lab with YouTube and Google autocomplete intent tags, 500-char Tag Pack builder, and Competitor Tag Gap Finder](docs/screenshots/04-keywords-gap-finder.png)` |
| **Synced AI Script & Video Director** | `![freediQ unified script and shot list table synced with keyword-aware shooting style detection](docs/screenshots/05-ai-script-director.png)` |
| **Thumbnail Studio & Mobile Competitor Preview** | `![freediQ Thumbnail Studio with live prompt builder and YouTube mobile/desktop/sidebar feed preview](docs/screenshots/06-thumbnail-studio.png)` |
| **Priority Basket & Video Projects Hub** | `![freediQ Priority Basket and Video Projects Hub with ordering, pinning, and CSV/TXT/printable PDF brief exports](docs/screenshots/07-priority-projects.png)` |

---

## Product Sections & Capabilities

API-powered research uses the visitor's own **YouTube Data API v3** key and optional **Gemini**, **OpenAI**, or **Anthropic (Claude)** API key. All freediQ scores, grades, and opportunity labels are transparent mathematical calculations derived from the returned public sample—never official YouTube rankings, private YouTube Studio analytics, or fabricated search-volume figures.

### 1. Market Explorer — Bilingual YouTube Competitor Research

- Searches public YouTube videos with **bilingual Arabic + English query support** (e.g., `شرح أداة vidIQ`), automatic alias expansion for popular tech brands and creator tools, and filter-drop diagnostics with one-click relax options.
- Includes **"Match YouTube Search"** mode (`days: all`, primary `relevance` ordering preserved with `ytRank`, and direct YouTube comparison link) alongside momentum/outlier discovery mode.
- Filters by country, search language, publish window, duration, excluded words, strict language, and local-signal priority (`localOnly` / `localFirst`).
- Displays market **Demand**, **Difficulty**, **Opportunity**, **HHI Monopoly Concentration**, **recommended winning duration**, **Best Time to Publish** heatmap (from competitor timestamps), and **true 1of10 per-channel outlier baselines** (comparing each video against its own channel's recent median views).
- Includes a **Quick AI Recommendations** card directly above results after search, summarizing winning titles, tags, description hook, differentiation angle, thumbnail direction, and top competitors.
- Features an upgraded **Video Tag & SEO Spy Modal** showing exact extracted `tags` as clickable copyable chips with YouTube's **500-character quota bar**, extracted `#hashtags`, full competitor description viewer (up to 2,500 chars), high-res thumbnail preview, honest Studio-empty-tags fallback (extracting title keywords & hashtags when hidden tags are omitted), one-click **Send Tags to Gap Finder / Tag Pack**, **Open Full Teardown**, and **AI Plan & Script for This Video**.
- Supports CSV export, Watchlist saving, and snapshot comparison over time.

### 2. Competitor Video Studio — Side-by-Side Teardown & AI Vision

- Paste any YouTube video URL (`watch?v=...`, `youtu.be/...`, `shorts/...`, or 11-character ID) or jump directly from any Market Explorer result.
- **Sticky side panel:** HD thumbnail preview, channel metadata, publish date, duration, **Title Strength vs. Market Average** comparison bar, views, VPH, true channel outlier multiplier, SEO score, and quick links.
- **Side-by-side AI upgrade cards:**
  1. **Titles:** Competitor title & live score vs. AI-generated stronger original titles with angle labels, live scores, A/B testing, Copy, and **Prioritize**.
  2. **Tags:** Exact competitor tags (with 500-char quota bar) vs. AI competing 4-tier tag set (`<= 500` chars) with **Send to Gap Finder**, Copy All, and **Prioritize**.
  3. **Description & Hashtags:** Full competitor description and extracted hashtags vs. upgraded SEO description (hook above the fold, `00:00` chapters, engagement question, 2–3 targeted hashtags).
  4. **AI Vision Thumbnail Analysis:** Sends the actual competitor thumbnail pixels (via SSRF-restricted `/api/proxy-image` on the server or CORS fallback) to your configured **Gemini**, **OpenAI**, or **Claude** Vision model, returning an honest mobile-CTR critique, 0–3 bold thumbnail words, and a concrete English photographic art-direction prompt ready to open in **Thumbnail Studio** or save to **Priority Basket**.

### 3. Keywords & Autocomplete Lab — Search Intent, Tag Pack & Gap Finder

- Fetches **live YouTube and Google autocomplete suggestions** with automatic query modifiers (how-to, best, vs, price, review) and classifies phrases by **search intent** (`howto`, `comparison`, `commercial`, `question`, `trending`, `informational`)—no fake monthly search volume numbers.
- **Batch Keyword Ranker:** Compares up to 5 keywords against live YouTube result samples, scoring estimated Demand, Difficulty, Title Saturation, Small-Channel Breakout %, HHI Monopoly, and Opportunity.
- **500-Character Optimal Tag Pack Builder:** Automatically builds balanced 4-tier tag packs (Primary, Long-Tail, Breakout, Related/Entities) within YouTube's exact 500-character budget (accounting for commas and multi-word quotes), copyable as comma-separated tags or hashtags, or sent straight to **Priority Basket**.
- **Competitor Tag Gap Finder:** Paste your draft tags to instantly reveal high-performing tags competitors use that you are missing.
- Optional AI keyword expansion grounded strictly in the real sample.

### 4. Title Analyzer A/B

- Scores single titles or compares **Title A vs. Title B** side-by-side against your target keyword and market average length.
- Shows realistic **mobile and desktop feed truncation previews**, character/word counts, keyword placement checks, power-word/number signals, AI rewrite suggestions with distinct psychological angles, and rival title benchmarks from the current search.
- Includes one-click **Prioritize** on both the A/B winner and AI-rewritten suggestions.

### 5. Channel & Gap Analysis

- Accepts a YouTube channel URL, `@handle`, or channel ID (`UC...`), retrieves public channel metrics and recent uploads, and benchmarks every video against the **channel's own median views** (true outlier logic).
- Supports **head-to-head two-channel comparison**, top public tag frequency, duration share, breakout winners, underperformers, and optional AI channel growth audit with original series ideas.

### 6. AI Strategy, Retention Script, 30s Hook Analyzer & SEO Checklist

- Builds holistic video plans scoped to the **Market**, a **Channel**, or a specific **Competitor Video**—powered by embedded, hidden expert system prompts structured with explicit `<role>`, `<rules>`, `<structure>`, and `<avoid>` frameworks (high-AVD spoken pacing, anti-intro mandate, mini open loops every 60–75s, bracketed B-roll cues, mobile + TV packaging synergy, zero fabricated metrics).
- Supports **Arabic**, **Moroccan Darija**, **English**, and **French** report/script output.
- **Unified Synced Scene Table:** Keeps every spoken script line locked directly to its corresponding shot, angle, camera movement, lighting, audio/SFX, on-screen text, and B-roll note.
- **First 30-Second Hook Generator & Retention Analyzer:** Generates 3 distinct zero-filler opening hooks (Bold Contrast/Proof, Costly Mistake/Question, Direct Result Tease), scores word count and pacing live, pushes any chosen hook directly into Scene 1, or saves it to your active project.
- **Interactive Pre-Publish SEO Checklist:** Tracks title, description, tags, hook, synced scenes, and thumbnail verification readiness live before publishing.

### 7. Video Director — Keyword-Aware Shot Planner

- Automatically detects the **shooting niche profile** from your active search keyword or video title (comparison, tech review, unboxing, tutorial, cooking, vlog, finance, news, fitness, documentary, or general) and recommends matching shooting style, shot size, pacing, lighting hints, and B-roll ideas—all editable.
- Shares the **exact same synced scene table** with AI Strategy so script lines and shot directions never drift apart.
- Generates gap-free timecoded shot lists from `00:00` to the full runtime and refines them with your selected AI provider.

### 8. Thumbnail Studio — Prompt Builder & Mobile/Competitor Preview

- Interactive photographic prompt builder covering aspect ratio (`16:9`, `9:16`, `1:1`), camera & lens (`DSLR 50mm`, `24mm Wide`, `Macro`, `85mm Bokeh`, `Smartphone POV`, `Top-Down Flatlay`), visual style, composition, lighting, bold text overlay (`0–3` words), uploaded reference images, and web reference image URLs with assigned roles.
- Supports direct **AI prompt enhancement**, optional **Gemini image generation** (when configured with an image-capable paid Gemini key), undo history, **Prioritize** button, and receiving Vision-generated prompts directly from **Competitor Video Studio**.
- Includes a **Mobile / Desktop / Sidebar Feed Previewer** showing your thumbnail (with optional safe-zone overlay) right alongside real competitor videos from your current market search.

### 9. Priority Basket & Video Projects Hub

- A universal **`Prioritize` (`أولوية`)** button across Market Explorer, Competitor Video Studio, Keywords Lab, Title Analyzer A/B, AI Strategy, and Thumbnail Studio collects any **title, tags, description, hashtag, thumbnail prompt, idea, 30s hook, or script** into your active **Video Project**.
- Supports **multiple saved projects** persisted in `localStorage` with workflow status (`Idea` / `Filming` / `Ready`), item type filters, up/down reordering, star pinning, inline personal notes, manual item entry, and linked production snapshots (saved hook & synced scenes with one-click resume in **AI Plan** or **Video Director**).
- **One-click exports:**
  - **Excel (`.csv`)** with UTF-8 BOM for clean Arabic spreadsheet rendering.
  - **Plain Text (`.txt`)** organized by priority, hook, assets, and synced shots.
  - **Printable Production & Publish Brief (`.html` / Save as PDF)** with built-in clean print stylesheet.

### 10. History, Watchlist & My Accounts

- **History & Watchlist:** Keeps up to 20 recent market snapshots (with view-growth delta tracking when re-running searches) and up to 80 saved competitor videos locally in your browser.
- **My Accounts (Bahijix):** Branded creator showcase with links to YouTube, Instagram, TikTok, and Facebook plus latest public YouTube uploads via `/api/bahijix-videos` (Node server) with fallback support.

### 11. Settings, Language & Theme

- Configure **YouTube Data API v3** key and choose between **Gemini**, **OpenAI**, or **Anthropic (Claude)** with dynamic model discovery, connection tests, and optional Gemini image generation toggle.
- Switch instantly between **Arabic (RTL)** and **English (LTR)**, and **Dark / Light** themes.

---

## How the Scores Work

All metrics are computed transparently in client-side TypeScript (`src/lib/analytics.ts` and `src/lib/ai.ts`) from public YouTube Data API samples:

### Video Momentum Score (`0–100`)
- **45%** Speed (normalized Views per Hour)
- **25%** Views-to-Subscribers ratio (`V/S`)
- **15%** Weighted Engagement (`(likes + 3 × comments) / views × 100`)
- **15%** Video Metadata SEO Score (`0–100`)

### Video Metadata SEO Score (`0–100`)
- **Title fundamentals (42 pts):** keyword in first 42 chars (`20`), optimal length 40–68 chars (`14`), number/bracket/power word (`8`)
- **Description fundamentals (30 pts):** keyword in first 160 chars (`10`), rich description `>= 200` chars (`10`), `00:00` chapters (`5`), `#hashtags` (`5`)
- **Tag fundamentals (28 pts):** `>= 8` tags (`16`), total budget `160–500` chars (`12`)

### Market Opportunity Metrics (`0–100`)
- **Demand (`0–100`):** Logarithmic blend of median VPD (`55%`) and top-10 average VPH (`45%`)
- **Difficulty (`0–100`):** Channel authority (`35%`) + exact title match % (`25%`) + exact tag match % (`15%`) + normalized HHI channel monopoly (`25%`)
- **Small-Channel Breakout Score:** Share of `< 50K`-sub channels outperforming `0.85 × median VPH` or achieving `V/S >= 1.5`
- **Overall Opportunity (`0–100`):** `0.40 × Demand + 0.35 × (100 - Difficulty) + 0.25 × Breakout`

### Batch Keyword Ranker (up to 5 keywords)
- Samples up to 25 public YouTube videos per keyword.
- **Demand:** log-scaled median VPD
- **Difficulty:** `0.40 × Authority + 0.30 × Exact Title % + 0.30 × HHI Monopoly`
- **Opportunity:** `0.40 × Demand + 0.35 × (100 - Difficulty) + 0.25 × Small-Channel % (<50K subs)`

### 1of10 Channel Outlier Multiplier
- When fetched, divides a video's views by **its own channel's recent median views** (sampled from up to 15 recent uploads), highlighting videos genuinely overperforming relative to their creator's baseline rather than raw channel size.

### Demo Data
- Demo Data buttons display synthetic examples strictly to explore the interface and formulas. Never treat demo numbers as real market evidence.

---

## Tech Stack & Architecture

- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS v4, Lucide Icons, Recharts.
- **Server (`server.ts`):** Express + Vite dev middleware exposing lightweight public helper routes:
  - `/api/health` — server health check.
  - `/api/suggest` — YouTube & Google autocomplete proxy with caching and intent modifiers.
  - `/api/bahijix-videos` — YouTube RSS feed resolver with in-memory caching.
  - `/api/proxy-image` — SSRF-protected image proxy strictly allowlisted to official YouTube thumbnail hosts (`i.ytimg.com`, `img.youtube.com`, `yt3.ggpht.com`) returning base64 data for **AI Vision thumbnail analysis**.
  - `/api/download-standalone` — downloads the built single-file standalone bundle (`dist/standalone.html`).
- **Standalone Export:** `npm run build` compiles the Vite app **and** runs `scripts/build-standalone.mjs` to output a portable single-file HTML bundle (`dist/standalone.html` / `freediQ-Bahijix.html`).

---

## Getting Started

```bash
# 1. Install dependencies
npm install

# 2. Run the full development server (React + Express proxy routes)
npm run dev

# 3. Type-check and build both web dist/ and portable dist/standalone.html
npm run lint
npm run build
```

1. Open the app in your browser and go to **Settings**.
2. Enter your **YouTube Data API v3** key for live video, channel, and single-video teardown searches.
3. Choose an AI text provider (**Gemini**, **OpenAI**, or **Anthropic / Claude**) and paste your key to enable **Quick AI**, **Competitor Teardown & Vision**, **AI Strategy & Scripts**, **30s Hook Generator**, **Director refinement**, and **Thumbnail prompt enhancement**.
4. Optionally enable **paid Gemini image generation** in Settings if you want thumbnails generated directly inside the app.

---

## API Keys, Privacy & Security

- **Memory-only API keys:** API keys stay strictly in browser runtime memory while the page is open and are **never** written to `localStorage` or committed to the repository.
- **Local browser storage:** Only non-secret workspace data is persisted in `localStorage`: language, theme, branding preferences, search history snapshots (max 20), watchlist videos (max 80), saved **Video Projects / Priority Basket** (max 50), and the non-secret image-API toggle.
- **Direct provider requests:** YouTube, Gemini, OpenAI, and Anthropic calls go directly from your browser using the keys you provide. Always apply provider-side API key restrictions, spending caps, and referrer limits.
- **Strict image proxy allowlist:** `/api/proxy-image` only permits `https://` requests to official YouTube image hosts with a 5 MB limit and 8-second timeout to prevent SSRF abuse.
- **No private Google/Studio access:** freediQ cannot read private YouTube Studio CTR, impressions, retention curves, revenue, or audience geography.

---

## SEO Notes for the Deployed Website

A GitHub `README.md` helps developers, creators, and search engines understand the repository, but on-page website SEO depends on the deployed HTML entry point (`index.html`):

1. **Keep `<meta name="description">`, `og:description`, and `twitter:card` synced** with the latest features (note: update older descriptions mentioning "prompt gallery" to reflect **Competitor Video Studio, AI Vision thumbnail analysis, and Priority Projects**).
2. Add a `<link rel="canonical">` pointing to your primary production URL and a branded `1200×630` `og:image` preview card.
3. Add a favicon and truthful `WebApplication` JSON-LD structured data block.
4. If expanding into a public SaaS/docs site, publish dedicated crawlable landing pages for each major workflow (Competitor Teardown, Tag Spy & Gap Finder, Title A/B Analyzer, Script & Director Studio) rather than thin keyword pages.
5. Verify indexing, canonical tags, and mobile Core Web Vitals in Google Search Console.

Avoid keyword stuffing or misleading promises like "guaranteed #1 ranking" or "guaranteed viral views."

---

## Disclaimer & Author

This project is not affiliated with, sponsored by, or endorsed by YouTube, Google, OpenAI, Anthropic, vidIQ, or TubeBuddy.

Created by **Bahijix**.

[YouTube](https://www.youtube.com/@bahijix) · [Instagram](https://www.instagram.com/bahijix/) · [TikTok](https://www.tiktok.com/@bahijix) · [Facebook](https://www.facebook.com/bahijix)

© Bahijix. All rights reserved. Add a `LICENSE` file if you intend to grant others explicit permission to use, modify, or redistribute the code.
