<div align="center">

# **Joseph (Henry) Long**
### **B.S. MIS & Applied AI @ University of Delaware**

<br/>

I build AI that does the boring analysis so people don't have to: **Eval** scores any stock 0–99 from 40+ real metrics, and **Parlo** is a 5-agent AI system that tracks, scores, and hunts down my job applications for me.

<br/>

<a href="https://getstockeval.com" target="_blank">
  <img src="https://img.shields.io/badge/Eval_Platform-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Eval Platform" />
</a>
<a href="https://claude.ai/artifact/DjSjrJzhHeSVtjETQNUKpw" target="_blank">
  <img src="https://img.shields.io/badge/Parlo_Platform-6C5CE7?style=for-the-badge&logo=claude&logoColor=white" alt="Parlo Platform" />
</a>
<a href="https://www.linkedin.com/in/josephlong1118" target="_blank">
  <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn Profile" />
</a>
<a href="mailto:henryl@udel.edu">
  <img src="https://img.shields.io/badge/Email_Me-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email Contact" />
</a>

</div>

---

<details open>
<summary><h2>📈 Eval — AI Stock Evaluator</h2></summary>

> ⚠️ **Note:** My third-party stock data subscription is currently paused, so live scores and metrics may not reflect current market data. The app and its architecture are fully functional — the numbers you'll see are just a snapshot from before the subscription was canceled, not real-time.

