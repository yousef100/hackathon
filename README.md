# Signal-to-Send: AI Lead Finder & Personalized Outreach Agent

> Type in what you sell and who you sell to. The agent finds companies that are hiring for the problem you solve, checks that they match your ideal customer profile (ICP) and finds the decision maker. It then researches each company with **Olostep** and writes a cold email built only on verified, cited facts.

Built for the **Olostep "Agents at Work" Hackathon**. It covers two of the suggested problems:
- **#8 Lead Finder**: find companies that match your ICP and say why each one fits.
- **#3 Personalized Outreach Agent**: research a prospect and write a message that is actually about them.

🎥 **Demo video:** [X](LINK) · [LinkedIn](LINK)
🧩 **Live form (n8n on Railway):** `https://<your-app>.up.railway.app/form/<form-id>`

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

Sales teams spend hours on manual prospect research for every account:
- finding companies that are actually ready to buy,
- working out who the decision maker is,
- reading their website, news and LinkedIn posts,
- writing an opener that doesn't sound like a template.

Most "personalization" tools just fill `{company_name}` into a template. Prospects can tell, and reply rates suffer.

## The Solution

An n8n agent that turns a **value proposition + ICP** into a sheet of **ready-to-send, research-backed emails**.

| Step | What happens |
|---|---|
| 1. Find buying signals | An LLM turns your ICP into a LinkedIn Jobs search. A company that is hiring for the problem you solve (for example, SDRs) is showing intent. |
| 2. Filter to the ICP | Job posts are scraped, duplicates and companies already in the sheet are removed, and companies outside your size range or in excluded industries are dropped. |
| 3. Find the decision maker | Hunter.io finds an executive contact. The email domain is **checked against the company domain**. |
| 4. Research with Olostep | Olostep researches the company and the decision maker across the web and returns structured, **cited** answers. |
| 5. Score & write | Olostep scores ICP fit (1–10) and explains why. An LLM writes a subject line, an opener and a short email from those facts only. |
| 6. Deliver | Everything lands in one Google Sheet, ready for a rep to review and send. |

---

## How It Works

The project is two n8n workflows: a **main (Enrichment)** workflow that finds and qualifies leads, and a **sub-workflow (Personalization)** that the main one calls once per lead.

```mermaid
flowchart TD
    A[📝 n8n Form<br/>value proposition, ICP, employee range] --> B[🤖 LLM: build LinkedIn Jobs search URL]
    B --> C[🔎 Apify: scrape job posts + company data]
    C --> D[Remove duplicates]
    D --> E{Already in sheet?}
    E -- new only --> F[🎯 ICP Filter<br/>size range, exclude staffing/recruiters]
    F --> G[🔁 Loop over companies]
    G --> H[👤 Hunter: find executive contact]
    H --> I[✅ Build Lead<br/>verify email domain = company domain]
    I --> J[📊 Google Sheet: save lead]
    J --> K[[Personalization sub-workflow]]
    K --> G

    subgraph K2 [Personalization sub-workflow]
        P1[🌐 OLOSTEP Answers<br/>company + decision-maker research,<br/>ICP fit score, sources] --> P2[✍️ LLM: subject, opener, email<br/>facts from Olostep only]
        P2 --> P3[📊 Update the same sheet row]
    end
```

---

## How We Use Olostep

**Olostep is the research layer of the agent.** Everything that makes an email personal comes from Olostep.

For each lead, the sub-workflow calls the **Olostep Answers** resource (community node `n8n-nodes-olostep`). It sends:
- a **research task** built from the lead: company name, website, company LinkedIn page, decision-maker LinkedIn profile, your value proposition, your ICP, and the role they are hiring for;
- a **JSON schema**, so the answer comes back structured and maps straight into the workflow.

```json
{
  "what_they_sell_and_to_whom": "string",
  "recent_news_and_product_updates": "string",
  "company_linkedin_posts": "string",
  "decission_maker_linkedin_posts": "string",
  "pain_point": "string",
  "icp_fit_score": "string",
  "why_it_fits": "string"
}
```

