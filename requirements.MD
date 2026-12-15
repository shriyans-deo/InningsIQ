# CricIQ: Cricket Intelligence Engine
### Product Requirements, Features & Tech Stack
 
> Working name: **InningsIQ**.
> Goal: upload *any* scorecard (PDF, screenshot, link) and get instant match intelligence: awards, turning points, win-probability story, and a chat interface to ask anything about the game.
 
---
 
## 1. Vision
 
Most cricket apps show you *what happened*. CricIQ explains *why it happened and when the match was won or lost*.
 
**Core promise:** Drop in a scorecard in any format -> get a full match analysis in under 30 seconds -> keep asking follow-up questions in plain English.
 
**Target users**
- Club / gully / tournament cricketers (CricHeroes users) who want pro-level analysis of their own matches
- Fantasy cricket players
- Coaches and team analysts
- Cricket writers, YouTubers, commentators
- Fans who want a "what really decided this game?" breakdown
 
---
 
## 2. Scope Levels
 
| Level | Name | Description |
|---|---|---|
| **MVP** | Scorecard Analyzer | Upload -> parse -> awards -> basic match story -> Q&A |
| **V1** | Match Intelligence | Win-probability curve, turning points, phase analysis, shareable reports |
| **V2** | Player & Team Intelligence | Career profiles, matchups, trends, comparisons |
| **V3** | Full Cricket Intelligence Engine | Predictions, fantasy, live match mode, scouting, public API |
 
---
 
## 3. Core Features (MVP)
 
### 3.1 Multi-Format Scorecard Ingestion
 
The user can submit a match in any of these ways:
 
| Input type | Examples | How it's handled |
|---|---|---|
| **URL** | CricHeroes, Cricbuzz, ESPNcricinfo, CricClubs, Cricsheet match page | URL detector -> site-specific parser -> fallback to LLM page reader |
| **PDF** | Official tournament scorecards, exported CricHeroes PDFs, scanned sheets | Text-PDF -> text extraction; scanned PDF -> OCR / vision model |
| **Screenshot / Image** | Cricbuzz app screenshots, CricHeroes screenshots, photos of a paper scoresheet | Vision LLM extraction |
| **Multiple images** | Batting card + bowling card + FOW as separate screenshots | Merge into a single match object |
| **Pasted text** | Copied scorecard text | Direct LLM / regex parse |
| **CSV / JSON / Cricsheet YAML** | Ball-by-ball data | Direct import (highest-accuracy path) |
| **Manual entry** (fallback) | Small form to fix or fill missing data | Editable table UI |
 
**Requirements**
- Auto-detect input type (no "select format" dropdown needed)
- Accept both innings, in any order, and across multiple files
- Handle any format: T20, ODI, Test, T10, The Hundred, box cricket, 6-a-side, gully rules, custom overs
- Show a **"Review extracted data"** screen before analysis (a table the user can quickly correct). This is critical for trust.
- Show a **confidence score** per extracted field; highlight low-confidence cells in yellow
- Validate automatically: team totals = sum of batter runs + extras, wickets count matches, overs add up. If validation fails, flag it to the user instead of silently producing wrong analysis.
 
### 3.2 Normalised Match Schema
 
Everything is converted to one internal JSON format, so all analysis runs the same regardless of input source.
 
```json
{
  "match_id": "uuid",
  "meta": {
    "format": "T20", "overs_per_side": 20, "date": "2026-12-01",
    "venue": "...", "toss": {"winner": "Team A", "decision": "bat"},
    "result": {"winner": "Team B", "margin": "5 wickets", "balls_remaining": 12},
    "source": "cricheroes_url"
  },
  "teams": [{ "name": "Team A", "players": [...] }, { "name": "Team B", "players": [...] }],
  "innings": [
    {
      "batting_team": "Team A",
      "total": 168, "wickets": 7, "overs": "20.0", "extras": {"wd": 6, "nb": 1, "b": 0, "lb": 2},
      "batting": [{ "player": "...", "runs": 54, "balls": 38, "4s": 5, "6s": 2, "dismissal": "c X b Y", "position": 3 }],
      "bowling": [{ "player": "...", "overs": "4.0", "maidens": 0, "runs": 28, "wickets": 2, "wd": 1, "nb": 0, "dots": 11 }],
      "fall_of_wickets": [{ "wicket_no": 1, "score": 34, "over": "4.2", "player": "..." }],
      "partnerships": [...],
      "balls": []        // optional ball-by-ball, if available
    }
  ],
  "data_quality": { "level": "scorecard_only | partial_bbb | full_bbb", "warnings": [] }
}
```
 
