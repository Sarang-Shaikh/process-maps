# Order status enquiry: as-is and to-be

> Retail, made-to-order and stocked items. Modelled on a unified order-visibility programme. Timings are illustrative.

**Scope:** from the customer wanting to know where an order is, to the customer having an answer. Out: changing or cancelling the order.

## 1. As-is

```mermaid
flowchart TD
  subgraph Customer
    A([Wants order status]) --> B{SMS link still valid?}
    B -- No, expired after 24 h --> C[Calls contact centre]
    B -- Yes --> D[Opens tracking page]
    D --> E{Shows useful status?}
    E -- No --> C
    E -- Yes --> Z([Has answer])
  end
  subgraph Agent
    C --> F[Looks up order system]
    F --> G[Checks warehouse system]
    G --> H[Checks carrier portal]
    H --> I{Made to order?}
    I -- Yes --> J[Emails supply team, waits]
    I -- No --> K[Gives status]
    J --> K
    K --> Z
  end
```

## 2. As-is steps

| # | Step | Owner | System | Touch | Wait | Control | Pain point |
|---|---|---|---|---|---|---|---|
| 1 | Open tracking link | Customer | SMS, web | 1 min | 0 | Full | Link expires after 24 hours |
| 2 | Read status | Customer | Tracking page | 1 min | 0 | Full | Generic status for long lead-time items |
| 3 | Call and queue | Customer | Phone | 2 min | 9 min | Partial | Queue peaks on Mondays |
| 4 | Look up order | Agent | Order system | 2 min | 0 | Full | Store and web accounts not linked |
| 5 | Check warehouse | Agent | Warehouse system | 2 min | 0 | Full | Holds not visible to agents |
| 6 | Check carrier | Agent | Carrier portal | 2 min | 0 | None | Separate login per carrier |
| 7 | Ask supply team | Agent | Email | 3 min | 1 day | Partial | Milestones kept in spreadsheets |
| 8 | Give status | Agent | Phone | 2 min | 0 | Full | Often no firm date to give |

Agent path on a made-to-order enquiry: 11 min touch across 4 systems, plus 1 day of waiting on the supply team.

## 3. To-be

```mermaid
flowchart TD
  subgraph System
    S1[Order events from all systems] --> S2[Unified order status service]
    S2 --> S3{Date moved 2+ days or 14 days silent?}
    S3 -- Yes --> S4[Proactive update to customer]
  end
  subgraph Customer
    A([Wants order status]) --> B[Opens order page, link does not expire]
    B --> C{Answered?}
    C -- Yes --> Z([Has answer])
    C -- No --> D[Requests agent]
  end
  subgraph Agent
    D --> E[Opens case with order and history attached]
    E --> F[Single order view: status, holds, milestones]
    F --> Z
  end
  S2 -.-> B
  S2 -.-> F
```

## 4. Delta

| # | Change | Type | Fixes step | Effort | Expected gain |
|---|---|---|---|---|---|
| 1 | Tracking link that does not expire | Simplify | 1 | S | Removes a whole reason to call |
| 2 | 1 normalised status across systems | Integrate | 2, 4, 5, 6 | L | Agent lookup from 4 systems to 1 |
| 3 | Manufacturing and shipping milestones on the order page | Integrate | 2, 7 | L | Removes the 1-day wait |
| 4 | Proactive update when the date moves or after 14 silent days | Automate | 2, 3 | M | Fewer inbound contacts |
| 5 | Holds visible to agent and customer | Integrate | 5 | M | No more unexplained delays |
| 6 | Case opens with order and history attached | Assist | 4 | S | 2 min saved per call |

## 5. Measures

| Measure | Before | Target | Source |
|---|---|---|---|
| Order status contacts per 100 orders | 40 | 28 | Contact centre reporting |
| Systems an agent opens per enquiry | 4 | 1 | Observation |
| Agent handling time | 11 min | 4 min | Telephony |
| Long lead-time orders with an update every 14 days | 0% | 100% | Order service logs |

A 30% reduction takes 40 contacts per 100 orders to 28.
