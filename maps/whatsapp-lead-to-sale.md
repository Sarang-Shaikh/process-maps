# WhatsApp lead to sale: as-is and to-be

> Directory website where an inquiry opens a WhatsApp thread and a lead moves from cold to warm to sold. Modelled on Companies in UAE. Timings and rates are illustrative.

**Scope:** from a visitor landing on a company page to a sale agreed. Out: delivery of the service.

## 1. As-is

```mermaid
flowchart LR
  A([Visitor on company page]) --> B[Clicks inquire]
  B --> C[WhatsApp thread opens]
  C --> D[Owner replies when free]
  D --> E{Need clear?}
  E -- No --> F[Back and forth in chat]
  F --> E
  E -- Yes --> G[Owner remembers to follow up]
  G --> H{Agrees?}
  H -- Yes --> Z([Sold])
  H -- No reply --> I([Thread goes quiet])
```

## 2. As-is steps

| # | Step | Owner | System | Touch | Wait | Control | Pain point |
|---|---|---|---|---|---|---|---|
| 1 | Click inquire | Visitor | Website | 0.5 min | 0 | Full | Click is not tracked. Source page unknown |
| 2 | First reply | Owner | WhatsApp | 2 min | 3 h | Full | Speed depends on who is free |
| 3 | Qualify | Owner | WhatsApp | 6 min | 1 day | Full | Same 4 questions typed every time |
| 4 | Follow up | Owner | Memory | 2 min | 3 days | Full | No reminder. Warm leads are forgotten |
| 5 | Close | Owner | WhatsApp | 5 min | 2 days | Partial | No record of why leads are lost |

No stage is recorded anywhere, so no conversion rate can be calculated.

## 3. To-be

```mermaid
flowchart LR
  A([Visitor on company page]) --> B[Clicks inquire, event tracked with page and source]
  B --> C[WhatsApp thread opens with prefilled context]
  C --> D[Lead created as New in tracker]
  D --> E[Auto-acknowledgement with 4 qualifying questions]
  E --> F{Answers received?}
  F -- No, 24 h --> G[1 reminder template] --> F
  F -- Yes --> H[Stage: Warm, owner notified]
  H --> I[Owner replies, follow-up task set for 2 days]
  I --> J{Outcome}
  J -- Agreed --> Z([Sold, stage recorded])
  J -- Declined or 30 days silent --> L([Lost, reason recorded])
```

## 4. Delta

| # | Change | Type | Fixes step | Effort | Expected gain |
|---|---|---|---|---|---|
| 1 | Track the inquire click with page and source | Integrate | 1 | S | Inquiry rate per page becomes visible |
| 2 | Create a lead record on every inquiry | Automate | All | M | Stages exist, so rates exist |
| 3 | Instant acknowledgement with qualifying questions | Automate | 2, 3 | M | First reply from 3 h to under 1 min |
| 4 | Follow-up task when a lead turns Warm | Automate | 4 | S | No forgotten warm leads |
| 5 | Lost reason required | Simplify | 5 | S | Learn why deals fail |

## 5. Stage definitions

| Stage | Enter when | Exit when |
|---|---|---|
| New | Inquiry click opens a thread | Acknowledgement sent |
| Cold | Acknowledged, questions unanswered | Need confirmed |
| Warm | Need confirmed | Offer accepted or declined |
| Sold | Sale agreed | Terminal |
| Lost | Declined, or silent 30 days | Terminal, can reopen |

## 6. Measures

| Measure | Before | Target | Source |
|---|---|---|---|
| Time to first reply | 3 h | Under 1 min | Tracker timestamps |
| Inquiry rate, inquiries / visits | Not measurable | Baseline, then +20% | Web analytics |
| Warm rate, warm / inquiries | Not measurable | 40% | Tracker |
| Close rate, sold / warm | Not measurable | 25% | Tracker |
| Leads with a recorded outcome | 0% | 100% | Tracker |

Build notes are in the [lead pipeline blueprint](https://github.com/Sarang-Shaikh/ba-systems-toolkit/blob/main/automation/zapier-and-airtable-lead-pipeline.md).