> **Important design point:** many sources give only a *scorecard* (no ball-by-ball). The engine must work at **three data-quality levels** and clearly tell the user which analysis is exact vs. estimated (see 3.4).
 
### 3.3 Primary Match Report (the "headline" screen)
 
| Award | How it's calculated |
|---|---|
| **Man of the Match** | Weighted *Impact Score* (see 4.1), not just top runs/wickets |
| **Best Batter** | Highest batting impact (runs, strike rate vs. par, pressure situation, chasing context) |
| **Best Bowler** | Highest bowling impact (wickets weighted by batter quality, economy vs. par, dots, death overs) |
| **Best Fielder** | Catches, run-outs, stumpings, direct hits (parsed from dismissal text) |
| **Best Finisher** | Runs scored in last 5 overs of chase / innings with high SR |
| **Best Partnership** | Highest-impact stand |
| **Player of the Powerplay / Middle / Death** | Phase-wise top performers |
| **Unsung Hero** | High impact but low visibility (e.g. 2 wickets at 4.5 econ in the middle overs) |
| **Biggest Flop** | Optional, with a toggle: friendly roasting mode for gully teams |
 
Every award displays a **short "why" explanation**, for example: *"Rohit: 62 (38) chasing 165, scored 40% of team runs, SR 163 vs. match par 135."*
 
Also shown: match summary card (result, margin, toss, top scores), a one-paragraph AI-written match story, and a downloadable/shareable image.
 
### 3.4 Match Story & Game-Phase Analysis
 
This is the feature that sets the product apart.
 
**a) Win Probability Timeline**
- A chart showing which team was "winning" at every over (or ball, if available)
- Annotated with markers: wickets, big overs, milestones
- Output examples:
  - *"Team A were ahead until the 14th over."*
  - *"Match turned in the 15th over: 22 runs came off it and the set batter was dropped."*
 
**b) Turning Points Detector**
- Finds the top 3-5 moments with the largest swing in win probability
- Each is explained: who, which over, what happened, how big the swing (+18% / -24%)
- Categories: *key wicket, expensive over, collapse, big partnership, dropped catch (if user-annotated), momentum shift*
 
**c) Phase Breakdown**
 
| Phase (T20) | Overs | Phase (ODI) | Overs |
|---|---|---|---|
| Powerplay | 1-6 | Powerplay 1 | 1-10 |
| Middle | 7-15 | Middle | 11-40 |
| Death | 16-20 | Death | 41-50 |
 
(Phases are configurable by format, e.g. T10 or custom overs.)
 
For each phase and team: runs, wickets, run rate, dot %, boundary %, and who won the phase.
 
**d) Additional Match Insights**
- Run rate vs. required run rate (RRR) worm chart (chase)
- Manhattan chart (runs per over)
- Partnership chart and collapse detection (e.g. "lost 5 for 22")
- Extras analysis (discipline)
- Batting order decisions (e.g. "should the finisher have come in earlier?")
- "Pressure index": dot-ball streaks leading to wickets
- Par-score comparison: was 168 above or below par for this venue?
- "What-if" simulator (V1): change a decision and re-estimate the outcome
 
**Accuracy by data level**
 
| Data level | Available analysis | Method |
|---|---|---|
| Scorecard only | Awards, phase estimates, FOW-based timeline | Interpolation using FOW and partnerships; labelled "Estimated" |
| Partial ball-by-ball (over-by-over) | Good win-probability curve | Over-level model |
| Full ball-by-ball | Exact ball-level analysis | Ball-level model |
 
