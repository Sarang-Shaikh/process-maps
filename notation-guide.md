# Notation Guide

> How every map in this repo is drawn and read. One format, so maps can be compared.

## 1. The 6 parts of a map

| # | Part | Answers |
|---|---|---|
| 1 | Scope line | Where the process starts, where it ends, what is out |
| 2 | As-is diagram | What happens today, including the loops people hide |
| 3 | As-is step table | Who, which system, touch time, wait time, pain point |
| 4 | To-be diagram | What changes |
| 5 | Delta table | Each change, its type, effort and expected gain |
| 6 | Measures | Before, target and how it will be measured |

## 2. Shapes

| Mermaid shape | Meaning |
|---|---|
| Rectangle | Task done by a person or system |
| Diamond | Decision with labelled exits |
| Rounded | Start or end event |
| Subgraph | Swimlane: 1 role, team or system |
| Dotted arrow | Information flow, not control flow |

## 3. Step table columns

| Column | Rule |
|---|---|
| Owner | A role, never a person's name |
| System | Where the work is recorded. Email and spreadsheet count as systems |
| Touch time | Minutes someone is working |
| Wait time | Elapsed time doing nothing |
| Control | Full, Partial or None: can this team change the step? |
| Pain point | Observed, with a number where possible |

## 4. Change types in the delta table

| Type | Meaning | Typical effort |
|---|---|---|
| Eliminate | Step removed | S |
| Automate | System does it, person reviews exceptions | M |
| Assist | AI or tool prepares, person decides | M |
| Simplify | Fewer fields, fewer hand-offs | S |
| Resequence | Same steps, better order or in parallel | S |
| Integrate | Systems exchange data, no re-keying | L |
| Agree | Needs a party outside the team to change | L |

## 5. Rules for an honest as-is

1. Map what people do, not what the procedure says.
2. Draw every rework loop. If 30% of cases go back a step, the arrow goes on the map with the 30%.
3. Record wait time separately. Most elapsed time is waiting.
4. Mark steps outside your control. They need a different conversation.
5. Validate with 2 people who do the work and 1 person who receives the output.

## 6. Rules for a credible to-be

1. Every change traces to a pain point in the as-is table.
2. Every change has an owner and an effort size.
3. Human decision points are drawn, not implied.
4. The to-be has a failure path: what happens when the new system is down.
5. Measures are set before the build starts.

## 7. Process efficiency

**Process efficiency = touch time / (touch time + wait time)**

| Efficiency | Reading |
|---|---|
| Under 5% | Normal for cross-team processes. Attack wait time first |
| 5 to 25% | Hand-offs are working. Look at rework next |
| Over 25% | Mostly flow. Gains now come from automation |
