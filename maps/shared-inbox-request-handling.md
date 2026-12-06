# Shared inbox request handling: as-is and to-be

> Operations team working a shared mailbox, with an AI co-worker introduced under a human review gate. Modelled on AI co-worker delivery for a regulated client. Timings are illustrative.

**Scope:** from an email arriving in the shared inbox to a reply sent and the case updated. Out: decisions on the underlying request.

## 1. As-is

```mermaid
flowchart TD
  A([Email arrives]) --> B[Analyst reads and classifies]
  B --> C[Finds customer identifier in the email]
  C --> D{Identifier found?}
  D -- No --> E[Replies asking for details, waits]
  E --> C
  D -- Yes --> F[Looks up customer record]
  F --> G[Searches document system]
  G --> H[Picks reply template]
  H --> I[Edits reply by hand]
  I --> J[Sends reply]
  J --> K[Updates case notes]
  K --> Z([Done])
```

## 2. As-is steps

| # | Step | Owner | System | Touch | Wait | Control | Pain point |
|---|---|---|---|---|---|---|---|
| 1 | Read and classify | Analyst | Mailbox | 1 min | 2 h in queue | Full | 9 request types, judged by eye |
| 2 | Find identifier | Analyst | Mailbox | 1 min | 0 | Full | Missing or ambiguous in 1 of 7 emails |
| 3 | Ask customer for details | Analyst | Mailbox | 2 min | 1 to 2 days | Partial | Restarts the clock |
| 4 | Look up customer | Analyst | CRM | 1 min | 0 | Full | Separate login |
| 5 | Search documents | Analyst | Document system | 1 min | 0 | Full | Search by exact identifier only |
| 6 | Pick template | Analyst | Shared drive | 0.5 min | 0 | Full | 11 templates, similar names |
| 7 | Edit and send | Analyst | Mailbox | 1 min | 0 | Full | Manual merge of fields |
| 8 | Update case | Analyst | Case manager | 0.5 min | 0 | Full | Often skipped under load |

Standard path: 6 min touch, 4 systems.

## 3. To-be, stage 1

```mermaid
flowchart TD
  A([Email arrives]) --> B[AI classifies with confidence and reasoning]
  B --> C{Confidence 0.80 or higher and identifier valid?}
  C -- No --> M[Manual queue, reason shown]
  M --> N[Analyst handles as today]
  C -- Yes --> D[AI retrieves record and documents, read only]
  D --> E[AI drafts reply from template and record]
  E --> F{Analyst review}
  F -- Approve --> G[Analyst sends]
  F -- Edit --> G
  F -- Reject --> N
  G --> H[Case updated automatically]
  N --> H
  H --> Z([Done])
```

The review diamond is the human gate. In stage 1 it applies to 100% of drafts.

## 4. Delta

| # | Change | Type | Fixes step | Effort | Expected gain |
|---|---|---|---|---|---|
| 1 | AI classification with confidence threshold | Assist | 1 | M | Queue wait falls. Analyst no longer triages |
| 2 | Identifier extraction with pattern check | Assist | 2 | M | Fewer wrong-customer risks |
| 3 | Read-only retrieval from CRM and documents | Integrate | 4, 5 | L | 2 logins removed |
| 4 | Draft from the correct template and record fields | Assist | 6, 7 | M | Edit, not write |
| 5 | Automatic case update | Automate | 8 | S | Case notes complete on 100% |
| 6 | Manual queue with reason | Simplify | 3 | S | Analyst sees why the AI stopped |

## 5. What does not change

| Item | Reason |
|---|---|
| A person sends every reply | Regulated process. Trust is earned with evidence |
| The AI never decides the request | It prepares. It does not approve, reject or contact customers on its own |
| Email content is treated as untrusted | Indirect prompt injection is the primary risk |

## 6. Measures

| Measure | Before | Stage 1 target | Source |
|---|---|---|---|
| Analyst touch time per email | 6 min | 2 min on accepted drafts | Time study |
| Drafts accepted with no or light edits | n/a | 70% by week 4 | Review log |
| Classification accuracy | n/a | 92%, no class under 85% | Golden set |
| Case notes complete | 80% | 100% | Case manager |
| Replies sent without human review | 0 | 0 | Audit log |
