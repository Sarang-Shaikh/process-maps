# Change request through a development vendor: as-is and to-be

> A client that depends on 1 external vendor for its digital estate, before and after a vendor exit. Modelled on a systems modernisation programme. Timings are illustrative.

**Scope:** from a business need raised to the change live in production. Out: budget approval.

## 1. As-is

```mermaid
flowchart TD
  subgraph Client
    A([Business need]) --> B[Sponsor describes need by email]
    G{Estimate acceptable?} -- No --> B
    G -- Yes --> H[Approve]
    L[Business checks in production]
  end
  subgraph Vendor
    B --> C[Vendor interprets and scopes]
    C --> D[Estimate returned]
    D --> G
    H --> I[Build]
    I --> J[Vendor tests]
    J --> K[Vendor deploys with its own keys and pipeline]
    K --> L
  end
  L --> Z([Live])
```

## 2. As-is steps

| # | Step | Owner | Touch | Wait | Control | Pain point |
|---|---|---|---|---|---|---|
| 1 | Describe need | Sponsor | 30 min | 0 | Full | No written requirement. Email thread is the spec |
| 2 | Scope and estimate | Vendor | 4 h | 5 days | None | Estimate cannot be checked. Only the vendor knows the code |
| 3 | Negotiate | Sponsor | 1 h | 3 days | Partial | Hours cut usually come out of testing |
| 4 | Build | Vendor | Per estimate | 10 days | None | No visibility until done |
| 5 | Test | Vendor | Per estimate | 2 days | None | Client has no test plan of its own |
| 6 | Deploy | Vendor | 1 h | 2 days | None | Signing keys, images and registries held by the vendor |
| 7 | Check in production | Business | 30 min | 0 | Full | Defects found by customers |

Elapsed: about 22 working days for a small change. Client controls 2 of 7 steps.

## 3. To-be

```mermaid
flowchart TD
  subgraph Client
    A([Business need]) --> B[BA writes requirement with acceptance tests]
    B --> C[Tech lead sizes against documented services]
    C --> D{Build in-house or with a supplier?}
    D -- In-house --> E[Build]
    D -- Supplier --> F[Supplier builds to the written contract]
    E --> G[Client-owned pipeline runs tests]
    F --> G
    G --> H[UAT against acceptance tests]
    H --> I[Deploy with client-held keys]
  end
  I --> Z([Live])
```

## 4. Delta

| # | Change | Type | Fixes step | Effort | Prerequisite |
|---|---|---|---|---|---|
| 1 | Written requirement with acceptance tests | Simplify | 1 | S | BA capacity |
| 2 | Service and API documentation owned by the client | Integrate | 2 | L | Codebase and API surface analysis |
| 3 | Client-owned repositories, pipeline and registries | Integrate | 4, 6 | L | Transfer of source, images and package access |
| 4 | Client-held signing keys and certificates | Agree | 6 | M | Vendor hand-over |
| 5 | Client test plan and UAT | Simplify | 5, 7 | M | Test and UAT plans |
| 6 | Hardcoded addresses moved to configuration | Simplify | 6 | M | Infrastructure audit |

## 5. Ownership map

The transition is done when every row is Client and High.

| Artefact | Holder today | Target | Confidence |
|---|---|---|---|
| Source code | Vendor | Client | Medium |
| Signing keys | Vendor | Client | Low |
| Container images | Vendor | Client | Medium |
| Package registry access | Vendor | Client | Low |
| Infrastructure definitions | Shared | Client | Medium |
| Operational knowledge | 1 vendor engineer | Client team, documented | Low |

## 6. Measures

| Measure | Before | Target | Source |
|---|---|---|---|
| Steps the client controls | 2 of 7 | All steps | This map |
| Elapsed days, small change | 22 | 8 | Change log |
| Ownership rows at Client and High | 0 of 6 | 6 of 6 | Ownership map |
| Defects found by customers | To be baselined | Down 50% | Support tickets |
