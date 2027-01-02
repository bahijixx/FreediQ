# freediQ by Bahijix — Free YouTube Research, SEO, Competitor Studio & AI Creator Workspace

**freediQ by Bahijix** is a free, bilingual (**Arabic RTL / English LTR**) browser-based toolkit for YouTube creators. It brings live public YouTube market analytics, bilingual query research, exact video tag spying, a Google Studio-style **Competitor Video Studio** with **AI Vision thumbnail analysis**, **YouTube & Google autocomplete search intent**, **Title A/B scoring**, a synced **AI Script & Video Director** shot table, a **Thumbnail Studio** with mobile/competitor feed previews, and a persistent **Priority Basket & Video Projects Hub** with Excel (`.csv`), Text (`.txt`), and printable HTML/PDF exports—all packaged in a single portable `index.html` app.

**[Live App](https://bahijixx.github.io/FreediQ/)** · **[اقرأ الدليل بالعربية (README_AR.md)](README_AR.md)** · **[GitHub Repository](https://github.com/bahijixx/FreediQ)** · **[YouTube @bahijix](https://www.youtube.com/@bahijix)**

---

## Screenshots

<p align="center">
  <img src="01-keywords-suggest.png.webp" width="100%" alt="freediQ Keywords &amp; Suggest lab — YouTube &amp; Google autocomplete, optimal tag pack builder, and competitor tag gap finder">
</p>

<p align="center"><em>Keywords &amp; Suggest Lab — autocomplete search intent, 500-character tag pack builder, and competitor gap finder</em></p>

<p align="center">
  <img src="02-video-director.png.webp" width="100%" alt="freediQ Video Director — synced AI script and shot list">
</p>

<p align="center"><em>Video Director — synced AI script &amp; shot planner</em></p>

<p align="center">
  <img src="03-thumbnail-studio.png.webp" width="100%" alt="freediQ Thumbnail Studio — prompt builder with mobile and competitor feed previews">
</p>

<p align="center"><em>Thumbnail Studio — prompt builder with mobile / competitor feed previews</em></p>

---

## Key Highlights

- **Zero Install — Single-File Web App:** Open the live GitHub Pages app directly or download `index.html` and launch it locally in any modern browser.
- **Bilingual Arabic + English Research:** Built natively for Arabic (RTL), English (LTR), and mixed-language queries like `شرح أداة vidIQ` with smart brand/tool alias matching.
- **Real Data, Honest Formulas:** Uses your own **YouTube Data API v3** key and optional **Gemini**, **OpenAI**, or **Anthropic (Claude)** API key. Scores are transparent calculations over public samples—never fabricated monthly search volume or private Studio metrics.
- **Full Creator Workflow:** Move smoothly from **Market Search → Exact Tag Spy → Competitor Teardown (+ AI Vision) → Gap Finder → Title A/B → Synced AI Script & Shot List → Thumbnail Studio → Priority Basket & Export**.
- **Memory-Only API Key Privacy:** API keys remain strictly in browser memory during your session and are never written to `localStorage` or stored on any server.

---

## Features & Sections

### 1. Market Explorer — Bilingual YouTube Competitor Research

- Searches public YouTube videos with **bilingual Arabic + English query support** and automatic alias expansion for popular tech brands and creator tools (`vidIQ`, `TubeBuddy`, `ChatGPT`, `CapCut`, `Canva`, `Photoshop`, `Premiere`, phone brands, etc.).
- Includes **"Match YouTube Search"** mode (`days: all`, preserving YouTube's primary `relevance` ranking alongside a direct YouTube comparison link) plus momentum and outlier discovery sorting.
- Filters by country, search language, publish window, duration, excluded words, strict language, and local-signal priority (`localOnly` / `localFirst`), with filter-drop diagnostics and one-click relax actions.
- Computes market **Demand**, **Difficulty**, **Opportunity**, **HHI Channel Monopoly**, **recommended winning duration**, **Best Time to Publish** heatmap (from competitor publish timestamps), and **true 1of10 per-channel outlier multipliers** (comparing each video against its own channel's recent median views).
- Includes a **Quick AI Recommendations** card directly above results after searching, summarizing winning titles, tags, description opening, differentiation angle, thumbnail direction, and top competitors.
- Features an upgraded **Exact Video Tag & SEO Spy Modal** displaying:
  - Exact extracted `tags` as clickable copyable chips with YouTube's **500-character quota bar**.
  - Automatic honest notice when a creator left hidden Studio tags empty, plus extracted `#hashtags` and title keywords.
  - Full competitor description viewer (up to 2,500 chars) and high-res thumbnail preview.
  - One-click **Send Tags to Gap Finder / Tag Pack**, **Open Full Teardown**, **AI Plan & Script for This Video**, and **Prioritize**.
- Supports CSV export, Watchlist saving, and snapshot comparison over time.

### 2. Competitor Video Studio — Side-by-Side Teardown & AI Vision

- Paste any YouTube video URL (`watch?v=...`, `youtu.be/...`, `shorts/...`, or 11-character ID) or jump directly from any Market Explorer result.
- **Sticky Side Panel:** High-res thumbnail preview, channel stats, publish date, duration, **Title Strength vs. Market Average** comparison bar, views, VPH, true channel outlier multiplier, SEO score, and quick links.
- **Side-by-Side AI Upgrade Cards:**
  1. **Titles:** Competitor title & live score vs. AI-generated stronger original titles labeled by angle, with live scores, A/B testing, Copy, and **Prioritize**.
  2. **Tags:** Exact competitor tags (with 500-char quota bar) vs. AI competing 4-tier tag set (`<= 500` chars) with **Send to Gap Finder**, Copy All, and **Prioritize**.
  3. **Description & Hashtags:** Full competitor description and extracted hashtags vs. upgraded SEO description (hook above the fold, `00:00` chapters, engagement question, and 2–3 targeted hashtags).
  4. **AI Vision Thumbnail Analysis:** Sends the competitor thumbnail to your configured **Gemini**, **OpenAI**, or **Claude** Vision model, returning a practical mobile-CTR critique, 0–3 bold thumbnail words, and a concrete English photographic art-direction prompt ready to open in **Thumbnail Studio** or save to **Priority Basket**.

### 3. Keywords & Autocomplete Lab — Search Intent, Tag Pack & Gap Finder

- Fetches **live YouTube and Google autocomplete suggestions** with intent modifiers (`how-to`, `best`, `vs`, `price`, `review`) and classifies phrases by **search intent** (`howto`, `comparison`, `commercial`, `question`, `trending`, `informational`)—no fabricated monthly search volume figures.
- **Batch Keyword Ranker:** Compares up to 5 keywords against live YouTube search samples (Demand, Difficulty, Title Saturation, Small-Channel Breakout %, HHI Monopoly, and Opportunity).
- **500-Character Optimal Tag Pack Builder:** Automatically builds balanced 4-tier tag packs (Primary, Long-Tail, Breakout, Related/Entities) within YouTube's exact 500-character budget (counting commas and multi-word quote overhead), with Copy as Tags, Copy as Hashtags, and **Prioritize**.
- **Competitor Tag Gap Finder:** Paste your draft tags to instantly reveal high-performing tags used by competitors that you are missing.
- Optional AI keyword expansion grounded strictly in the real sample.

### 4. Title Analyzer A/B

- Scores single titles or compares **Title A vs. Title B** side-by-side against your target keyword and market average length.
- Provides realistic **mobile and desktop truncation previews**, character/word counts, keyword placement checks, power-word/number signals, AI rewrite suggestions across varied angles, and rival title benchmarks from your current search.
- Includes one-click **Prioritize** on the A/B winner and AI-rewritten suggestions.

### 5. Channel & Gap Analysis

- Accepts a YouTube channel URL, `@handle`, or channel ID (`UC...`), retrieves public channel metrics and recent uploads, and benchmarks every video against the **channel's own median views**.
- Supports **head-to-head two-channel comparison**, top public tag frequency, duration share, breakout winners, underperformers, and optional AI channel growth audit with original series ideas.

### 6. AI Strategy, Retention Script, 30s Hook Analyzer & SEO Checklist

- Builds holistic video plans scoped to the **Market**, a **Channel**, or a specific **Competitor Video**—guided by embedded expert frameworks (high-AVD spoken pacing, anti-intro mandate, mini open loops every 60–75s, bracketed B-roll cues, mobile + TV packaging synergy, and zero fabricated metrics).
- Supports **Arabic**, **Moroccan Darija**, **English**, and **French** output.
- **Unified Synced Scene Table:** Keeps every spoken script line locked directly to its shot, angle, camera movement, lighting, audio/SFX, on-screen text, and B-roll note.
- **First 30-Second Hook Generator & Retention Analyzer:** Generates 3 distinct zero-filler opening hooks (Bold Contrast/Proof, Costly Mistake/Question, Direct Result Tease), scores word count and pacing live, pushes any hook straight into Scene 1, or saves it to your active project.
- **Interactive Pre-Publish SEO Checklist:** Tracks title, description, tags, hook, synced scenes, and thumbnail verification readiness live before publishing.

### 7. Video Director — Keyword-Aware Shot Planner

- Automatically detects the **shooting niche profile** from your active keyword or video title (comparison, tech review, unboxing, tutorial, cooking, vlog, finance, news, fitness, documentary, or general) and suggests tailored shooting style, shot size, pacing, lighting hints, and B-roll ideas—all editable.
- Shares the **exact same synced scene table** with AI Strategy so script and shot list never drift apart.
- Generates gap-free timecoded shot lists from `00:00` to the full runtime and refines them with AI.

### 8. Thumbnail Studio — Prompt Builder & Mobile/Competitor Preview

- Interactive photographic prompt builder covering aspect ratio (`16:9`, `9:16`, `1:1`), camera & lens (`DSLR 50mm`, `24mm Wide`, `Macro`, `85mm Bokeh`, `Smartphone POV`, `Top-Down Flatlay`), visual style, composition, lighting, bold text overlay (`0–3` words), uploaded reference images, and web reference URLs with assigned roles.
- Supports AI prompt enhancement, optional **Gemini image generation** (with a paid image-capable Gemini API key), undo history, **Prioritize**, and receiving Vision-generated prompts straight from **Competitor Video Studio**.
- Includes a **Mobile / Desktop / Sidebar Feed Previewer** showing your thumbnail (with optional safe-zone overlay) directly alongside real competitor videos from your current market search.

### 9. Priority Basket & Video Projects Hub

- A universal **`Prioritize` (`أولوية`)** button across Market Explorer, Competitor Video Studio, Keywords Lab, Title Analyzer A/B, AI Strategy, and Thumbnail Studio collects any **title, tags, description, hashtag, thumbnail prompt, idea, 30s hook, or script** into your active **Video Project**.
- Supports **multiple saved projects** persisted in `localStorage` with workflow status (`Idea` / `Filming` / `Ready`), item type filters, up/down reordering, star pinning, inline notes, manual entries, and linked production snapshots (saved hook & synced scenes with one-click resume in **AI Plan** or **Video Director**).
- **One-click exports:**
  - **Excel (`.csv`)** with UTF-8 BOM for clean Arabic rendering.
  - **Plain Text (`.txt`)** organized by priority, hook, assets, and synced shots.
  - **Printable Production & Publish Brief (`.html` / Save as PDF)** with clean built-in print styling.

### 10. History, Watchlist & My Accounts

- **History & Watchlist:** Keeps up to 20 recent market snapshots (with view-growth delta tracking when re-running searches) and up to 80 saved videos locally in your browser.
- **My Accounts (Bahijix):** Branded creator showcase with links to YouTube, Instagram, TikTok, and Facebook plus recent public YouTube uploads.

### 11. Settings, Language & Theme

- Configure your **YouTube Data API v3** key and select **Gemini**, **OpenAI**, or **Anthropic (Claude)** with dynamic model discovery, connection testing, and optional Gemini image generation toggle.
- Switch instantly between **Arabic (RTL)** and **English (LTR)**, and **Dark / Light** themes.

---

## How to Use

1. Open the **[Live App](https://bahijixx.github.io/FreediQ/)** (or download `index.html` from this repository and open it in your browser).
2. Click **Demo Data** inside Market Explorer to test every chart, formula, and workflow immediately with zero setup.
3. For live YouTube data, open **Settings** and enter your **YouTube Data API v3** key.
4. For AI writing, competitor teardown, Vision thumbnail critique, or prompt enhancement, choose **Gemini**, **OpenAI**, or **Anthropic (Claude)** in **Settings** and paste your API key.
5. Optionally enable the paid **Gemini image generation** toggle in Settings if you want images generated directly inside **Thumbnail Studio**.

> **Static Edition Note:** This repository hosts the portable single-file `index.html` build deployed on GitHub Pages. When run as a static file without a companion Node proxy server, direct browser CORS policies may occasionally restrict fetching raw YouTube thumbnail pixels for AI Vision (in which case freediQ automatically falls back to video metadata/title context) or live autocomplete/RSS feeds.

---

## How the Scores Work

All scores are transparent calculations derived from returned public YouTube Data API samples:

- **Video Momentum Score (`0–100`):** `45%` Speed (normalized VPH) + `25%` Views-to-Subscribers (`V/S`) + `15%` Weighted Engagement (`(likes + 3 × comments) / views × 100`) + `15%` Video SEO Score.
- **Video Metadata SEO Score (`0–100`):** Title fundamentals (`42` pts: keyword in first 42 chars, length 40–68 chars, number/bracket/power word) + Description fundamentals (`30` pts: keyword in first 160 chars, `>= 200` chars, `00:00` chapters, `#hashtags`) + Tag fundamentals (`28` pts: `>= 8` tags, budget `160–500` chars).
- **Market Demand (`0–100`):** Logarithmic blend of median VPD (`55%`) and top-10 average VPH (`45%`).
- **Market Difficulty (`0–100`):** Channel authority (`35%`) + exact title match % (`25%`) + exact tag match % (`15%`) + normalized HHI channel monopoly (`25%`).
- **Small-Channel Breakout Score:** Share of `< 50K`-sub channels outperforming `0.85 × median VPH` or reaching `V/S >= 1.5`.
- **Overall Opportunity (`0–100`):** `0.40 × Demand + 0.35 × (100 - Difficulty) + 0.25 × Breakout`.
- **Batch Keyword Ranker (up to 5 keywords, 25 videos each):** Demand (log median VPD), Difficulty (`40%` Authority + `30%` Exact Title % + `30%` HHI), Opportunity (`40%` Demand + `35%` inverse Difficulty + `25%` Small-Channel %).
- **1of10 Channel Outlier Multiplier:** Divides a video's views by its **own channel's recent median views** (sampled from up to 15 recent uploads).
- **Demo Data:** Synthetic examples strictly for exploring the interface—never treat demo numbers as real market evidence.

---

## API Keys, Privacy & Security

- **Memory-Only API Keys:** API keys stay strictly in browser runtime memory while the tab is open and are **never** saved to `localStorage`, sent to any third-party backend, or committed to this repository.
- **Local Storage (Non-Secret Only):** Only language, theme, branding preferences, search snapshots (max 20), watchlist videos (max 80), saved **Video Projects / Priority Basket** (max 50), and the non-secret image-API toggle are saved locally in your browser.
- **Direct Provider Calls:** Requests to YouTube, Gemini, OpenAI, and Anthropic go directly from your browser using your own keys. Always configure API key restrictions, spending caps, and HTTP referrer limits in your provider console.
- **Public Data Only:** freediQ cannot access private YouTube Studio analytics (CTR, impressions, retention curves, revenue, or audience geography).

---

## Disclaimer & Author

This project is not affiliated with, sponsored by, or endorsed by YouTube, Google, OpenAI, Anthropic, vidIQ, or TubeBuddy.

Created by **Bahijix**.

**[YouTube](https://www.youtube.com/@bahijix)** · **[Instagram](https://www.instagram.com/bahijix/)** · **[TikTok](https://www.tiktok.com/@bahijix)** · **[Facebook](https://www.facebook.com/bahijix)**

© Bahijix. All rights reserved. Add a `LICENSE` file if you intend to grant explicit reuse, modification, or redistribution rights.