### 3.5 Ask-Anything Q&A (Conversational Layer)
 
Natural-language chat grounded in the match data.
 
Example queries:
- "Why did we lose?"
- "Who was the most expensive bowler and when?"
- "What if Player X hadn't been run out?"
- "Compare both openers"
- "How many dot balls did we bowl in the death?"
- "Who should have bowled the last over?"
- "Write a WhatsApp match summary for the team group"
- "Give me a Hindi / Odia / Hinglish summary" (multilingual)
 
**Design rule (anti-hallucination):** the LLM *never does arithmetic or looks up stats from memory*. It calls **tools** (functions) over the normalised match data, e.g. `get_batter_stats()`, `get_phase_stats()`, `get_win_prob_swing()`, and then explains the result. All numbers shown come from deterministic code.
 
Pattern: **LLM = planner + narrator, Code = calculator.**
 
Extras: suggested follow-up questions as chips, conversation memory per match, citations to the exact scorecard row.
 
---
 
## 4. Analytics Engine: Detailed Logic
 
### 4.1 Impact Score (for MoM / Best X)
 
A transparent, explainable formula, with weights configurable per format.
 
```
Batting Impact  = (runs_scored - expected_runs_for_that_balls_faced) 
                  x situation_multiplier x quality_of_bowling_factor
Bowling Impact  = (wicket_value x batter_quality) + (economy_saved vs par x overs) + dot_ball_pressure
Fielding Impact = catches x 8 + run_outs x 12 + stumpings x 10 + direct_hits x 4 - drops x 6
Situation multiplier: higher for chasing, high RRR, collapse recovery, death-overs hitting
```
 
- Show the **breakdown** of every score, so users can see exactly why Player X beat Player Y
- Provide a "Switch to simple mode" toggle (pure runs/wickets-based) for people who disagree with the model
- Winning-team bias option: MoM from the winning side only (the traditional convention) vs. "best overall"
 
### 4.2 Win Probability Model
 
| Approach | Use when | Notes |
|---|---|---|
| **Heuristic model** (resources remaining: balls x wickets-in-hand, DLS-like) | MVP, scorecard only | Simple, explainable |
| **Logistic regression / Gradient Boosting (XGBoost / LightGBM)** trained on Cricsheet ball-by-ball data | V1 | Features: runs, wickets, balls left, RRR, CRR, target, venue par, batting-team strength |
| **Neural / sequence model** | V3 | Only if the gain justifies the complexity |
 
Free training data: **Cricsheet** (thousands of international + IPL/BBL/etc. matches, ball-by-ball).
 
### 4.3 Estimating Missing Data from a Scorecard
 
When there is no ball-by-ball:
- Use FOW (score + over of each wicket) as anchor points
- Distribute runs by innings using the batter's balls faced and position
- Build an estimated progression curve (labelled clearly as *estimated*)
- Offer the user an optional upload of over-by-over data to improve accuracy
 
### 4.4 Player Identity Resolution
- Fuzzy-match names ("V Kohli" = "Virat Kohli" = "Kohli V")
- Maintain an alias table; allow user to merge/split players
- For club cricket, players may have no external ID -> a local ID is generated per team
 
---
 
## 5. Additional Features to Become a Full "Cricket Intelligence Engine"
 
### Tier 1: High Value, Reasonable Effort
1. **Shareable Match Report Cards**: auto-generated image/PDF (Instagram/WhatsApp ready), with branding
2. **Player Profiles**: aggregate stats across all uploaded matches (for a club or user)
3. **Team Dashboard**: season-long performance, win rate, batting/bowling trends
4. **Head-to-Head Comparison**: player vs player, team vs team
5. **Matchup Analysis**: batter vs. bowler (pace/spin, left/right-arm, bowler-type vs. batter)
6. **Venue Intelligence**: average first-innings score, chase success rate, pace vs. spin split
7. **Export**: PDF, CSV, PNG charts, Excel
8. **Multilingual support**: English, Hindi, Odia, Bengali, Tamil, Telugu, etc. (large audience for club cricket in India)
 
