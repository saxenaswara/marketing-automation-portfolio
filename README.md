# Marketing Automation Portfolio

**Swara Saxena** · Product Marketing & GTM

Inbound lead workflows that turn a form submission into a routed, prioritised sales action, built with **Make, Google Forms, Google Sheets and Gmail**. Each project explains what the workflow does, what every module does and how it's mapped, and the GTM reasoning behind each design choice.

| # | Project | What it does | Highlights |
|---|---|---|---|
| 01 | [**Lead Qualification Automation**](./01-lead-qualification-automation/) | Routes every demo request by company size: 50+ employees triggers an instant sales alert, and smaller companies go to a nurture list | Real-time routing · Non-overlapping router filters · Speed-to-lead design |
| 02 | [**Intelligent Lead Scoring & Prioritisation**](./02-intelligent-lead-scoring/) | Scores each lead out of 100 on Need, Timing, Budget, Company Size and Authority, then sends Hot, Warm or Cold alerts with a tailored sales action | BANT-based scoring model · Sheet-formula scoring engine · Cut leads sent to Sales from 14 to 5 on 22 test leads |

## How the two connect

Project 02 grew out of project 01. Testing the company-size rule showed that it sent leads with no budget, no project or no buying role to Sales. The scoring system replaces that single rule with five weighted buying signals.

## In each project folder

- **README:** the problem, the solution, a module-by-module breakdown, the mapping reference and results
- **`.blueprint.json`:** the Make scenario, ready to import (**Create a new scenario → ⋯ → Import Blueprint**), with connections and private IDs removed

**Stack:** Make · Google Forms · Google Sheets (ARRAYFORMULA, REGEXMATCH) · Gmail
