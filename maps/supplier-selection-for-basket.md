# Supplier selection for a basket: as-is and to-be

> Trade engineer ordering parts that several suppliers can fulfil. Modelled on a supplier decisioning spec for a trade platform. Timings are illustrative.

**Scope:** from a complete basket to an order placed with 1 supplier. Out: building the basket, payment.

## 1. As-is

```mermaid
flowchart TD
  A([Basket complete]) --> B[Open supplier 1, check price and stock per line]
  B --> C[Open supplier 2, repeat]
  C --> D[Open supplier 3, repeat]
  D --> E{Any supplier has everything?}
  E -- No --> F[Split the order or swap a part]
  F --> B
  E -- Yes --> G[Compare totals in head or on paper]
  G --> H{Deliver or collect?}
  H -- Deliver --> I[Add delivery fee]
  H -- Collect --> J[Guess travel time and cost]
  I --> K[Pick supplier]
  J --> K
  K --> Z([Order placed])
```

## 2. As-is steps

| # | Step | Owner | System | Touch | Wait | Control | Pain point |
|---|---|---|---|---|---|---|---|
| 1 | Check supplier 1 | Engineer | Platform | 3 min | 5 s per stock call | Partial | Live stock is slow |
| 2 | Check supplier 2 | Engineer | Platform | 3 min | 5 s per stock call | Partial | Same lookups repeated |
| 3 | Check supplier 3 | Engineer | Platform | 3 min | 5 s per stock call | Partial | Same lookups repeated |
| 4 | Resolve gaps | Engineer | Platform | 4 min | 0 | Full | 1 in 4 baskets has a line no single supplier stocks |
| 5 | Compare totals | Engineer | Paper, memory | 2 min | 0 | Full | Line prices compared, not basket totals |
| 6 | Add delivery or travel | Engineer | Memory | 1 min | 0 | Full | Travel cost is a guess |
| 7 | Pick and order | Engineer | Platform | 1 min | 0 | Full | Cheapest per line is often not cheapest overall |

Touch time: 13 min for a clean basket, 17 min with gaps. Done on a van seat between jobs.

## 3. To-be, phase 1

```mermaid
flowchart TD
  A([Basket complete]) --> B[Engine prices the whole basket at each supplier]
  B --> C[Engine adds delivery cost per supplier]
  C --> D[Ranked list: delivery view and collection view]
  D --> E{Engineer accepts top option?}
  E -- Yes --> Z([Order placed])
  E -- No --> F[Engineer picks another ranked option]
  F --> Z
```

Phase 2 adds calculated travel cost for collection from a maps API, replacing the guess in step 6.

## 4. Delta

| # | Change | Type | Fixes step | Effort | Phase |
|---|---|---|---|---|---|
| 1 | Price the whole basket per supplier in 1 pass | Automate | 1, 2, 3 | M | 1 |
| 2 | Rank by basket total including delivery | Automate | 5, 7 | M | 1 |
| 3 | Show delivery and collection side by side | Simplify | 6 | S | 1 |
| 4 | Flag lines a supplier cannot fulfil | Simplify | 4 | S | 1 |
| 5 | Calculated travel cost for collection | Integrate | 6 | M | 2 |

## 5. Rules the engine applies

| ID | Rule |
|---|---|
| BR1 | A supplier is ranked only if it can fulfil every line, or is clearly marked partial |
| BR2 | Delivery total = basket cost + delivery cost |
| BR3 | Collection total = basket cost + cost of travelling to collect |
| BR4 | Ties are broken by earliest availability |
| BR5 | The engineer can always override the ranking |

## 6. Measures

| Measure | Before | Target | Source |
|---|---|---|---|
| Time from basket complete to order | 13 min | Under 2 min | Platform events |
| Orders placed with the lowest-total supplier | Unknown, to be baselined | 80% | Order data |
| Baskets abandoned at supplier comparison | To be baselined | Down 25% | Funnel analytics |