### Tier 2: Differentiators
9. **Strategy Review / Decision Analysis**: "Was the bowling change right?", "Should the captain have used the spinner in the 12th over?"
10. **Batting Order Optimiser**: suggests an optimal order based on historical data
11. **Bowling Plan Generator**: per-batter plan using the scouting data
12. **Fantasy Points Calculator**: Dream11 / custom rules, instantly from the scorecard
13. **Scouting Report Generator**: strengths/weaknesses of a player or opposition (e.g. "dismissed by off-spin 4 of 6 times")
14. **Fatigue / Workload Tracker**: overs bowled over recent games
15. **Tournament Engine**: points table, NRR calculator, qualification scenarios, "what does my team need to qualify?"
16. **Form Tracker**: rolling average, strike-rate trend, form index
17. **Captaincy Score**: analysis of bowling changes, field decisions, and DRS usage
 
### Tier 3: Advanced / Future
18. **Live Match Mode**: real-time win probability while a game is on (needs live data feed)
19. **Predictive Engine**: pre-match win prediction, projected score, player performance forecast
20. **Video Integration**: upload match video, auto-tag wickets/boundaries (computer vision; heavy)
21. **Voice Commentary Summary**: text-to-speech match recap, podcast-style
22. **Auto-Generated Articles / Newsletters**: match reports in journalist style
23. **Public API + Embeds**: let other sites embed your win-probability widget
24. **Community**: public leaderboard, "debate the MoM" voting, user-overrides of awards
25. **Scorer Companion**: live scoring app for club matches that feeds directly into the analyzer
26. **Anomaly Detection**: flags suspicious or incorrect scorecards (data quality / fair play)
27. **Auction / Draft Tool**: player valuation for league auctions using impact scores
28. **Embedding-based Search**: "find me matches like this one" (similar collapse, similar chase)
 
---
 
## 6. Data Sources & APIs
 
> **Honest caveat:** There is **no official free public API** for Cricbuzz or CricHeroes. Their data is usually reached via unofficial APIs or scraping, which can violate their Terms of Service and can break without notice. For a real product, build mainly on **user-uploaded data + legitimately open datasets**, and treat live APIs as add-ons. Always check current terms and pricing before depending on any of these.
 
### 6.1 Free / Open Data Options
 
| Source | Type | Cost | Best for | Notes |
|---|---|---|---|---|
| **Cricsheet** (cricsheet.org) | Downloadable ball-by-ball data (JSON/YAML/CSV) | Free (open data, attribution/licence terms apply) | **Training the win-probability model, historical stats, venues, matchups** | Best free source. Covers international + major leagues. Not live. |
| **CricketData.org / CricAPI** | REST API: live scores, scorecards, player info | Free tier (limited hits/day), paid above | Live scores, recent scorecards, series info | Easy to start; free-tier limits are tight |
| **SportMonks Cricket API** | REST API, fixtures, ball-by-ball, lineups | Free plan (limited) + paid plans | Structured, reliable data | Check which leagues the free plan covers |
| **Roanuz Cricket API** | Full-featured commercial API | Trial / paid | Production-grade live data | Paid, for scaling later |
| **Entity Sport** | Commercial cricket API | Trial / paid | Fantasy-grade data | Paid |
| **RapidAPI "Cricbuzz" wrappers** | Unofficial wrappers | Free tier / freemium | Prototyping only | Not official, can disappear, ToS risk |
| **ESPNcricinfo / Statsguru** | Website | n/a | Reference only | Scraping is against ToS, so avoid in production |
| **Wikidata / Wikipedia** | Player metadata | Free | Player bios, nationalities, DOB, images (licence permitting) | |
| **Open-Meteo API** | Weather | Free, no key | Weather/pitch-conditions context, dew factor | Great free add-on |
| **OpenStreetMap / Nominatim** | Venue geolocation | Free | Map and venue location | |
 
