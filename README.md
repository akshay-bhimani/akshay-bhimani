# Hi, I'm Akshay Bhimani

**Senior SEO Strategist** · 5+ years in technical SEO, tracking and analytics audits, and visibility in AI search.

I build small, tested automation tools that catch problems early and remove repetitive work from SEO, content and marketing. Each tool below is open source, documented step by step, and built with Claude Code as my pair programmer: I decide what the tool must do and must never do, then review and test the results.

[LinkedIn](https://in.linkedin.com/in/akshay-bhimani) · akshay.bhimani7@gmail.com

---

## Automation tools

### SEO and tracking audits

| Tool | What it does | Built with |
|---|---|---|
| [**GTM Reader**](https://github.com/akshay-bhimani/gtm-reader) | Reads any website's Google Tag Manager container without a login: which tags it has and which Analytics and Ads accounts receive the data. A tracking audit starts in seconds. | Node.js CLI, no dependencies, 55 tests |
| [**Site Monitor**](https://github.com/akshay-bhimani/site-monitor) | Free monitor that emails you the same day a tracking tag, WhatsApp/call button or SEO tag (such as a stray `noindex`) disappears from a site. | Google Apps Script, 64 tests |
| [**Site Copy Check**](https://github.com/akshay-bhimani/site-copy-check) | Proofreads every page of a website and produces a fix sheet with the exact wrong text and the exact correction, verified against the live page. | Node.js + LLM review step, 500 tests |
| [**Astro SEO Starter**](https://github.com/akshay-bhimani/astro-seo-starter) | Website starter with titles, canonicals, Open Graph, schema, sitemap and robots.txt built in. The build fails if any page breaks an SEO rule. | Astro, zero client JavaScript |

### AI search visibility

| Tool | What it does | Built with |
|---|---|---|
| [**AI Visibility Booster**](https://github.com/akshay-bhimani/ai-visibility-booster) | WordPress plugin that gives ChatGPT, Gemini and Perplexity a clean, structured version of a site (AI sitemap, JSON feed, knowledge graph, Markdown, schema) and logs which AI bots visit. | PHP, WordPress plugin |

### Content and marketing automation

| Tool | What it does | Built with |
|---|---|---|
| [**Blog Autopilot**](https://github.com/akshay-bhimani/blog-autopilot) | One keyword in, a researched, written and illustrated blog post out, checked against 29 SEO and AI-search points and scheduled on WordPress. | Node.js, Claude, 46 tests |
| [**X Post Studio**](https://github.com/akshay-bhimani/x-post-studio) | Set up a brand once and get ready-to-post X (Twitter) packages on a schedule: caption, first reply and on-brand image or video, with every claim checked against the brand's own website. | Node.js, Claude API, FFmpeg, 71 tests |
| [**AI Video Editor**](https://github.com/akshay-bhimani/ai-video-editor) | Make reels, ads and explainer videos by talking to an AI coding agent. My Windows-ready setup, fixes and guide for the open-source Reel Studio kit. | Node.js, headless Chrome, FFmpeg |

### Productivity

| Tool | What it does | Built with |
|---|---|---|
| [**Inbox Watcher**](https://github.com/akshay-bhimani/inbox-watcher) | Alerts you in Google Chat only when a real person is waiting on your reply, ranks how important it is, and holds everything else for one daily digest. | Node.js, AI agent + Gmail, 323 tests |

---

## How I build

- **Tested.** Every tool ships with automated tests that run on GitHub Actions.
- **Honest limits.** Each README says what has and has not been tested against real systems.
- **Safe by default.** Nothing publishes, sends or posts without a person approving it.
- **Plain-language setup.** Click-by-click guides so non-developers can run the tools.
