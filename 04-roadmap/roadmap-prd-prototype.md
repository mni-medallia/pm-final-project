# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## Roadmap

_Velocity · RouteLogic. Persona: Fleet Dispatcher. Primary metric: coordinator abandonment after Route Assignment drops from 69% to 55%. Supporting signal: route change reaches the driver in under 1 min (now 8–15 min, BUG-2044). Guardrail: Manager CSAT on Reporting (4.5) and Compliance (3.9) stays at or above 3.5. Capacity: 2 eng + 1 designer + 1 CS lead, 4-week pilot, 3 accounts._

_Framework: M4 Effort vs Value matrix → Now/Next/Later with a 70/20/10 balance, cross-checked against M2 "status quo as competitor". Value = expected lift on the primary metric; Effort = eng cost for this team. High value = 4–5, low effort = 1–2._

_Sequencing decision: Now targets the WhatsApp workaround (UXR-02, "the real system"). Dispatchers use it to cover both sync failures: route changes that don't reach drivers (BUG-2044) and stop status that doesn't come back (BUG-2072). Fixing both directions makes the workaround obsolete. The compliance checklist (B1) is high effort and moves to Next/Later; that shift away from the "cut compliance friction" goal needs manager sign-off._

### Scoring

| ID | Feature | Value (1–5) | Effort (1–5) | Quadrant | Bucket | Lane | Rationale |
|---|---|---|---|---|---|---|---|
| B1a | One-Click Compliance Checklist v1 (pre-filled form, 3 pilot accounts) | 4 | 3 | Major Project | 70 Core | Next | The 14.6-min compliance step still drives abandonment, but it is too much to build alongside two-way sync this cycle. It's first up once dispatchers trust the board. |
| B1 | One-Click Compliance Checklist (full rollout) | 5 | 4 | Major Project | 70 Core | Later | Roll out to all accounts only after B1a proves lower abandonment with Compliance CSAT ≥ 3.5. |
| B2 | Smart Daily Report Auto-Fill | 3 | 4 | Time Sinker | 10 Explore | Cut | Daily reporting is not the abandonment step, and AI-generated reports put the 4.5 Reporting CSAT guardrail at risk. |
| B3 | Shift Handoff Wizard | 3 | 2 | Fill-In | 70 Core | Later | Saves about 6.8 min/day, but handoff happens after the abandonment point, so it doesn't move the primary metric. |
| B4 | Mobile-First Coordinator Dashboard | 4 | 5 | Major Project | 20 Adjacent | Later | A new channel is too big for 2 engineers, and it only pays off once sync is reliable. |
| B5 | Step Progress Indicator | 4 | 1 | Quick Win | 70 Core | Now | At Effort 1 it fits this cycle: it shows dispatchers where they are in the current flow and gets a cheap A/B read on abandonment. |
| B6 | Driver Alert Notifications | 5 | 2 | Quick Win | 70 Core | Now | Fixes BUG-2044 (no push, 8–15 min lag), the outbound half of the WhatsApp workaround: no more retyping changes or calling drivers. |
| B7 | Contextual AI ETA Display | 3 | 2 | Fill-In | 10 Explore | Later | Only 11% adoption. ETAs become trustworthy only after B11 makes stop status real-time. |
| B8 | Fleet Analytics Manager View | 2 | 4 | Time Sinker | 20 Adjacent | Cut | Serves managers, who are already satisfied (Reporting 4.5). Doesn't help the frontline Dispatcher at all. |
| B9 | Compliance Audit Trail Export | 3 | 2 | Fill-In | 70 Core | Later | Protects the Compliance CSAT guardrail (3.9) once B1 changes the form, but it doesn't lower abandonment. |
| B10 | In-App Coordinator Training | 2 | 3 | Time Sinker | 20 Adjacent | Cut | Abandonment comes from a broken flow and sync, not a skills gap. Training around it would just teach the workaround. |
| B11a | Live Stop-Status Sync v1 (BUG-2072, 3 pilot accounts) | 5 | 3 | Major Project | 70 Core | Now | Fixes the inbound half of the WhatsApp workaround: delivery confirmations and board reconciliation. Restores "I can trust the board" (UXR-09). |
| B11 | Live Stop-Status Sync (full rollout) | 5 | 4 | Major Project | 70 Core | Next | Take real-time status to all accounts, including offline catch-up, once the pilot holds. |

### Now

_This cycle: 4-week pilot, 3 accounts. One major project (B11a, first shippable version) plus one quick win (B6), with B5 riding along at Effort 1._