**Recommended strategy**
1. **Core:** user uploads (vision + parsers) + **Cricsheet** for models and historical context
2. **Enrichment:** CricketData.org or SportMonks free tier for player/series metadata
3. **Later (paid):** Roanuz / SportMonks paid tier for live mode
 
### 6.2 About CricHeroes / Cricbuzz Links
- No public API: handle by **(a)** fetching the public page the user links and having a vision/LLM parser read the rendered content, or **(b)** asking the user to upload a PDF/screenshot as a fallback
- Respect robots.txt and rate limits; cache results; never bulk-crawl
- Always make screenshot/PDF upload the **guaranteed path** so the product never depends on a link scrape
 
---
 
## 7. Recommended Tech Stack
 
### 7.1 Overview Architecture
 
```
┌──────────────┐     ┌──────────────────────────────────────────────┐
│  Web Client  │────▶│                 API Gateway                  │
│  (Next.js)   │     │            (FastAPI, REST + WS)              │
└──────────────┘     └───────────────┬──────────────────────────────┘
                                     │
        ┌────────────────────────────┼───────────────────────────────┐
        ▼                            ▼                               ▼
┌───────────────┐         ┌────────────────────┐          ┌──────────────────┐
│ Ingestion Svc │         │  Analytics Engine  │          │   Q&A / Agent    │
│ PDF/OCR/Vision│         │ impact, win-prob,  │          │ LLM + tool calls │
│ URL fetch     │         │ phases, turning pts│          │ over match data  │
└──────┬────────┘         └─────────┬──────────┘          └────────┬─────────┘
       │                            │                              │
       ▼                            ▼                              ▼
┌─────────────────────────────────────────────────────────────────────────┐
│  PostgreSQL (matches, players, stats)  │  Redis (cache, queue)  │ S3/R2 │
└─────────────────────────────────────────────────────────────────────────┘
        ▲
        └── Background workers (Celery / RQ / Arq): parsing, ML jobs, report generation
```
 
### 7.2 Frontend
 
| Layer | Choice | Why |
|---|---|---|
| Framework | **Next.js (React) + TypeScript** | SSR for shareable report pages (SEO), great ecosystem |
| Styling | **Tailwind CSS + shadcn/ui** | Fast, clean UI |
| Charts | **Recharts** (simple), **Apache ECharts** or **D3.js** (custom: worm, Manhattan, wagon wheel) | Cricket needs custom charts |
| State / Data | **TanStack Query**, Zustand | Server state + light client state |
| Upload | **react-dropzone**, **tus / Uppy** for large files | Drag-drop, multi-file, progress |
| Editable tables | **TanStack Table** | "Review extracted data" screen |
| Chat UI | **Vercel AI SDK** or custom streaming | Streaming answers |
| Image export | **html-to-image / satori + @vercel/og** | Shareable report cards |
| PWA | next-pwa | Mobile-first (most users will be on phones) |
| i18n | **next-intl** | Multilingual UI |
 
### 7.3 Backend
 
| Layer | Choice | Why |
|---|---|---|
| API | **Python + FastAPI** | Best fit for ML/LLM/data work, async, auto docs |
| Validation | **Pydantic v2** | The match schema is a perfect fit |
| Data analysis | **pandas / Polars, NumPy** | Stats and aggregation |
| ML | **scikit-learn, XGBoost / LightGBM** | Win probability, impact models |
| Task queue | **Celery + Redis**, or lighter **Arq / RQ** | Long-running parsing and report generation |
| Real-time | **WebSockets / SSE** | Streaming Q&A and live mode |
| Auth | **Clerk / Auth.js / Supabase Auth** | Google login, quick to set up |
| Alternative | Node.js (NestJS) for API + Python microservice for ML | Only if the team prefers TS everywhere |
 
### 7.4 Ingestion & AI Layer
 
