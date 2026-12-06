# :world_map: Process Maps

[![Docs check](https://github.com/Sarang-Shaikh/process-maps/actions/workflows/docs-check.yml/badge.svg)](https://github.com/Sarang-Shaikh/process-maps/actions/workflows/docs-check.yml)
![Maps](https://img.shields.io/badge/maps-5-0F766E?style=flat-square)
![Format](https://img.shields.io/badge/format-as--is%20and%20to--be-2563EB?style=flat-square)
![Diagrams](https://img.shields.io/badge/diagrams-Mermaid-475569?style=flat-square)

As-is and to-be process maps in 1 consistent format: diagram, step table with touch and wait time, delta table, measures. Diagrams are Mermaid, so they render on GitHub and import into draw.io.

## Maps

| Map | Domain | As-is problem | To-be change |
|---|---|---|---|
| :package: [Order status enquiry](maps/order-status-enquiry.md) | Retail | Agent checks 4 systems. Tracking link expires in 24 hours | 1 status service, proactive updates, single agent view |
| :incoming_envelope: [Shared inbox request handling](maps/shared-inbox-request-handling.md) | Banking operations, AI | 6 min of manual triage, lookup and drafting per email | AI prepares, analyst reviews 100% of drafts |
| :shopping_cart: [Supplier selection for a basket](maps/supplier-selection-for-basket.md) | B2B trade commerce | 13 min comparing suppliers line by line | Engine ranks suppliers by basket total |
| :handshake: [Change request through a vendor](maps/vendor-transition.md) | Vendor exit | Client controls 2 of 7 steps | Client-owned requirements, pipeline and keys |
| :speech_balloon: [WhatsApp lead to sale](maps/whatsapp-lead-to-sale.md) | Growth, WhatsApp | No stage recorded, so no conversion rate | Tracked inquiry, auto-qualification, stage per lead |

## How to read a map

Start with the [notation guide](notation-guide.md). Each map has 6 parts:

| # | Part | Look for |
|---|---|---|
| 1 | Scope line | Start, end, what is out |
| 2 | As-is diagram | Rework loops and hand-offs |
| 3 | As-is step table | Wait time and the Control column |
| 4 | To-be diagram | Human decision points and the failure path |
| 5 | Delta table | Change type, effort, the step it fixes |
| 6 | Measures | Before, target, source |

## Principles

1. **Map what people do.** Not what the procedure says.
2. **Separate touch time from wait time.** Most elapsed time is waiting.
3. **Label control.** Full, Partial or None. A step you cannot change needs a different plan.
4. **Every to-be change fixes a named as-is pain point.** No orphan features.
5. **Set the measure before the build.** Before, target, source.

## Source and data

The maps are modelled on real engagements written up in [case-studies](https://github.com/Sarang-Shaikh/case-studies). Client details are removed, and timings and rates in the maps are illustrative.

## Related

- [ba-systems-toolkit](https://github.com/Sarang-Shaikh/ba-systems-toolkit): process map and RACI template, requirements spec, evals
- [requirements-elicitation](https://github.com/Sarang-Shaikh/requirements-elicitation): how the facts behind a map get collected

## Author

[Sarang Shaikh](https://github.com/Sarang-Shaikh), AI/ML Product Lead and Technical Business and Systems Analyst, Sydney.
