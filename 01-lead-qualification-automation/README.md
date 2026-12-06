# Lead Qualification Automation (v1)

**Inbound lead routing by company size · Built in Make · Google Forms → Google Sheets → Gmail**

> A first-response automation that reads every demo request the moment it's submitted, decides whether it needs Sales now or nurturing later, and sends it to the right place. No one has to triage the response sheet by hand.

[▶ View the live scenario in Make](https://eu1.make.com/public/shared-scenario/kY47zYMqIGL/lead-qualification-automation) · [Blueprint file](./lead-qualification.blueprint.json) · **Next version:** [Intelligent Lead Scoring](../02-intelligent-lead-scoring/)

---

## The problem

Demo-request forms collect leads around the clock, but the responses land in a spreadsheet that someone has to open, read, and act on. In B2B services, a lead that waits days for a reply is often already talking to a competitor. Small prospects, meanwhile, take up the same SDR time as enterprise buyers.

**The GTM question I designed for:** *What is the simplest signal that separates "call this lead today" from "keep this lead warm", and how do I act on it the moment the form is submitted?*

## The solution at a glance

```mermaid
flowchart LR
    A[Google Form<br/>7-field demo request] --> B[(Google Sheet<br/>Form responses 1)]
    B -->|Watch Rows| C{Router}
    C -->|Employees ≥ 50| D[Gmail<br/>High-priority alert to Sales]
    C -->|Employees < 50| E[(Google Sheet<br/>Nurture List · Priority = Normal)]
```

The qualification rule is company size. **50 or more employees** counts as sales-ready and triggers an instant alert. **Fewer than 50** goes to a nurture list.

---

## The form

Seven fields, kept short to protect the conversion rate:

| Field | Type | Required | Why it's there |
|---|---|:-:|---|
| Full Name | Short text | ✓ | Personalising the outreach |
| Work Email | Short text | ✓ | Contact details, and a domain that hints at the company |
| Company Name | Short text | ✓ | Account identification, and the email subject line |
| Company Website | Short text | | Quick research before the call (optional to reduce friction) |
| Job Designation | Short text | ✓ | Seniority context for the rep |
| Industry | Dropdown: IT & Software, Healthcare, Finance, Retail & E-commerce, Manufacturing, Other | ✓ | Segmentation for nurture content |
| Number of Employees | Short text | ✓ | **The routing signal** |

---

## How each module works and why it's there

### 1. Google Sheets › Watch Rows (trigger)
| Setting | Value | Why |
|---|---|---|
| Source | `Form responses 1` | Google Forms writes here natively, so no separate form connector is needed |
| Header range | `A1:H1`, headers on | Fields are mapped by column name instead of guessed positions |
| Batch limit | 10 rows per run | Caps operations per cycle, so a spike in submissions can't burn through the Make plan |
| Value rendering | Formatted values and strings | Make receives what a human sees in the sheet, which keeps the email readable |

### 2. Router (decision layer)
Splits each lead into two **mutually exclusive** paths. The filters are complementary (`≥ 50` and `< 50`), so every lead goes exactly one way. None are dropped and none are double-counted.

### 3a. Route 1: "High Priority – 50+ Employees" › Gmail › Send an Email
- **Filter:** `Number of Employees` *(number)* `greater than or equal to` `50`
- **Subject:** `New High Priority Lead – {Company Name}`, so Sales can triage from the inbox without opening the email.
- **Body:** every captured field, tagged `Priority: High`, with a clear next step: *review and consider initiating outreach.*
- **Why email:** speed-to-lead. An inbox is the shortest path to action and needs no extra tooling.

### 3b. Route 2: "Normal Priority – Below 50 Employees" › Google Sheets › Add a Row
- **Filter:** `Number of Employees` *(number)* `less than` `50`
- **Destination:** the `Nurture List` tab in the same spreadsheet
- **Mapping:** columns A–H are passed through one-to-one (Timestamp goes to *Date Added*). Column I, *Lead Priority*, is set to the static value **`Normal`**, so the list is labelled at the moment of insert.
- **Why a sheet:** it gives marketing a clean, segmented audience for nurture campaigns, separate from the raw response log.

---

## Mapping reference

| Form field | Column | In email (Route 1) | Nurture List (Route 2) | Used in filter |
|---|---|:-:|:-:|:-:|
| Timestamp | A | | ✓ (Date Added) | |
| Full Name | B | ✓ | ✓ | |
| Work Email | C | ✓ | ✓ | |
| Company Name | D | ✓ (+ subject) | ✓ | |
| Company Website | E | ✓ | ✓ | |
| Job Designation | F | ✓ | ✓ | |
| Industry | G | ✓ | ✓ | |
| Number of Employees | H | ✓ | ✓ | ✓ |
| *Lead Priority (static)* | I | "High" in body | `Normal` | |

---

## Results: 10 test leads

| Route | Leads |
|---|:-:|
| High priority → Sales alert | 7 |
| Normal → Nurture List | 3 |

**What the test revealed:** the routing worked exactly as built, but the *rule* had a blind spot. Among the leads flagged High priority were:
- a **freelancer with a personal Gmail address** whose company was "NA" and who entered 100 employees
- a **talent-acquisition manager** at a 1,000-person company, someone with no software-buying role

Employee count can show whether a company *could* buy. It can't show whether the person *intends* to buy, has the budget, or has the authority. That finding led directly to v2.

## What this shows about how I work

- **Designing from the GTM motion first:** the automation encodes a segmentation rule (company size as a proxy for deal size) that a sales leader can follow and question.
- **Clean data contracts:** headers-on mapping and a fixed column structure keep the flow easy to read and maintain.
- **Exhaustive, non-overlapping routing:** complementary filters mean no lead is lost or duplicated.
- **Testing the logic, not just the plumbing:** I checked *who* got routed where, not only whether the modules ran, and that check exposed the gap v2 fixes.

## What v2 changed

[**Intelligent Lead Scoring & Prioritisation**](../02-intelligent-lead-scoring/) replaces the single rule with a 100-point score across **Need, Timing, Budget, Company Size and Authority**, plus three tiers (Hot, Warm, Cold) with a tailored sales action for each. On 22 test leads, it sent 5 to Sales as Hot where this rule would have sent 14.

**Other improvements I'd make to this flow:**
1. **Log hot leads too.** Route 1 sends an email but writes no record. A `Sales Queue` tab or a CRM entry gives a single source of truth and makes conversion reporting possible.
2. **Add number validation** to *Number of Employees*, so a typed range like "50–200" can't break the numeric filter.
3. **Add an error handler** on the Gmail module, so a failed send retries or lands in a fallback log.

## Try it yourself

1. Download [`lead-qualification.blueprint.json`](./lead-qualification.blueprint.json).
2. In Make: **Create a new scenario → ⋯ → Import Blueprint**.
3. Reconnect Google Sheets and Gmail, point the trigger at a sheet with the seven form columns, and add a `Nurture List` tab. Replace the placeholder recipient `sales-team@example.com` with your sales inbox.

**Stack:** Make · Google Forms · Google Sheets · Gmail