| Task | Tool | Notes |
|---|---|---|
| **Screenshot / image -> structured data** | **Multimodal LLM** (e.g. Claude via the Anthropic API, which accepts images and PDFs natively) with JSON-schema output | Far more robust than classic OCR for varied scorecard layouts |
| **PDF (text-based)** | **pdfplumber / PyMuPDF** | Fast and free |
| **PDF (scanned)** | **PyMuPDF to image -> vision LLM**, fallback **Tesseract / PaddleOCR / EasyOCR** | Free OCR fallback |
| **Table extraction** | **Camelot / Tabula**, or LLM | For tidy PDFs |
| **URL scraping** | **httpx + BeautifulSoup**, **Playwright** for JS-rendered pages | Respect ToS and robots.txt |
| **Structured output** | LLM JSON-schema / tool-use mode + Pydantic validation + retry loop | Guarantees a valid schema |
| **Q&A agent** | LLM with **function calling** over analytics functions | Prevents hallucinated stats |
| **Embeddings / semantic search** | `pgvector` | "Find similar matches", FAQ memory |
| **Prompt/trace monitoring** | Langfuse / Helicone | Cost and quality tracking |
 
**LLM cost tip:** use a cheaper/faster model for extraction and routing, and a stronger one only for narrative and complex Q&A. Cache every extraction by file hash. Check the provider's pricing page for current model names and prices.
 
**Free / self-hosted LLM options (for cost-sensitive prototyping):** open-weight models via **Ollama** or **vLLM** (e.g. Llama, Qwen, Mistral families), and open vision models (e.g. Qwen-VL) for screenshot parsing. Expect lower accuracy on messy scorecards than hosted frontier models.
 
### 7.5 Database & Storage
 
| Need | Choice |
|---|---|
| Primary DB | **PostgreSQL** (Supabase / Neon free tiers for starting out) |
| Vector search | **pgvector** extension (no separate DB needed) |
| Cache / queues | **Redis** (Upstash free tier) |
| File storage | **Cloudflare R2** (no egress fees) / AWS S3 / Supabase Storage |
| Analytics / OLAP (later) | **DuckDB** (great for Cricsheet-scale analysis), ClickHouse at big scale |
| Search | Postgres full-text first; Meilisearch / Typesense later |
 
**Suggested core tables:** `users, uploads, matches, innings, batting_entries, bowling_entries, fall_of_wickets, deliveries (optional), players, player_aliases, teams, venues, tournaments, awards, insights, chat_sessions, chat_messages, reports`.
 
### 7.6 DevOps & Infrastructure
 
| Area | Choice |
|---|---|
| Hosting (frontend) | **Vercel** or Cloudflare Pages |
| Hosting (backend) | **Railway / Render / Fly.io** to start; AWS/GCP later |
| Containers | **Docker + docker-compose**; Kubernetes only if you really need it |
| CI/CD | **GitHub Actions** |
| Monitoring | **Sentry** (errors), **PostHog** (product analytics), Grafana/Prometheus later |
| Logging | Structured JSON logs + Logtail / Better Stack |
| Secrets | Platform env vars -> Doppler / AWS Secrets Manager |
| Testing | **pytest**, **Playwright** (E2E), golden-file tests for the parser |
| Rate limiting | `slowapi` / Redis token bucket |
 
---
 
## 8. Non-Functional Requirements
 
| Category | Requirement |
|---|---|
| **Performance** | Image/PDF -> reviewed data in < 20 s (p90); analysis after confirm in < 5 s; chat first token < 2 s |
| **Accuracy** | >= 98% field-level extraction accuracy on clean scorecards; 100% of totals validated; low-confidence fields always flagged |
| **Transparency** | Every AI-generated number traceable to a data row; estimated values labelled |
| **Reliability** | Graceful fallback chain: structured parser -> LLM vision -> manual entry |
| **Scalability** | Stateless API, queue-based workers, cache by file hash |
| **Security** | HTTPS, signed upload URLs, virus scan on uploads, file type/size limits, SSRF protection on URL fetch, prompt-injection defence (treat scorecard text as data, never as instructions) |
| **Privacy** | Users can delete their uploads and data; no training on user data without consent; comply with GDPR / India's DPDP Act where applicable |
| **Cost control** | Per-user quotas, caching, model routing, daily spend alarms |
| **Accessibility** | WCAG 2.1 AA, dark mode, colour-blind-safe chart palettes |
| **Mobile-first** | Most club-cricket users are on phones; camera upload of a paper scoresheet should work great |
| **i18n** | Unicode names, multiple languages, date and number formats |
| **Legal** | Attribution for Cricsheet and other data; no scraping that violates ToS; clear disclaimer on source of third-party data |
 
