# 🚀 Hermes Job Search Pipeline

A self-hosted, AI-powered job search automation pipeline built on the **[Hermes Agent](https://hermes-agent.nousresearch.com)** by [Nous Research](https://nousresearch.com).

This system acts as a personal, 24/7 AI recruiter — automatically discovering relevant job postings across dozens of ATS platforms, filtering noise, enriching job descriptions, and using LLMs to tailor resumes and cover letters for each role.

> **Note:** This repository documents the architecture and concept. A full open source release with installable code is planned for a future date. If you're interested in using or building on this, feel free to open an issue or reach out directly.

---

## ✨ What It Does

1. **Daily Discovery** — Queries Greenhouse, Lever, Ashby, Workday, SmartRecruiters, Jobvite, Workable, BambooHR, iCIMS, Taleo, and more via the Serper Google Search API. Runs automatically every morning via a scheduled cron job.
2. **Smart Filtering** — Deduplicates postings, removes already-seen jobs, filters out international and non-target roles, and validates that URLs point to real individual job postings rather than listing pages.
3. **JD Enrichment** — Uses Playwright to scrape the full job description directly from each ATS. An optional GPT-4o Mini pass cleans and structures the text for better resume matching.
4. **Telegram Notifications** — Sends a daily digest of new matching roles to your phone each morning.
5. **CLI Approvals** — Review the daily batch via the `hermes-jobs` CLI. Approve or skip each role in seconds.
6. **Resume Tailoring** — Claude Sonnet rewrites your base resume to match the specific job description, emphasizing the most relevant experience and keywords.
7. **Jobscan Integration (Optional)** — Runs the tailored resume and JD through Jobscan via Playwright automation to verify ATS keyword match score before applying.
8. **Cover Letters** — Generates a personalized cover letter based on the tailored resume and JD.
9. **Tracking** — Logs every application to a Google Sheet and saves tailored documents to an organized Google Drive folder structure.

---

## 🏗 Architecture

The pipeline runs natively on **macOS** and is built on top of the [Hermes Agent](https://hermes-agent.nousresearch.com) (Nous Research) for scheduling, Telegram communication, and LLM orchestration.

### How It Works

```
Serper Queries → Filter & Dedupe → JD Enrichment → Telegram Notification
                                                            ↓
                                                    CLI Approval
                                                            ↓
                                         Resume Tailor → Jobscan → Cover Letter
                                                            ↓
                                              Google Drive + Sheets Tracking
```

### Agent Layer
- **Hermes Agent (Nous Research)** — Always-on local agent handling scheduling, Telegram, and LLM routing
- Primary model: **Kimi K2.5 (Moonshot AI)** via OpenRouter — ultra-low cost, long context, ideal for 24/7 uptime
- Planning and complex tasks handled via **Claude (Anthropic)** in desktop Cowork sessions
- Shared memory and context sync across both agents via **[Honcho](https://honcho.dev)**

### Model Routing via OpenRouter

All LLM calls go through a single OpenRouter API key, with different models assigned per task:

| Task | Model | Why |
|---|---|---|
| Conversational Q&A / agent uptime | Kimi K2.5 | Ultra-low cost, long context |
| Resume tailoring + cover letters | Claude Sonnet | Best writing quality |
| JD cleanup + scoring | GPT-4o Mini | Fast, cheap, accurate extraction |
| Quick classification | Claude Haiku | Low latency |

### External Services
- **[Serper](https://serper.dev)** — Google-based job search queries
- **[OpenRouter](https://openrouter.ai)** — Single API gateway for all LLM calls
- **Google Drive & Sheets** — Document storage and application tracking
- **Telegram** — Mobile notifications and approval workflow
- **[Jobscan](https://jobscan.co) (Optional)** — ATS keyword match scoring

---

## 💸 Cost

Aggressively optimized for cost. Typical monthly spend for an active job search:

| Component | Model | Est. Cost |
|---|---|---|
| Daily discovery (Serper) | — | ~$1–3 / month |
| Always-on agent (Kimi K2.5) | moonshotai/kimi-k2.5 | ~$0.03–0.10 / month |
| JD enrichment | GPT-4o Mini | ~$0.002 / job |
| Resume tailoring + cover letter | Claude Sonnet | ~$0.05–0.15 / application |

**Total: typically under $5/month** for an active search applying to 20–30 tailored roles.

---

## 🎯 Role Targeting

The discovery engine is configurable for any job type. The default configuration targets **Scrum Master / Agile Coach / Program Manager** roles. Customization involves updating three variables in `discover_now.py`:

- `QUERIES` — ATS-specific search strings for your target titles
- `ROLE_ALLOWLIST` — Title keywords required to pass the filter
- `PM_AGILE_SIGNALS` — Domain-specific signals for relevance scoring

---

## ❓ FAQ

**Is the code available?**
A full open source release is planned. This repo currently documents the architecture. Open an issue if you're interested in early access or want to collaborate.

**Does this work on Linux or Windows?**
The Hermes gateway uses macOS `launchd` for the persistent background service. Linux support via `systemd` is theoretically possible. The pipeline scripts themselves are platform-agnostic Python/Node.

**Is my data private?**
Everything stays on your machine. Only the content of API calls — resume text, JD text — is sent to LLM providers via OpenRouter and to Serper for search queries, per those providers' standard privacy terms.

**Can I use this without OpenRouter?**
Yes. The pipeline uses standard OpenAI-compatible API calls and can be pointed at any provider directly.

**Is this available as a service?**
Not yet, but it's something being explored. If you're interested, open an issue or reach out — gauging interest now.

---

## 🙏 Built With

- [Hermes Agent](https://hermes-agent.nousresearch.com) by [Nous Research](https://nousresearch.com)
- [OpenRouter](https://openrouter.ai) — multi-model API gateway
- [Honcho](https://honcho.dev) — cross-session agent memory
- [Serper](https://serper.dev) — Google Search API
- [Playwright](https://playwright.dev) — ATS scraping
