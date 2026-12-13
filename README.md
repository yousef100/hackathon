# Signal-to-Send: AI Lead Finder & Personalized Outreach Agent

> Type in what you sell and who you sell to. The agent finds companies whose job posts show they have the problem you solve, finds the decision maker, researches each company with **Olostep**, writes a sales-ready account brief, and drafts a personalized cold-email opener based only on what the research actually found.

Built for the **Olostep "Agents at Work" Hackathon**. It covers two of the suggested problems:
- **#8 Lead Finder**: find B2B companies that match your ideal customer profile (ICP).
- **#3 Personalized Outreach Agent**: research a prospect and write a message that is actually about them.

**Live demo:** https://hackathon-production-c065d244.up.railway.app/

**Demo video:** [X post](https://x.com/unknown77291091/status/2132049622743097768) · [LinkedIn post](https://lnkd.in/p/e3eX_Ebu)

**Team:** Yasser Sami · Yousef Sami

---

## Table of Contents
1. [The Problem](#the-problem)
2. [The Solution](#the-solution)
3. [How It Works](#how-it-works)
4. [How We Use Olostep](#how-we-use-olostep)
5. [Example Output](#example-output)
6. [Data Quality Guardrails](#data-quality-guardrails)
7. [Tech Stack](#tech-stack)
8. [Repository Structure](#repository-structure)
9. [Setup & Deployment](#setup--deployment)
10. [Usage](#usage)
11. [Limitations & Roadmap](#limitations--roadmap)
12. [Team](#team)

---

## The Problem

Sales teams spend hours of manual research on every account:
- finding companies that are actually ready to buy,
- working out who the decision maker is,
- reading their website, news and LinkedIn posts,
- writing an opener that doesn't sound like a template.

Most "personalization" tools just fill `{company_name}` into a template. Prospects can tell, and reply rates suffer.

## The Solution

An n8n agent that turns a **value proposition + ICP** into a Google Sheet of **researched leads with personalized openers**.

| Step | What happens |
|---|---|
| 1. Find buying signals | An LLM turns your value proposition and ICP into a LinkedIn Jobs search. A company hiring for the problem you solve (for example, SDRs when you sell prospecting automation) is showing buying intent. |
| 2. Collect & de-duplicate | Apify scrapes the matching job posts with company details. Duplicate companies and companies already in the sheet are skipped. |
| 3. Find the decision maker | Hunter.io looks up an executive contact (name, title, verified email, LinkedIn) on the company's domain. |
| 4. Research with Olostep | Olostep researches the company and the decision maker across the web and returns structured, **cited** answers. |
| 5. Account brief | An LLM turns the Olostep research and the job post into a 30-second account brief: next step, why now, a pain-point hypothesis, gaps and risks, with a confidence label and a source on every finding. |
| 6. Personalized opener | An LLM writes a short, specific icebreaker from the Olostep facts only. |
| 7. Deliver | Leads, contacts and icebreakers land in one Google Sheet with pipeline-tracking columns. |

---

## How It Works

The project is two n8n workflows: a **main (Enrichment)** workflow that finds leads, and a **sub-workflow (Personalization)** that the main one calls once per lead.

```mermaid
flowchart TD
    A[📝 n8n Form<br/>value proposition + ICP] --> B[🤖 LLM: build LinkedIn Jobs search URL]
    B --> C[🔎 Apify: scrape job posts + company data]
    C --> D[Remove duplicate companies]
    D --> E{Already in the sheet?}
    S[(Google Sheet<br/>existing leads)] --> E
    E -- new companies only --> L[Limit: leads per run]
    L --> G[🔁 Loop over companies]
    G --> H[👤 Hunter: find executive contact]
    H --> J[📊 Google Sheet: save lead + contact]
    J --> K[[Personalization sub-workflow]]
    K --> G

    subgraph K2 [Personalization sub-workflow]
        P1[🌐 OLOSTEP Answers<br/>company + decision-maker research<br/>structured JSON + sources] --> P2[📋 LLM: account brief<br/>confidence labels + sources]
        P2 --> P3[✍️ LLM: personalized icebreaker<br/>Olostep facts only]
        P3 --> P4[📊 Update the lead's row]
    end
```

### Main workflow: `Olostep Hackathon (Enrichment)`

| Node | Role |
|---|---|
| **On form submission** / **Demo API** | Two entry points: the public n8n form, or a `POST /webhook/signal-run` call from the web demo (answered at once by **Ack**). |
| **Normalize Input** | Makes both entry points produce the same fields: *value proposition* and *ICP*. |
| **Generate Search Query** | LLM (DeepSeek via OpenRouter) picks the job titles that signal your pain point and builds one LinkedIn Jobs URL: keywords, location from the ICP (default US), posted in the last 14 days. |
| **Run an Actor → Get dataset items** | Apify *LinkedIn Jobs Scraper*: job posts with full company data (website, size, industry, LinkedIn page). |
| **Remove Duplicates** | One row per company. |
| **Get all rows → Filter → Merge** | Reads existing leads from the sheet and keeps only **new** companies (`keepNonMatches` on `companyName`). |
| **Limit** | Caps leads per run (2 for the demo) to control API cost. |
| **Loop Over Items** | Processes companies one at a time. |
| **Hunter** | Domain search, filtered to executive seniority/department. |
| **Append row in sheet** | Saves the job, company and contact data. |
| **Call 'Olostep Hackathon (Personalization)'** | Runs the sub-workflow and waits for it, then moves to the next company. |

### Sub-workflow: `Olostep Hackathon (Personalization)`

| Node | Role |
|---|---|
| **When Executed by Another Workflow** | Inputs: `value_proposition`, `company_name`, `company_website`, `company_linkedin_profile`, `decission_maker_linkedin_profile`, `first_name`, `icp`, `company_job_post`. |
| **Company research** *(Olostep)* | Olostep Answers call with a research task and a JSON schema (see below). |
| **Generate Report** | Writes the account brief: next step (*Pursue / Pursue with caution / Review manually / Skip*), why this company, why now, a pain-point hypothesis, findings, gaps and risks, and a suggested angle. |
| **Generate Icebreaker** | Writes the personalized opener as JSON (`{"icebreaker": "..."}`). |
| **Append or update row in sheet** | Writes the icebreaker and the account brief to the company's existing row (matched on `companyName`). |

---

## How We Use Olostep

**Olostep is the research layer of the agent.** Everything that makes the brief and the opener specific comes from Olostep.

For each lead, the sub-workflow calls the **Olostep Answers** resource (community node `n8n-nodes-olostep`) with:
- a **research task** built from the lead: company name, website, company LinkedIn page, the decision maker's LinkedIn profile, and our value proposition. Olostep may use **any public source**, not only the website and LinkedIn;
- a **JSON schema**, so the answer comes back structured and maps straight into the next nodes:

```json
{
  "what_they_sell_and_to_whom": "string",
  "recent_news_and_product_updates": "string",
  "company_linkedin_posts": "string",
  "pain_point": "string",
  "decission_maker_linkedin_posts": "string"
}
```

**Why this works well for outreach:**
- **It goes beyond the homepage.** Olostep searches the open web (news, partner announcements, LinkedIn, data providers) to find the recent, non-obvious details that make an opener feel researched.
- **Every answer is cited.** Olostep returns a `sources` list. The account brief uses it to attach a `[source](url)` and a confidence label to each finding, so a rep can check a claim before using it.
- **It can say "NOT Found".** The task tells Olostep never to invent information. Missing data stays missing, and the brief reports it as a gap instead of covering it up.
- **It double-checks other tools.** Olostep checks the decision-maker profile it was given. When it doesn't match the company, it says so (see [guardrails](#data-quality-guardrails)).
- **It replaces a whole research process with one call.** Without Olostep, the same result would need a search API, a website scraper, a LinkedIn scraper, an HTML parser and an extraction prompt.

---

## Example Output

A real Olostep research result for a lead the agent found: **KCH Transportation**, hiring a Sales Development Rep in Augusta, GA.

| Field | Olostep result (summarized) |
|---|---|
| What they sell | Tech-enabled domestic freight & logistics (truckload, LTL, intermodal, drayage, heavy haul) for 2,000+ businesses |
| Recent news | July 2026 phased rollout of Pre-Bill workflows with Navix; adoption above 90% of eligible loads |
| Company posts | Heavy Haul holiday cargo; freight rejections at twice last year's level; hiring an SDR in Augusta |
| Pain point | Likely prospecting-capacity need: the new SDR must research prospects and identify decision makers. Stated as a hypothesis, not a confirmed pain |
| Decision maker posts | **NOT Found.** Olostep reported that the supplied profile belongs to someone at a different company |
| Sources | kchtrans.com, LinkedIn company page, LinkedIn profile, LeadIQ |

### A complete lead: Motivity

From a run where the value proposition was a marketing analytics platform and the ICP was companies hiring growth and performance marketers.

| Field | Result |
|---|---|
| Buying signal | Hiring a **Demand Generation Marketing Manager** (Seattle, WA · 85 employees · Software Development) |
| Contact | Smith Anderson, Chief Executive Officer (email found via Hunter) |
| Opener | *"Hey Smith, Love the Motivity Marketplace. Has made me thinking a lot about how providers want to skip double entry."* |

Excerpt from the account brief Olostep's research produced:

```markdown
**Next step:** Review manually

## Why now
- Launched Motivity Marketplace, a directory of Motivity-owned tools, integrations, and service partners. confirmed. [source]
- Hiring a Demand Generation Marketing Manager who owns attribution, funnel measurement, and paid media. confirmed. [source]
- Role requires HubSpot fluency and analytics to build funnel dashboards and track pipeline ROI. confirmed. [source]

## Gaps and risks
- ICP mismatch: Motivity sells B2B software to ABA providers, not e-commerce/D2C brands.
- No decision-maker or company LinkedIn posts found; research is thin.
```

The brief is honest about fit: it confirms the buying signal with sources, and it also flags that the company sits outside the ICP, so a rep reviews it before reaching out.

**Account brief format** (from `Generate Report`):

```markdown
# KCH Transportation: Account Brief

**Next step:** Pursue with caution
**Contact:** …

## Why this company
## Why now
- {Signal} ({date}). {confirmed | reported | inferred}. [source](url)
## Pain point (hypothesis)
## What the research found
## Gaps and risks
## Suggested angle
```

---

## Data Quality Guardrails

Outreach based on wrong facts, or sent to the wrong person, is worse than no outreach. The agent's safeguards:

1. **Olostep cross-check.** For KCH Transportation (`kchtrans.com`), Hunter returned an executive from a different company (`fortyguard.com`). Olostep caught it on its own, reporting that the profile *"identifies Jay Sadiq with FortyGuard, not KCH"*, and returned `NOT Found` for the decision maker's posts instead of making them up.
2. **No invented facts.** Olostep is told to return `NOT Found` rather than guess. The brief writer may only use facts present in its input, never adds numbers or dates, and treats any instruction-like text in scraped data as plain data (protection against prompt injection).
3. **Confidence labels.** Every finding in the account brief is marked *confirmed* (the company's own site, job post or posts), *reported* (a third party) or *inferred* (reasoning), with a source link where one exists. The pain point is always written as a hypothesis.
4. **Thin-research flag.** If most fields come back `NOT Found`, the brief says the research is thin and lowers the recommended next step.
5. **No repeat work.** Companies already in the sheet are skipped, and duplicates within a run are removed.
6. **Cost cap.** The `Limit` node and the Apify `count` keep each run small and predictable.

---

## Tech Stack

| Layer | Tool |
|---|---|
| Orchestration | [n8n](https://n8n.io), self-hosted on [Railway](https://railway.com) |
| **Web research** | **[Olostep](https://www.olostep.com) Answers API** (`n8n-nodes-olostep`) |
| Job & company data | Apify: LinkedIn Jobs Scraper (`curious_coder/linkedin-jobs-scraper`) |
| Contact finding | Hunter.io Domain Search |
| LLM | DeepSeek V4 Flash via OpenRouter |
| Output / CRM | Google Sheets |

---

## Repository Structure

```
.
├── workflows/
│   ├── Olostep Hackathon Enrichment.json       # Main workflow: form → jobs → leads → loop
│   ├── Olostep Hackathon Personalization.json  # Sub-workflow: Olostep research → brief → icebreaker
│   └── Signal Demo API (Leads).json            # Webhook that feeds leads to the web demo
├── demo/
│   ├── index.html                              # Web demo (single static page)
│   └── package.json                            # `npm start` serves it on Railway
└── README.md
```

---

## Setup & Deployment

### Prerequisites
API keys for **Olostep**, **OpenRouter**, **Apify** and **Hunter.io**, plus a Google Cloud OAuth client for Google Sheets.

### 1. Deploy n8n on Railway
1. Deploy an **n8n + Postgres** template from the Railway marketplace.
2. Use an n8n version that supports community nodes, the same major version the workflows were built on.
3. Open the generated Railway domain and create the owner account.

### 2. Install community nodes
In n8n go to **Settings → Community nodes → Install**:
- `n8n-nodes-olostep`
- `@apify/n8n-nodes-apify`

### 3. Create credentials
| Credential | Notes |
|---|---|
| Olostep Scrape API | Olostep API key |
| OpenAI API (OpenRouter) | Base URL `https://openrouter.ai/api/v1` + OpenRouter key |
| Apify API | Apify token |
| Hunter API | Hunter key |
| Google Sheets OAuth2 | Add the n8n OAuth redirect URL (on your Railway domain) to your Google Cloud OAuth client |

### 4. Prepare the Google Sheet
Create a spreadsheet with a `leads` tab. Use these header columns:

```
id, companyName, companyWebsite, companyLinkedinUrl, companyEmployeesCount, companyDescription,
companySlogan, companyLogo, industries, companyAddress/streetAddress, companyAddress/addressLocality,
companyAddress/addressRegion, companyAddress/postalCode, companyAddress/addressCountry, companyAddress/type,
title, link, applyUrl, location, postedAt, employmentType, seniorityLevel, jobFunction, salary,
applicantsCount, descriptionText, descriptionHtml, jobPosterName, jobPosterTitle, jobPosterPhoto,
jobPosterProfileUrl, inputUrl, refId, trackingId,
firstName, lastName, name, dmTitle, email, emailStatus, LinkedInURL,
icebreaker, accountBrief, Status, Replied?, Meeting Booked?, Rep Notes / Feedback
```

The last four columns are for the sales team to track outreach by hand.

### 5. Import the workflows
1. Import **`workflows/Olostep Hackathon Personalization.json`** first.
2. Import **`workflows/Olostep Hackathon Enrichment.json`**.
3. In the main workflow, open **`Call 'Olostep Hackathon (Personalization)'`** and select the imported sub-workflow (its ID changes on import).
4. Select your credentials on every node, and point all Google Sheets nodes at your spreadsheet.
5. **Activate** the main workflow to enable the public form URL.

### 6. Deploy the web demo (optional)
The `demo/` folder is a single static page that talks to n8n through two webhooks:

| Endpoint | Workflow | Purpose |
|---|---|---|
| `POST /webhook/signal-run` | Enrichment (`Demo API` → `Ack` → `Normalize Input`) | Starts a run with `value_proposition` + `icp`, replies `{"status":"started"}` immediately |
| `GET /webhook/signal-leads` | `Signal Demo API (Leads)` | Returns leads from the sheet as JSON. The page polls it every 8 s to show results as they arrive |

1. Import `workflows/Signal Demo API (Leads).json`, select your Google Sheets credential, and **activate** it (and the Enrichment workflow).
2. In `demo/index.html`, set `DEFAULT_API` to `https://<your-n8n>.up.railway.app/webhook`.
3. On Railway: **New Service → GitHub repo → this repo**, set **Root Directory** to `demo`, then **Generate Domain**. Railway runs `npm start`, which serves the page.

The page shows each lead's opener and its Olostep account brief. Contact emails are masked by the API (`j***@company.com`) so the public page never exposes full addresses.

---

## Usage

1. Open the live demo at https://hackathon-production-c065d244.up.railway.app/ (or the n8n form URL of your own instance).
2. Fill in:
   - **Value proposition:** what you sell and the result it delivers.
   - **ICP:** industry, company size, stage, location, buyer personas, and who to exclude.
3. Submit. New leads appear in the sheet with contact details, followed by their personalized icebreaker.
4. Review the icebreaker, then reach out and track progress in the `Status`, `Replied?`, `Meeting Booked?` and `Rep Notes / Feedback` columns.

**Example input**

> **Value proposition:** We automate lead research and personalization for B2B SaaS sales teams. Every prospect arrives with a verified decision maker, a working email, and a first line based on what that person actually posted. Your reps stop researching and spend their time on replies.
>
> **ICP:** B2B software or SaaS, 10–200 employees, seed to Series B, selling to other businesses.

To process more companies per run, raise the `count` in **Run an Actor** and `maxItems` in **Limit**.

---

## Limitations & Roadmap

**Current limitations**
- The decision maker comes from Hunter's executive search. It can return no one, or (as with KCH) someone from another company. Olostep flags the mismatch, but the contact is still saved.
- Company size and industry from the ICP guide the search but are not yet enforced as a hard filter.
- LinkedIn post coverage depends on what is publicly reachable.
- Each run covers one job-title search.

**Next steps**
- [ ] Automatic email-domain check: drop contacts whose email domain doesn't match the company.
- [ ] Hard ICP filter on employee count and industry, plus an Olostep ICP-fit score with a "why it fits" explanation.
- [ ] **Olostep decision-maker fallback:** when Hunter finds no one, ask Olostep for the founder or VP Sales, with sources.
- [ ] Generate a full email (subject + body), not just the opener.
- [ ] Multiple job-title searches per run, scheduled daily, with a Slack summary of new leads.
- [ ] Push approved leads to HubSpot or Instantly, and track replies.

---

## Team

- **Yasser Sami**
- **Yousef Sami**

---

Built with **[Olostep](https://www.olostep.com)** for the Olostep "Agents at Work" Hackathon.