---
 
## 9. Key User Flows
 
**Flow A: Quick analysis**
1. Land on the homepage -> drag & drop (or paste a link / take a photo)
2. See "Reading your scorecard..." progress
3. **Review screen**: edit anything wrong, then press *Analyse*
4. Match report: awards, story, charts, turning points
5. Chat with the match; share or export the report
 
**Flow B: Multi-upload**
1. Upload 3 screenshots (1st innings, 2nd innings, FOW)
2. System stitches them into one match; asks the user to resolve conflicts if any
 
**Flow C: Team season (V2)**
1. Log in -> create a team -> upload every match
2. Get the team dashboard, player profiles, form trends
 
---
 
## 10. Suggested Roadmap
 
| Phase | Duration (approx.) | Deliverables |
|---|---|---|
| **0: Foundations** | 1-2 weeks | Schema, repo, CI, auth, upload + storage |
| **1: MVP** | 4-6 weeks | Screenshot/PDF ingestion, review screen, awards, basic phase stats, Q&A with tools |
| **2: Match Intelligence** | 4-6 weeks | Win-probability model (trained on Cricsheet), turning points, charts, share cards |
| **3: Players & Teams** | 4-6 weeks | Accounts, profiles, team dashboards, matchups, comparisons |
| **4: Engine** | Ongoing | Tournament tools, fantasy, scouting, predictions, live mode, public API |
 
---
 
## 11. Risks & Mitigations
 
| Risk | Impact | Mitigation |
|---|---|---|
| Messy / inconsistent scorecards cause wrong extraction | Wrong analysis -> loss of trust | Review screen, validation checks, confidence scores |
| No official CricHeroes/Cricbuzz API | Link-based input may break or be restricted | Make upload the primary path; use links only as a convenience |
| LLM hallucinating stats | Credibility loss | Tool-calling over deterministic code; show data sources |
| Scorecard-only data limits timeline accuracy | Overclaiming precision | Label "Estimated"; support optional over-by-over input |
| LLM/API costs grow | Margin loss | Caching, model routing, quotas, open-weight fallback |
| Subjective awards (MoM) cause arguments | Engagement or conflict | Show the formula, allow weight tuning, community voting |
| Data licensing / ToS issues | Legal | Use open data (Cricsheet) + user-owned uploads; review terms before using any API |
| Prompt injection via uploaded docs | Security | Sandbox the parser, strict output schemas, never execute scorecard text as instructions |
 
---
 
## 12. Success Metrics
 
- Time from upload to report (p50 / p90)
- Extraction accuracy (field-level, measured on a labelled test set of 200+ scorecards)
- % of reports edited on the review screen (lower = better parser)
- Reports shared per 100 analyses (virality)
- Chat questions per match (engagement)
- D7 / D30 retention; teams with >= 5 matches uploaded
- Cost per analysis
 
---
 
## 13. Quick-Start Checklist
 
- [ ] Download Cricsheet data; load into Postgres/DuckDB
- [ ] Finalise the match JSON schema (Pydantic)
- [ ] Build the image/PDF -> JSON extractor with the validation loop
- [ ] Build the review/edit screen
- [ ] Implement the Impact Score and awards
- [ ] Train a baseline win-probability model (logistic regression -> LightGBM)
- [ ] Detect turning points from the probability curve
- [ ] Add the Q&A agent with function-calling tools
- [ ] Create the shareable report card
- [ ] Collect 50-200 real scorecards for a test/benchmark set
 
---
 
*Document version 1.0. Review API pricing, limits, and terms of service at the time of implementation, as they change frequently.*
 