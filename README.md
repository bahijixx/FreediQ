# FreediQ Pro — Free YouTube Research, SEO & AI Creator Studio

**FreediQ Pro** is a browser-based toolkit for YouTube creators. It brings public-video research, channel gap analysis, keyword comparison, AI-assisted scripts, video shot planning, thumbnail prompts, and GitHub skill discovery into one workspace.

[Read this README in Arabic](README_AR.md) · [GitHub repository](https://github.com/bahijixx/FreediQ) · **Live app:** a[dd the deployed website URL here](https://bahijixx.github.io/FreediQ/).

> **Suggested GitHub repository description:** Bilingual YouTube creator toolkit for competitor research, channel gap analysis, keyword ideas, AI scripts, video planning, thumbnail prompts and GitHub skills.

## GitHub topics

Add these as repository Topics in GitHub’s repository settings. Topics are separate from README text; listing them here does not apply them automatically.

`youtube` · `youtube-analytics` · `youtube-seo` · `youtube-keyword-research` · `youtube-creator-tools` · `competitor-analysis` · `content-gap-analysis` · `ai-content-creation` · `youtube-script-generator` · `video-planning` · `thumbnail-design` · `prompt-generator` · `arabic` · `bilingual` · `vanilla-javascript` · `cloudflare-pages`

### Search terms

YouTube competitor analysis, YouTube channel analysis, YouTube keyword research, YouTube SEO tool, content gap analysis, AI YouTube script writer, video shot planner, YouTube thumbnail prompt generator, Arabic YouTube creator tools.

## Product sections

The current project is a static, single-page HTML application. Its sections and functions are described below. API-powered features use the visitor’s own keys where required. Scores and opportunity labels are FreediQ calculations, not official YouTube rankings or search-volume figures.

### 1. My Accounts — Bahijix creator page

A branded page with links to Bahijix’s YouTube, TikTok, Instagram, and Facebook profiles. It also displays up to 16 recent YouTube uploads. The page tries the project’s `videos.json` file or `/api/bahijix-videos` endpoint first, then a public YouTube RSS feed through rss2json, and finally the YouTube Data API if a key is available. A refresh button retries the feed.

This is a public creator showcase, not Google sign-in or an account-connection feature. The profile links and YouTube channel ID are currently set to Bahijix in the code.

### 2. Market Explorer — YouTube competitor research

Searches public YouTube videos for a keyword. Filters include country, search language, publication period, video duration, excluded words, and a country/language restriction option. Results can be sorted by opportunity score, views per day, outlier multiplier, engagement, total views, or publication date. The page shows video and channel details, links to the public videos, and can export results as CSV.

The live search uses the YouTube Data API and requests up to 50 matching videos before fetching their public statistics and channel information. Country filtering uses public channel-country data when available; it does not reveal where a channel’s viewers live. Channels with no public country value may remain in the results.

### 3. Channel & Gap Analysis — competitor channel review

Accepts a YouTube channel URL, `@handle`, or channel ID. It retrieves public channel information and up to 20 recent uploads, then shows the median views, average public engagement, long-video share, frequently used public tags, and videos that outperform the channel’s median.

The built-in gap checks look for signals such as no Shorts in the sampled videos, a low share of videos longer than ten minutes, videos above 1.5 times the sample median, and videos below 0.6 times the median. An optional AI report proposes five video ideas using a compact summary of the channel’s recent videos and tags. These are heuristic prompts for research, not guarantees of demand or performance.

### 4. Keyword Lab — keyword comparison and planning

Compares up to five keywords using YouTube search-result samples. It displays an estimated demand score, an opportunity score, title saturation, and a combined score. Tags found in the latest Market Explorer results can be added to the comparison. The section also creates title angles and a three-video roadmap, either from built-in templates or with the selected AI provider.

The displayed scores are calculated from the returned sample. They are not Google Trends data, official YouTube search volume, or an official keyword-difficulty metric.

### 5. AI Strategy & Script Writer — video outline and script

Builds a structured video plan from the topic, format, target duration, audience, and speaking tone. Formats include tutorials, reviews, comparisons, stories or documentaries, list videos, and Shorts. The local outline includes a creative angle, hook, open loop, runtime-scaled chapters, and an end-screen bridge. An optional switch adds a 0–90-second opening breakdown.

The “Write Full Script with AI” action sends the request to the selected Gemini, OpenAI, or Anthropic provider. The output can be copied. AI results depend on the provider, model, prompt, API limits, and user-supplied information.

### 6. Video Director — editable shot plan

Creates a practical shot schedule from a topic and video duration. Choose from six styles: talking head, tech review, screen tutorial, vlog/documentary, visual comparison, and vertical Shorts/Reels. Further choices include primary shot size, visual pacing, and lighting. The plan includes timing, shot suggestions, execution notes, and production notes for camera, audio, lighting, and editing. An optional opening breakdown covers 0–90 seconds. The result can be refined with AI, edited, and copied.

### 7. Thumbnail Studio — thumbnail concept and prompt

Builds an editable image-generation prompt using the topic and selectable visual elements. Options cover aspect ratio, art style, composition, facial expression, lighting, color palette, and camera lens. A preview reflects the topic and selected options. The section can load up to six strong results from the most recent Market Explorer search as references, add an optional reference-image URL to the prompt, improve the prompt with AI, copy it, or request image generation through Gemini when configured.

The app can also be used without an image API key: copy the prompt and paste it into an image tool of your choice. The prompt builder does not guarantee that an image model will render text, faces, or exact layouts correctly.

### 8. Prompt Generator & Image Gallery

The Prompt Generator combines a free-text goal with selectable role, output-format, and tone instructions. It can produce a prompt, improve it using the selected AI provider, and copy it.

The Gallery contains built-in examples for product photography, thumbnails, portraits, 3D, cinematic scenes, and food photography. Users can filter by category or text, add their own idea, optionally prepend identity-preservation instructions for a reference image, and copy the resulting prompt. It can also load examples from public GitHub README files. GitHub content may be unavailable; check each source repository’s license and attribution terms before reusing third-party material.

### 9. GitHub Skills Finder

Searches GitHub repositories using platform, skill type, subject area, and a custom term. It scans a limited set of matching repositories for files named `SKILL.md`, then offers preview, copy, download, and repository links. A GitHub token is optional and can help with GitHub API access limits. Skills are third-party instructions; read and assess them before using them with an AI assistant.

### 10. Saved Videos

Stores selected videos from Market Explorer in a local watchlist. The list is kept in this browser and can be cleared or edited by removing individual items. It is not synchronized across devices.

### 11. History

Keeps up to 20 recent searches in the browser, including the query, result count, and date. A saved query can be sent back to Market Explorer. The history can be cleared.

### 12. Settings, language, and theme

Settings accept a YouTube Data API v3 key and keys for Gemini, OpenAI, or Anthropic. Choose the text-AI provider and configure Gemini model names. The connection test checks the selected services, and keys can be cleared. Arabic and English interface labels and light and dark themes are available. The layout adapts to smaller screens.

## Getting started

1. Open the deployed app, or serve `index.html` from a local web server. No package manager or build step is included in this repository.

1. For live YouTube research, create a YouTube Data API v3 key and enter it in **Settings**.

1. For AI writing, prompt enhancement, AI gap reports, or Gemini image generation, add the relevant provider key. Select the text provider before using its AI features.

1. Start with Market Explorer or Channel & Gap Analysis, then send a topic to the script, director, or thumbnail tools.

1. Use Demo Data buttons to inspect supported layouts without running a live YouTube search.

Some functions also contact GitHub or rss2json directly from the browser. They need an internet connection and may be affected by provider availability, rate limits, or browser CORS policies.

## API keys and privacy

FreediQ is a client-side application. In the supplied code, requests to YouTube, Gemini, OpenAI, and Anthropic are made directly from the visitor’s browser. The application does not include its own server-side API proxy or user-authentication system.

Keys are held in the page’s browser state while the app is open. If **Save keys locally in this browser** is enabled, the settings are written to that browser’s `localStorage`. Browser storage is not a secret vault: the key can be accessed by the local user and by scripts running in the same site origin. Never commit API keys to GitHub, share them in screenshots, or use an unrestricted key on a public or shared device. Apply provider-side API restrictions and usage limits. A server-side proxy with authentication and rate limiting is a better fit if the project later needs centrally managed keys or public multi-user access.

The app does not connect to a Google account and cannot retrieve private YouTube Studio analytics. Channel and video research is based on data returned by public YouTube APIs. API providers may apply quotas, billing, and their own terms.

## How the scores work

### Market Explorer score

The page derives views per day from a video’s public view count and age. Its opportunity score combines a velocity component (55%), an outlier component (30%), and an engagement component (15%). The outlier compares video views with the channel’s public subscriber count. Engagement is calculated as `(likes + comments) / views × 100` when those public values are available.

This is an internal sorting heuristic over the current search results. It is not YouTube’s recommendation score, an expected-view forecast, or proof that a topic will succeed.

### Keyword Lab scores

The live keyword sample contains up to 15 videos for each entered keyword. The code estimates:

- **Demand:** a logarithmic transformation of the sample’s average public views.

- **Title saturation:** the share of sampled titles containing the exact entered phrase.

- **Opportunity:** an inverse estimate derived from title saturation, bounded by the code’s minimum and maximum.

- **Combined score:** 40% estimated demand, 35% opportunity, and 25% inverse title saturation.

These numbers describe the sample and the app’s formula. They are not monthly searches, search-volume forecasts, or metrics published by YouTube or Google. Search results vary with query, region, language, time, and API availability.

### Demo data

Demo Data buttons display synthetic examples to demonstrate the interface. Demo figures are not live channel or video statistics and should not be used as evidence in decisions.

## SEO notes for the deployed website

A README helps people and search engines understand the GitHub repository, but it does not add metadata to the deployed application. The supplied `index.html` includes a page title, a viewport declaration, an Arabic document language, and a responsive interface. Its `<head>` does not include a meta description, canonical URL, Open Graph/Twitter sharing metadata, or structured data. The main tools are sections of a single-page interface rather than separate, crawlable content pages.

Recommended next steps for the public website:

1. Add an accurate, unique `<meta name="description">` and a descriptive title to the page’s `<head>`.

1. Add canonical and Open Graph/Twitter metadata using the real deployed domain and a branded preview image.

1. Add a favicon and a truthful `WebApplication` structured-data block where appropriate.

1. Publish useful, crawlable landing pages for major features, each with its own URL, title, description, and original explanatory content. Avoid thin pages that repeat keywords.

1. Verify crawlability, canonical URLs, mobile performance, and indexing in Google Search Console after deployment.

Avoid keyword stuffing and claims such as “guaranteed views” or “guaranteed first place on Google.” GitHub Topics improve repository categorization and discovery; they do not guarantee search rankings.

## Technical notes

- The application is implemented in one `index.html` file with inline CSS and JavaScript; this repository has no build command or package manifest in the supplied version.

- The interface supports Arabic RTL and English LTR, a responsive sidebar, light and dark themes, and keyboard-visible focus styles.

- External services used by the code include YouTube Data API, Gemini, OpenAI, Anthropic, GitHub API/raw content, rss2json, Google Fonts, and Font Awesome CDN.

- The Bahijix social accounts and YouTube channel identifiers are hard-coded. Make these configurable before presenting this exact build as a fully generic, white-label tool.

- This project is not affiliated with or endorsed by YouTube, Google, OpenAI, Anthropic, GitHub, vidIQ, or TubeBuddy.

## Author

Created by **Bahijix**.

[YouTube](https://www.youtube.com/@bahijix) · [Instagram](https://www.instagram.com/bahijix/) · [TikTok](https://www.tiktok.com/@bahijix) · [Facebook](https://www.facebook.com/bahijix)

© Bahijix. All rights reserved. Add a `LICENSE` file if you intend to grant others explicit permission to use, modify, or redistribute the code. A public GitHub repository alone does not specify reuse rights.
