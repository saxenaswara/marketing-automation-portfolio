# Intelligent Lead Scoring & Prioritisation System

**Multi-factor B2B lead scoring with tiered sales routing · Built in Make · Google Forms → Google Sheets (scoring engine) → Gmail**

> Each inbound software-development enquiry is scored out of 100 on five buying signals, sorted into Hot, Warm or Cold, and sent to Sales with a specific next action for that tier. On 22 test leads, it cut the number sent to Sales for immediate follow-up from **14 to 5**, compared with my earlier rule based only on company size.

[▶ View the live scenario in Make](https://eu1.make.com/public/shared-scenario/GdYhwX15ESO/intelligent-lead-scoring-and-prioritisat) · [Blueprint file](./lead-scoring.blueprint.json)

---

## The problem

My [first lead-qualification flow](../01-lead-qualification-automation/) used one rule: **50 or more employees means high priority.** Testing it exposed the flaw. A freelancer with a personal Gmail address who typed "100 employees" was sent to Sales as a hot prospect. So was a talent-acquisition manager at a large company with no software project.

Company size tells you whether a lead *could* buy. It doesn't tell you whether they're *ready to* buy.

**The GTM question I designed for:** *Which signals predict that an inbound lead is ready for a sales conversation now, and how do I make Sales act differently on each tier?*

## The solution at a glance

```mermaid
flowchart LR
    A[Google Form<br/>11 questions] --> B[(Google Sheet<br/>Scoring engine<br/>cols M–S)]
    B -->|Watch Rows| C{Router}
    C -->|Score ≥ 80| D[Gmail · HOT LEAD ALERT<br/>→ Discovery call]
    C -->|50–79| E[Gmail · WARM LEAD<br/>→ Nurture with case studies]
    C -->|Score < 50| F[Gmail · COLD LEAD<br/>→ Long-term nurture]
```

---

## Step 1: Designing the form to capture buying signals

I kept the seven firmographic fields from v1 and added **four required, multiple-choice qualification questions**, one for each buying signal. They're multiple choice on purpose: fixed answers can be scored reliably, and free text can't.

| Signal | Question | Answer options (strongest → weakest) |
|---|---|---|
| **Need** | What software development requirement does your company currently have? | Defined project · Need it, scope not finalised · Exploring options / researching vendors · No requirement |
| **Timing** | When are you planning to initiate this project? | 0–3 months · 3–6 months · 6–12 months · 12+ months · Haven't decided yet |
| **Budget** | Has a budget been allocated for this project? | Approved and allocated · Being evaluated or approved · Not defined yet · No budget available |
| **Authority** | What best describes your involvement in this project? | Final decision-maker · Part of the decision-making team · Researching and recommending vendors · Gathering information for someone else |

Firmographics captured: Full Name · Work Email · Company Name · Company Website (optional) · Job Designation · Industry (IT & Software, Healthcare, Finance, Retail & E-commerce, Manufacturing, Other) · Number of Employees.

## Step 2: The scoring model (100 points, five signals)

| Signal | Max | Scoring | Why this weight |
|---|:-:|---|---|
| **Need** (Project Requirement) | **25** | Defined project **25** · Scope not finalised **15** · Exploring **5** · None **0** | The heaviest weight. With no real project, nothing else matters: a big budget and a CEO can't create a need. |
| **Timing** | 20 | 0–3 mo **20** · 3–6 mo **15** · 6–12 mo **8** · 12+ mo / undecided **0** | Urgency decides *when* Sales should spend time. Points drop sharply after 6 months, because those leads belong in nurture, not the pipeline. |
| **Budget** | 20 | Approved **20** · Being evaluated **12** · Not defined **4** · None **0** | Separates interest from purchasing power. "Being evaluated" still earns most of the points, since it signals an active buying process. |
| **Company size** (Fit) | 20 | 1,000+ **20** · 200–999 **15** · 50–199 **10** · <50 **0** | Shows deal size and fit with the ideal customer profile. It's no longer the only signal, and it's capped at 20 so a large company can't qualify on size alone. |
| **Authority** | 15 | Final decision-maker **15** · Decision-making team **8** · Researching / recommending **3** · Gathering info **0** | The lightest weight. In B2B buying committees, the person who fills in the form is often an influencer. Low authority alone shouldn't disqualify a lead who brings a funded, urgent project. |

**Tiers:** **Hot ≥ 80** · **Warm 50–79** · **Cold < 50**

A lead can reach Hot only by scoring well on **need and timing together**. Even with full marks on size, budget and authority, a lead with no defined project and no near-term start can't pass 80.

## Step 3: The sheet as a scoring engine

All the scoring runs inside the form-response sheet (columns M–S), using one array formula per column:

```text
M  Company Size Score   =IF(A2:A="","", IF(H>=1000,20, IF(H>=200,15, IF(H>=50,10,0))))
N  Decision Authority   =ARRAYFORMULA(… REGEXMATCH(L, "final decision-maker") → 15, "decision-making team" → 8, "researching and recommending" → 3, else 0)
O  Project Requirement  =ARRAYFORMULA(… REGEXMATCH(I, "defined software development project") → 25, "need software development" → 15, "exploring options" → 5, else 0)
P  Timeline Score       =ARRAYFORMULA(… REGEXMATCH(J, "0.?3 months") → 20, "3.?6 months" → 15, "6.?12 months" → 8, else 0)
Q  Budget Score         =ARRAYFORMULA(… REGEXMATCH(K, "approved and allocated") → 20, "evaluated or approved" → 12, "hasn't been defined" → 4, else 0)
R  Total Lead Score     =M+N+O+P+Q
S  Lead Category        =IF(R>=80,"Hot", IF(R>=50,"Warm","Cold"))
```

**Choices behind the formulas:**
- **One `ARRAYFORMULA` per column**, so every new form response is scored the instant it lands, with no dragging formulas down and no missed rows.
- **`IF(A="","")` blank guard**, so empty rows stay empty instead of showing a score of 0.
- **`REGEXMATCH` on keywords, not exact text.** If I reword an answer in the form, the score doesn't break as long as the keyword survives. `0.?3 months` matches both "0–3" (en dash) and "0-3" (hyphen).
- **Unmatched answers fall through to 0**, so "We haven't decided yet" and any unexpected answer score safely instead of throwing an error.
- **Scoring is kept out of Make on purpose.** Weights change whenever the ICP or Sales feedback changes; routing rarely does. Marketing can re-weight a factor in the sheet without touching the automation, and every score can be checked row by row.

## Step 4: The Make scenario that routes the leads

### Google Sheets › Watch Rows (trigger)
- Watches `Form responses 1` with header range **`A1:S1`**, so Make reads the raw answers and the computed scores in one pass.
- **Batch limit of 10 rows per run** keeps operation usage predictable.
- **Formatted values** reach Make as a person would read them, so they drop cleanly into emails.

### Router: three tiers, no gaps, no overlap
| Route | Filter | Condition on `Total Lead Score` (R) |
|---|---|---|
| 1 | Hot Leads – Score 80+ | `≥ 80` |
| 2 | Warm Leads – Score 50–79 | `≥ 50` **AND** `< 80` |
| 3 | Cold Leads – Fallback | `< 50` |

The three ranges cover 0–100 with no overlap, so each lead fires **exactly one** email.

### Gmail › Send an Email (one per tier)
| Tier | Subject | Recommended action in the email |
|---|---|---|
| 🔥 Hot | `HOT LEAD ALERT – {Company}` | Prioritise for sales outreach and start a discovery conversation |
| 🌤 Warm | `WARM LEAD – {Company}` | Add to the nurture pipeline, share case studies and technical resources, follow up on requirements and purchasing timeline |
| ❄ Cold | `COLD LEAD – {Company}` | Add to the long-term nurture list, send educational content periodically, watch for changes in buying intent, and don't push for an immediate sale |

Every email follows the same HTML layout: **Lead Details** (name, email, company, website, designation, industry, employee count), then **Qualification Details** (total score, category, and the four raw answers on need, timeline, budget and authority), then the **Recommended Action**.

**Why the raw answers sit next to the score:** a number alone is a black box. When a rep sees *"88: defined project, starting in 0–3 months, budget approved, but they're researching for someone else,"* they know to ask for the decision-maker on the first call.

---

## Results: 22 test leads

| Tier | Leads | Share |
|---|:-:|:-:|
| 🔥 Hot | 5 | 23% |
| 🌤 Warm | 2 | 9% |
| ❄ Cold | 15 | 68% |

**Compared with the v1 company-size rule on the same 22 leads:**

| | v1 (≥ 50 employees) | v2 (score ≥ 80) |
|---|:-:|:-:|
| Leads sent to Sales as top priority | **14** | **5** |
| Large-company leads with no near-term project | sent to Sales | routed to nurture (7 Cold, 2 Warm) |

**What the data showed:**
- **Every Hot lead had a defined project starting within 3 months.** Need and timing work as the real gatekeepers, as the weights intended.
- **Size no longer overrides intent.** A VP at a 10,000-person consulting firm who was still researching vendors with no budget scored **45 (Cold)**. v1 would have sent that lead to Sales.
- **Authority alone doesn't qualify a lead.** A founder and final decision-maker at a 7-person company with no defined project scored **32 (Cold)**.
- **Low authority doesn't block a strong deal.** A senior VP researching on someone else's behalf, but with an approved budget and a 0–3 month project at a 15,000-person firm, scored **88 (Hot)**. That's the "find the decision-maker" case the email is built for.

---

## Mapping reference

| Sheet column | Field | In email | Drives routing |
|---|---|:-:|:-:|
| B–H | Name, Email, Company, Website, Designation, Industry, Employees | ✓ | |
| D | Company Name | ✓ + subject line | |
| H | Number of Employees | ✓ | via Size Score |
| I · J · K · L | Need · Timing · Budget · Authority answers | ✓ | via sub-scores |
| M–Q | Five sub-scores | | via total |
| **R** | **Total Lead Score** | ✓ | **✓ (router filters)** |
| S | Lead Category | ✓ | |

---

## What this shows about how I work

- **Turning a sales framework into a working system:** BANT plus ICP fit, made concrete as multiple-choice questions, weighted scores and routing thresholds.
- **Defending each weight:** every point value has a reason, and the test data backs up the design (need and timing gate Hot; size and authority can't qualify a lead alone).
- **Building for change:** the scoring tolerates reworded answers (keyword regex), scores new rows automatically (array formulas) and lives where marketing can tune it.
- **Iterating from evidence:** v2 exists because v1's test data showed it was sending the wrong leads to Sales.

## Try it yourself

1. Download [`lead-scoring.blueprint.json`](./lead-scoring.blueprint.json).
2. In Make: **Create a new scenario → ⋯ → Import Blueprint**.
3. Reconnect Google Sheets and Gmail, and point the trigger at a response sheet with columns A–L from the form plus the M–S formulas above. Replace the placeholder recipient `sales-team@example.com` with your sales inbox.

**Stack:** Make · Google Forms · Google Sheets (ARRAYFORMULA + REGEXMATCH scoring) · Gmail