**Why this works well for outreach:**
- **It goes beyond the homepage.** Olostep searches the open web (news, partner announcements, LinkedIn, data providers), not just the company site.
- **Every answer is cited.** Olostep returns a `sources` list, which we save next to each lead so a rep can check any claim before sending.
- **It can say "NOT Found".** The task tells Olostep not to invent facts, so missing data stays missing instead of being made up, and the email writer skips it.
- **It double-checks other tools.** Olostep is asked to confirm that the decision maker actually works at the company (see the [guardrails](#data-quality-guardrails)).
- **It replaces a whole research process with one call.** Without Olostep, the same result would need a search API, a scraper, a LinkedIn scraper, an HTML parser and an extraction prompt.

---

## Example Output

A real Olostep research result for a lead found by the agent: **KCH Transportation**, hiring a Sales Development Rep in Augusta, GA.

| Field | Olostep result (summarized) |
|---|---|
| What they sell | Tech-enabled domestic freight & logistics (truckload, LTL, intermodal, drayage, heavy haul) for 2,000+ businesses |
| Recent news | July 2026 phased rollout of Pre-Bill workflows with Navix; adoption above 90% of eligible loads |
| Company posts | Heavy Haul holiday cargo; freight rejections at twice last year's level; hiring an SDR in Augusta |
| Pain point | New SDR must research prospects and identify decision makers, which is exactly what our value proposition automates |
| Decision maker | **Flagged:** the supplied profile belongs to someone at a different company (see guardrails) |
| Sources | kchtrans.com, LinkedIn company page, LinkedIn profile, LeadIQ |

**Generated email** *(replace with an output from your own run)*:

> **Subject:** kch's new augusta sdr
>
> Hey there, saw KCH just pushed Pre-Bill with Navix past 90% of eligible loads, and now you're hiring an SDR in Augusta. Billing is automated, prospecting still isn't.
>
> We hand your reps prospects that already come with a verified decision maker, a working email and a first line based on what that person actually posted. Your SDR spends the day on replies, not research.
>
> Worth a 15-min look before the new hire starts?

---

## Data Quality Guardrails

Outreach to the wrong person is worse than no outreach. The agent has four checks:

1. **Email domain check (`Build Lead` node).** For KCH Transportation (`kchtrans.com`), Hunter returned the CEO of a different company (`fortyguard.com`). The agent spots that the domains don't match, drops the contact, and records the reason in `Rep Notes / Feedback`.
2. **Olostep cross-check.** Olostep independently reported that the LinkedIn profile *"identifies Jay Sadiq with FortyGuard, not KCH"*: two independent checks caught the same error.
3. **No hallucinated personalization.** The email writer may use only facts from Olostep's research. Fields marked `NOT Found` are ignored, and a missing first name becomes "Hey there".
4. **ICP gate.** Companies outside your employee range, or staffing and recruiting firms, are filtered out before any paid API is called.

The workflow also **never re-processes a company already in the sheet**, and a single failed lookup doesn't stop the run (`Continue on error`).

---

## Tech Stack

| Layer | Tool |
|---|---|
| Orchestration | [n8n](https://n8n.io) (self-hosted on [Railway](https://railway.com)) |
| **Web research** | **[Olostep](https://www.olostep.com) Answers API** (`n8n-nodes-olostep`) |
| Job & company data | Apify: LinkedIn Jobs Scraper |
| Contact finding | Hunter.io Domain Search |
| LLM | DeepSeek V4 Flash via OpenRouter |
| Output / CRM | Google Sheets |

---

## Repository Structure

```
.
├── workflows/
│   ├── Olostep Hackathon Enrichment.json       # Main workflow: form → leads → loop
│   └── Olostep Hackathon Personalization.json  # Sub-workflow: Olostep research → email
├── docs/
│   └── screenshots/                            # Workflow canvas, sheet output
└── README.md
```

---

## Setup & Deployment

### Prerequisites
API keys for **Olostep**, **OpenRouter**, **Apify** and **Hunter.io**, plus a Google Cloud OAuth client for Google Sheets.

### 1. Deploy n8n on Railway
1. Deploy an **n8n + Postgres** template from the Railway marketplace.
2. Use an n8n version that supports community nodes. Match the major version you developed on.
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
Create a sheet with a `leads` tab and these header columns:

```
id, companyName, companyWebsite, companyLinkedinUrl, companyEmployeesCount, industries,
title, link, location, postedAt, descriptionText, firstName, lastName, name, dmTitle,
email, emailStatus, LinkedInURL, icpFitScore, whyItFits, researchSummary, icebreaker,
emailSubject, emailBody, sources, Status, Rep Notes / Feedback
```

(The workflow also supports the extra job and address columns included in the JSON.)

### 5. Import the workflows
1. Import **`Olostep Hackathon Personalization.json`** first.
2. Import **`Olostep Hackathon Enrichment.json`**.
3. In the main workflow, open **`Call 'Olostep Hackathon (Personalization)'`** and select the imported sub-workflow (its ID changes on import).
4. Select your credentials on every node, and point both Google Sheets nodes at your sheet.
5. **Activate** both workflows.

---

## Usage

1. Open the form URL: `https://<your-app>.up.railway.app/form/<form-id>`
2. Fill in:
   - **Value proposition:** what you sell and the result it delivers.
   - **ICP:** industry, stage, location, and the buyer personas.
   - **Min / max employees:** optional, defaults to 10–200.
3. Submit. Leads appear in the sheet within a few minutes:
   `Status = researching` → `Status = ready` once the email is written.
4. Review the ICP score, the sources and the draft email, then send.

**Example input**

> **Value proposition:** We automate lead research and personalization for B2B SaaS sales teams. Every prospect arrives with a verified decision maker, a working email, and a first line based on what that person actually posted.
>
> **ICP:** B2B software/SaaS, 10–200 employees, seed to Series B, US-based, hiring for outbound sales roles. Exclude agencies and recruiters.

---

## Limitations & Roadmap

**Current limitations**
- The decision maker comes from Hunter's executive search; smaller companies may return no contact.
- LinkedIn post coverage depends on what is publicly reachable.
- Each run covers one job-title search, capped by the Apify `count` setting.

**Next steps**
- [ ] **Olostep decision-maker fallback:** when Hunter finds no one, ask Olostep for the founder or VP Sales, with sources.
- [ ] Use Olostep to scrape job boards directly, removing a dependency.
- [ ] Multiple search URLs per run (2–4 buying-signal titles).
- [ ] Push approved leads to HubSpot or Instantly, and track replies.
- [ ] Scheduled daily runs with a Slack summary of new high-fit leads.

---

## Team

| Name | Role | Links |
|---|---|---|
| NAME | Automation / n8n | [LinkedIn](LINK) |
| NAME | ... | [LinkedIn](LINK) |

---

Built with ❤️ using **[Olostep](https://www.olostep.com)** · Hackathon submission · Tag **@olostep**