| ID | Feature | What ships | Done when | Timing |
|---|---|---|---|---|
| B6 | Driver Alert Notifications | A push alert to the driver app the moment a dispatcher reassigns a route, shipped with the BUG-2044 route-sync fix. Eng 1 + designer. | p90 from reassignment to driver alert < 60 s across the 3 pilot accounts, with zero silent reassignments in the pilot log. | Weeks 1–2 |
| B11a | Live Stop-Status Sync v1 | Delivered / failed / in-progress stop status pushed from the driver app to the dispatch board in near real time (BUG-2072). Feature-flagged to the 3 pilot accounts. Eng 2. | p90 from stop completion to board update < 60 s (from 20–60 min), and pilot dispatchers stop asking for delivery confirmations in WhatsApp (CS lead checks weekly). | Weeks 1–4 |
| B5 | Step Progress Indicator | A 4-step indicator (Assign → Comply → Dispatch → Track) on the current flow, A/B tested within the pilot. Eng 1 + designer. | Shipped to half of pilot users, with an abandonment comparison ready at the end of week 4. | Week 3 |

_Pilot exit check (CS lead, end of week 4): abandonment after Route Assignment is trending toward 55%, the pilot WhatsApp groups are measurably quieter, and Reporting/Compliance CSAT stays ≥ 3.5._

### Next

_The next 1–2 cycles. Scoping has started._

| ID | Feature | Scope |
|---|---|---|
| B1a | One-Click Compliance Checklist v1 | A compliance form pre-filled from the now-accurate dispatch record (vehicle, driver, route, hours), with the dispatcher confirming exceptions only, for the 3 pilot accounts. |
| B11 | Live Stop-Status Sync (full rollout) | Roll out real-time stop status to all accounts and add offline queue and catch-up for dead zones. |

### Later

_The 10% explore bets plus the rest of the backlog, held as outcomes. Fill-Ins wait here; they would distract this quarter._

| ID | Feature | Outcome | Request came from |
|---|---|---|---|
| B7 | Contextual AI ETA Display (10 Explore) | Dispatchers trust predictive ETA enough to act on it inline: adoption goes from 11% to 40% on top of real-time status. | Data science / AI team, plus the 11% adoption telemetry |
| B1 | One-Click Compliance Checklist (full rollout) | Every account clears compliance in ≤ 5 min (from 14.6) without Compliance CSAT dropping below 3.5. | Team goal "cut compliance friction"; time study of the compliance step |
| B4 | Mobile-First Coordinator Dashboard (20 Adjacent) | Dispatchers away from the desk can reassign and clear compliance in 2 taps. | Field coordinators in discovery interviews; Sales asks for mobile parity |
| B3 | Shift Handoff Wizard | Outgoing dispatchers hand off open routes in under 2 min with nothing lost (saves about 6.8 min/day). | Discovery time study of the end-of-shift workflow |
| B9 | Compliance Audit Trail Export | Compliance managers produce a regulator-ready audit pack in one click, which protects the 3.9 Compliance CSAT. | Compliance managers / customer audit requests via CS |

### Cut List

| ID | Feature | Reason |
|---|---|---|
| B2 | Smart Daily Report Auto-Fill | Time Sinker. High AI effort on a step that isn't where coordinators abandon, and it risks the Reporting CSAT guardrail (4.5). |
| B8 | Fleet Analytics Manager View | Time Sinker. Managers are already satisfied; spending 2 engineers on exec dashboards does nothing for the Dispatcher's 69% abandonment. |
| B10 | In-App Coordinator Training | Time Sinker. The root cause is broken two-way sync and a 14.6-min compliance step, not missing training; fix the flow first. |

### Now lane mix (70 / 20 / 10)

**Now: 100 / 0 / 0.** B6, B11a and B5 are all 70 Core. This is deliberate: the pilot repairs the core dispatch loop to beat the WhatsApp workaround before it extends anything, and no explore bet scored Value 4–5, so none earns a Now slot.
**Whole active roadmap (Now + Next + Later, 10 rows): 80 / 10 / 10.** Eight Core (B6, B11a, B5, B1a, B11, B1, B3, B9), one Adjacent (B4), one Explore (B7). Core runs heavy on purpose while trust in the board is being rebuilt; Adjacent catches up when mobile (B4) is scoped.

## PRD snippets

_The key elements of your simplified PRD._

_____

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

_[screenshot or link to your prototype]_
