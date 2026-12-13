# AI Inventory — a one-person AI operation

**Version:** 1.0 · **Date:** 2026-12-13 · **Review cadence:** weekly

This is the AI inventory of a real operation: several small ventures (a travel-tech SaaS, an eSIM reseller, a travel agency partner network and internal tools) run by one operator plus AI agents.
Product names, workflow IDs, spend figures and internal paths are removed. The structure, the risks and the findings are real.

---

## 1. Scope of the AI management system

The scope sets the boundary: what this inventory governs and what stays out.

**In scope**
- Every venture and internal tool that uses AI — in production, in test, or built and switched off.
- Six types of use:
  1. **Model calls inside automation workflows** (DeepSeek, Perplexity).
  2. **Role agents and skills** in a coding-agent harness (Claude Code).
  3. **Scheduled AI tasks** (daily, weekly and monthly routines).
  4. **Apps that call a model** (an internal cockpit, a public simulator).
  5. **AI that generates public content or talks to customers.**
  6. **AI operating a browser, or a tool surface exposed to an external agent (MCP).**

**Out of scope**
- The operator's employer. Nothing from it enters this repository.
- Casual personal chat use with no saved output.
- Automation with no model call (scrapers, price monitors, forms, code hooks).

**Entry rule**
- A new AI use gets its row in the **same commit** that creates it.
- A weekly audit checks for AI uses without a row.

**Status:** 🟢 live · 🟡 test or partial use · ⚪ built and off, or planned.

---

## 2. Inventory

### 2.1 Model calls in automation workflows

| # | Use | Provider / model | Purpose | Data touched | Controls | Status |
|---|---|---|---|---|---|---|
| 1 | B2B lead generation | Perplexity (reasoning model) | Find and enrich target companies | Public company data + business contact (personal data) | Failure alert; cost measured weekly | 🟢 |
| 2 | B2B outreach drafting | DeepSeek | Write a 4-touch email sequence | Lead company and contact | Opt-out and company ID in signature; automated send; weekly sample review being introduced | 🟢 |
| 3 | Reply classification | DeepSeek | Classify the lead's reply | Inbound email text (personal data) | Stops the sequence on opt-out or bounce | 🟢 |
| 4 | On-demand outreach from the cockpit | DeepSeek | Draft touches for 1 lead | Lead company and contact | Once per lead, 3 per day max, no send step | 🟢 |
| 5 | Monthly KPI report | DeepSeek | Summarize SaaS usage metrics | Aggregated usage metrics | **No failure alert wired** | 🟢 |
| 6 | Purchase-intent simulator (public) | Perplexity + DeepSeek | Simulate buyer personas for a visitor's site | Visitor URL, email and phone (personal data) | Access control on the endpoint; no execution history kept; scheduled data deletion | 🟡 |
| 7 | SEO and short-video drafts | Perplexity + DeepSeek | Draft destination articles and reel briefs | Public data | Human review intended, **not logged** | ⚪ |
| 8 | Partner prospecting (4 workflows) | Perplexity + DeepSeek | Find partners and draft outreach | Business contact data | Legitimate-interest assessment written; security review pending | ⚪ |
| 9 | Agency prospecting (5 workflows) | Perplexity + DeepSeek | Find travel agencies and draft outreach | Business contact data | Gated by a business milestone | ⚪ |
| 10 | Image/video generation and social publishing | Replicate + Pictory | Generate and post creatives | Public data | No owner, no spec; credential-handling gap found in review | ⚪ |

### 2.2 Coding-agent harness (Claude)

| # | Use | Provider | Purpose | Data touched | Controls | Status |
|---|---|---|---|---|---|---|
| 11 | 9 role agents | Anthropic (Claude Code) | Spec, architecture, security, governance, cost, growth, sales, devil's advocate | Whole repository, including lead lists | Code hooks block secrets, real-money actions and sensitive data; the human decides | 🟢 |
| 12 | Domain skills | Anthropic (Claude Code) | Domain knowledge per venture | Same | Versioned source + mirror check | 🟢 |
| 13 | 16 scheduled tasks | Anthropic (Claude Code) | Daily, weekly and monthly routines; web research | Status files, public web | Write only to status files | 🟢 |
| 14 | Internal cockpit "Ask Claude" and chat | Anthropic (CLI) | Run governance from one screen | Specs, status files, B2B leads | Command allowlist, pre-execution guard, per-job and daily cost caps, local-only access, 30-day retention | 🟢 |
| 15 | Browser capture of a messaging group | Anthropic (browser agent) | Read promo posts | Third-party personal data | Read-only; **suspended** | ⚪ |
| 16 | MCP server for a payments prototype | Tool surface, no model call | Expose a small tool set to an agent | Simulated data | Prototype, not connected | 🟡 |

### 2.3 Planned or draft

| # | Use | Provider | Purpose | Data touched | Gate before go-live | Status |
|---|---|---|---|---|---|---|
| 17 | WhatsApp customer assistant | Chatbot platform AI block (model TBC) | Answer inbound customers | Customer conversation (personal data) | Spec; opt-in and privacy review; human handoff | ⚪ |
| 18 | AI video channel (TTS + script) | TBD | Automated data videos | Public aggregated data | Numeric gate per phase | ⚪ |
| 19 | Vision model to read promo images | TBD | Extract price and dates | Public images | Cost review | ⚪ |
| 20 | LLM categorization of card statements | DeepSeek (estimate) | Categorize transactions | Personal financial data | Not approved — regex is enough | ⚪ |

---

## 3. AI providers (sub-processors)

| Provider | Uses | Data processing terms reviewed |
|---|---|---|
| Anthropic | 11–15 | Pending |
| DeepSeek | 2–9 | Pending |
| Perplexity | 1, 6–9 | Pending |
| Chatbot platform | 17 | Pending |
| Replicate / Pictory | 10 | Pending |

---

## 4. Findings from the first review

1. **AI writes and sends with no per-message review** (#2). The only controls are the prompt and the opt-out. Next step: sample 5 messages a week.
2. **A monthly AI workflow has no failure alert** (#5). One failure went unnoticed for a day and the model was paid twice.
3. **Provider data processing terms are not yet reviewed.** Action: review terms per provider and keep personal data out of the coding agent's working set where possible.
4. **International transfer.** All providers process data outside Brazil (LGPD art. 33). A transfer assessment is planned, starting with the providers that receive personal data.
5. **Public simulator (#6):** the legal basis and data-minimisation case for collecting visitor contact data are not yet documented. Action: document the basis, or drop the phone field, before wider release.
6. **Browser capture (#15)** was designed to read third-party posts that may contain personal data. It is suspended and will not be re-enabled before a privacy and security review.
7. **Provider data retention not mapped.**
8. **The cockpit's model is not pinned** (#14). It follows the CLI default and can change silently.
9. **Cost register drift:** two workflows were listed as model users but have no model call.
10. **Duplicated workflow sources** in two folders. One source of truth is needed.

---

## 5. How this is maintained

- New AI use → new row in the same commit.
- Weekly: check rows not confirmed in 30 days and switched-off rows that started running again.
- This public copy is refreshed when the private inventory changes materially.