### What is **Eval**?
**Eval** ([getstockeval.com](https://getstockeval.com)) is a full-stack financial analytics web app built with **Node.js, Express, React (JSX), SQL, Clerk, and OpenAI**. Instead of making users comb through messy financial statements and noisy market news, **Eval** pulls raw market data and summarizes it into a clear **0–99 Stock Score** using 40+ key metrics.

### Key System Capabilities
- **Fast Global Frontend:** Built with React (JSX) and hosted on **Vercel** for fast page loads worldwide under 100ms. Backend runs on **Render** using Express and WebSockets.
- **Secure Authentication & Profiles:** Integrates **Clerk** authentication to handle user sign-ins, encrypt personal data, protect user sessions, and power customizable user profiles.
- **Custom Navigation & Access:** Features a responsive navigation bar with intuitive drop-down menus for seamless routing across platform modules, **Support & Contact**, and **Terms & Conditions**.
- **Overnight Data Pipeline (100x Scale):** An automated background job fetches data for **1 stock per minute over 10 hours** (600 stocks/night). This **cuts third-party API costs by 99%** and scales support from 5 users to thousands at once.
- **Smart Database Caching:** Stores financial data in a PostgreSQL database (Supabase), keeping existing numbers and updating changed metrics. Every stock gets updated at least once a week.
- **Accurate AI Assistant:** Integrates OpenAI models directly with structured SQL tables, letting users ask natural language questions with zero hallucination.
- **CSV Portfolio Parser:** Lets users upload trade files to track profit/loss (realized/unrealized P&L) and calculate a total portfolio health score.

### Codebase Architecture

| Layer | Environment | Tech Stack | Responsibilities |
| :--- | :--- | :--- | :--- |
| **Frontend UI & Nav** | Vercel | JavaScript (JSX), HTML5, CSS3 | • `main.jsx`: UI state management, rendering, custom navigation bar & dropdown menus.<br/>• `styles.css`: Responsive layouts, score badge colors, dynamic nav menus. |
| **Auth & Security** | Clerk Cloud | Clerk SDK, JWT | • Handles secure multi-tenant sign-in/up, user data encryption, session tokens, and customizable user profile management. |
| **Backend** | Render | Node.js, Express | • `server.js`: REST API routes, request validation, session checks, CORS management.<br/>• `index.js`: Backend entry point & service orchestration. |
| **Real-Time Data** | Render | Node.js, WebSockets | • `websock.js`: WebSockets for real-time live metric updates. |
| **Scoring** | Node.js Server | JavaScript | • `score.js`: Calculates the 0–99 score using weighted averages across 40+ metrics in 6 core categories. |
| **Database & Cache** | Supabase | SQL (PostgreSQL) | Stores historical metrics, user settings, schema setup, and runs the 10-hour overnight batch script (third-party financial data source). |
| **AI Integration** | Render & Node | JavaScript, OpenAI API | Injects structured SQL database tables directly into AI prompts to prevent hallucination. |
| **Setup & Config** | Runtime | NPM | • `package.json`: Project dependencies and scripts.<br/>• `.env`: Secure credentials (Clerk keys, API credentials, database URIs). |

### Core Platform Features

| Feature Module | UI Element | System Capabilities |
| :--- | :--- | :--- |
| **Navigation & Header** | **Custom Nav Bar & Dropdowns** | • Dynamic navigation header with responsive dropdown menus.<br/>• Direct routing to platform tools, customizable user settings, **Support & Contact**, and legal **Terms & Conditions**. |
| **User Identity & Security** | **Clerk Profile & Auth** | • Enterprise-grade user authentication and data encryption via **Clerk**.<br/>• Customizable user profiles, secure account settings, and protected session states. |
| **Stock Evaluation Engine** | **0–99 Score Dashboard** | • Fast ticker search across thousands of stocks.<br/>• Color-coded badges: **Green** (Healthy), **Yellow** (Fine), **Red** (Unhealthy).<br/>• Quantitative 0–99 score based on weighted averages of 40+ metrics.<br/>• Dropdown menus showing breakdowns for every metric. |
| **AI Assistant** | **"Ask Eval" Chat** | • Natural-language chat interface powered by OpenAI.<br/>• Queries local SQL tables for factual, zero-fabrication stock answers. |
| **Portfolio Analyzer** | **CSV File Parser** | • Upload trade logs (Ticker, Buy/Sell action, Quantity, Purchase Price).<br/>• Computes P&L and overall weighted portfolio score.<br/>• Visualizes sector concentration and asset breakdown. |
| **Stock Comparison** | **Side-by-Side Matrix** | • Compare multiple stocks against industry peers.<br/>• Highlights key differences in profitability, debt, and valuation. |
| **Market Intelligence** | **News Sentiment** | • Real-time market headline sentiment tracking.<br/>• Tracks buying vs. selling trends and price momentum updates. |

### Database Architecture & Scaling

Calling external APIs on every search limits capacity to **~5 active users** before hitting strict rate limits. **Eval** solves this with an offline batching layer:

```text
               [ THIRDPARTY FINANCIAL API ]
                            │
                            ▼ (Automated 10-Hour Overnight Pipeline)
                            │ Fetches 1 stock / minute (600 stocks / night)
                            │
              ┌─────────────┴─────────────┐
              │  SQL DATABASE CACHE LAYER |
              │         (SUPABASE)        |
              └─────────────┬─────────────┘
                            │
                            ├─► Unchanged Data: Kept in database cache
                            ├─► Updated Data: Overwritten with fresh metrics
                            └─► Full Library: 100% updated weekly (~3,500 stocks)
                            │
                            ▼ (Serves thousands of concurrent users instantly)
                     [ CLIENTS & UI ]
```

</details>

---

<details>
<summary><h2>🧭 Parlo — Agentic AI Job Search Platform</h2></summary>

> ⚠️ **Note:** Parlo isn't publicly viewable or usable yet. It runs directly against my personal Google Sheet, inbox, and stored resume with no per-user data separation, so opening it to the public right now would mean exposing my real application data rather than giving visitors their own sandbox. I'm keeping it private for security and privacy reasons until it has proper multi-user isolation.

### What is **Parlo**?
**Parlo** is an AI-run job search command center built as a single-page application, backed by a live Google Sheet as its system of record and Claude's own agentic AI runtime (`sample`, `mcp`, `db`) for scoring, document storage, email reading, and live web search. Instead of manually tracking applications in a spreadsheet and guessing whether a resume is a good fit, Parlo scores every job 0–99 against your resume, visualizes your whole pipeline on a map and calendar, reads your inbox for you, and finds new postings on the open web — while keeping every consequential action gated behind your explicit approval.

### Key System Capabilities
- **Agentic Multi-Bot Architecture:** Five purpose-built AI bots — **Docket, Atlas, Scout, Quant, Vault** — each own one slice of the job search and share one dataset, so nothing has to be re-entered between them.
- **Live Spreadsheet as System of Record:** Every application is a row in a connected Google Sheet, read and written directly through Claude's Google Sheets integration — no separate backend database to keep in sync.
- **AI Match Scoring Engine:** An 8-factor weighted rubric (experience, seniority, skills, certifications, education, domain fit, keywords, location) scores every job 0–99, bucketed into a 4-tier color scale (red/grey/green/blue), with itemized requirement-by-requirement reasoning and concrete next steps to raise the score.
- **Cached, Re-Runnable Scoring:** Every scored job's posting text is cached, so updating your resume lets you bulk-recompute every score at once — except jobs you've already applied to, whose scores stay locked permanently.
- **Inbox Intelligence:** Reads full email bodies (not just previews) from your inbox and matches them against your tracked companies, catching confirmations sent from an ATS's own domain (Greenhouse, Lever, Workday) rather than the company's.
- **Live Web Job Search:** Searches the open web in real time for currently-open postings matching your stated role and location preferences, checked against your resume, surfaced as clickable links you add to your tracker with one click.
- **Geographic & Timeline Visualization:** An interactive, zoomable US map plots every application by location (color-coded by best score), alongside a full calendar view of applied/response/interview dates.
- **Document Vault:** Stores your master resume, ready to reference or re-download at any time, and triggers bulk rescoring when it's updated.

### Codebase Architecture

| Layer | Environment | Tech Stack | Responsibilities |
| :--- | :--- | :--- | :--- |
| **Frontend & UI** | Claude Artifact Runtime | Vanilla JavaScript, HTML5, CSS3 (single-file SPA) | Renders all five bot panels, the animated home screen, and every interactive view (map, calendar, tables) from one self-contained `index.html` — no build step, no framework. |
| **System of Record** | Google Sheets (via MCP) | Google Sheets API | Every application row (company, title, dates, score, skills, location) lives in a live, user-owned spreadsheet, read/written directly through `get_values`/`update_values`/`append_values`/`update_formulas`. |
| **Document & Cache Store** | Claude `db` capability | Document/collection store | Caches the master resume and full job-posting text (for bulk rescoring) outside the spreadsheet's column limits. |
| **AI Scoring & Generation** | Claude `sample` capability | Claude LLM (text + optional images + live web search) | Powers Quant's match scoring, Scout's inbox-matching fallback, and Scout's web job search — every call returns structured JSON, never free-form prose the app has to parse loosely. |
| **Email Integration** | Gmail (via MCP) | Gmail API | Scout reads full thread bodies from the connected inbox to match confirmations against tracked companies. |

### Core Platform Features

| Bot | Role | System Capabilities |
| :--- | :--- | :--- |
| **Docket** | Application Tracker | Central editable table — company, title, location, skills tags, dates, and score for every application; CSV export; auto-stamped formulas for response/interview timing. |
| **Atlas** | Visualization Layer | Zoomable/pannable US map of every application (pinch, wheel, and drag support), color-coded by best score; skill-tag filtering; full interview/response calendar. |
| **Scout** | Inbox Watcher & Job Finder | Reads today's full inbox against tracked companies (catching ATS-domain confirmations); separately, searches the live web for real open postings matching a stated role/location, each with a working link. |
| **Quant** | AI Match Scoring | 8-factor weighted 0–99 score with a 4-tier color rating, itemized requirement checklist, strengths/gaps, and specific improvement suggestions; rescoring locks once you've applied. |
| **Vault** | Document Library | Stores the master resume, exposes it to Quant for scoring, and triggers bulk rescoring across the whole tracker when it's updated. |

### Human-in-the-Loop Design

Parlo is built so the AI proposes and the person decides — nowhere does it act irreversibly on its own:

- **Scoring is advisory, not automatic.** Quant never submits, rejects, or files an application — it produces a number and a rationale, and you decide what to do with it.
- **Nothing from research is added silently.** Scout's web search results and inbox matches are surfaced for review — a job only enters the tracker when you click "Add to tracker," never automatically.
- **Scores lock once you've acted.** The moment you mark a job as applied, its score is frozen — a later resume update or scoring-algorithm change can never retroactively alter a decision you've already made.
- **Explicit ethical guardrails on the scoring logic.** Quant's prompt is built to use only facts with a legitimate bearing on job fit (experience, skills, location, work authorization); demographic characteristics are deliberately excluded from the scoring input entirely, by design.

### How It All Runs Together

```text
                     [ GOOGLE SHEET: system of record ]
                                    │
              ┌─────────────────────┼─────────────────────┐
              │                     │                     │
        [ DOCKET ]             [ ATLAS ]              [ SCOUT ]
     reads/writes every      visualizes every      reads inbox +
     application row         row on a map/calendar  searches the web
              │                     │                     │
              └─────────────────────┼─────────────────────┘
                                    │
                         [ QUANT: AI scoring engine ]
                  resume + posting → 8-factor 0-99 score
                                    │
                               [ VAULT ]
                        stores master resume,
                          feeds Quant's scoring
                                    │
                                    ▼
                         [ YOU: final decision-maker ]
```

Every bot reads from and writes back to the same Google Sheet, so there's one source of truth no matter which panel you're in — Atlas's map is never stale relative to Docket's table, and a score Quant computes shows up everywhere else instantly. The AI layer (Claude's `sample` capability) is the one thing every bot shares underneath, but each bot prompts it for a narrow, specific job and demands structured output — nothing freeform, nothing the app has to guess at.

</details>
