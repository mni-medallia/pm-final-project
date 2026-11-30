# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## Roadmap

_Velocity · RouteLogic. Persona: Fleet Dispatcher. Primary metric: coordinator abandonment after Route Assignment drops from 69% to 55%. Supporting signal: route change reaches the driver in under 1 min (now 8–15 min, BUG-2044). Guardrail: Manager CSAT on Reporting (4.5) and Compliance (3.9) stays at or above 3.5. Capacity: 2 eng + 1 designer + 1 CS lead, 4-week pilot, 3 accounts._

_Framework: M4 Effort vs Value matrix → Now/Next/Later with a 70/20/10 balance. Value = expected lift on the primary metric; Effort = eng cost for this team. High value = 4–5, low effort = 1–2._

### Scoring

| ID | Feature | Value (1–5) | Effort (1–5) | Quadrant | Bucket | Lane | Rationale |
|---|---|---|---|---|---|---|---|
| B1a | One-Click Compliance Checklist v1 (pre-filled form, 3 pilot accounts) | 4 | 3 | Major Project | 70 Core | Now | The 14.6-min compliance step right after Route Assignment is where coordinators drop off; this v1 targets the 69% → 55% abandonment metric. |
| B1 | One-Click Compliance Checklist (full rollout) | 5 | 4 | Major Project | 70 Core | Next | Roll out to all accounts once B1a shows lower abandonment without pushing Compliance CSAT under 3.5. |
| B2 | Smart Daily Report Auto-Fill | 3 | 4 | Time Sinker | 10 Explore | Cut | Daily reporting is not the abandonment step, and AI-generated reports put the 4.5 Reporting CSAT guardrail at risk. |
| B3 | Shift Handoff Wizard | 3 | 2 | Fill-In | 70 Core | Later | Saves about 6.8 min/day, but handoff happens after the abandonment point, so it doesn't move the primary metric. |
| B4 | Mobile-First Coordinator Dashboard | 4 | 5 | Major Project | 20 Adjacent | Later | A new channel is too big for 2 engineers, and it would spread the stale-sync problem to mobile before BUG-2044/2072 are fixed. |
| B5 | Step Progress Indicator | 4 | 1 | Quick Win | 70 Core | Next | A cheap abandonment lever, but it should label the shorter flow B1a creates. Scoping has started for next cycle. |
| B6 | Driver Alert Notifications | 5 | 2 | Quick Win | 70 Core | Now | Fixes the no-push half of BUG-2044: drivers stop driving the wrong way, which is the moment of misery. Moves the under-1-min supporting signal. |
| B7 | Contextual AI ETA Display | 3 | 2 | Fill-In | 10 Explore | Later | Only 11% adoption, and the ETAs rest on stop status that arrives 20–60 min late (BUG-2072). Revisit once sync is fixed. |
| B8 | Fleet Analytics Manager View | 2 | 4 | Time Sinker | 20 Adjacent | Cut | Serves managers, who are already satisfied (Reporting 4.5). Doesn't help the frontline Dispatcher at all. |
| B9 | Compliance Audit Trail Export | 3 | 2 | Fill-In | 70 Core | Later | Protects the Compliance CSAT guardrail (3.9) once B1 changes the form, but it doesn't lower abandonment. |
| B10 | In-App Coordinator Training | 2 | 3 | Time Sinker | 20 Adjacent | Cut | Abandonment comes from a broken flow and sync, not a skills gap. Training around it would just teach the workaround. |

### Now

_This cycle: 4-week pilot, 3 accounts. One major project (first shippable version) plus one quick win._

| ID | Feature | What ships | Done when | Timing |
|---|---|---|---|---|
| B6 | Driver Alert Notifications | A push alert to the driver app the moment a dispatcher reassigns a route, shipped together with the BUG-2044 sync fix. 1 eng. | p90 from reassignment to driver alert < 60 s across the 3 pilot accounts, with zero silent reassignments in the pilot log. | Weeks 1–2 |
| B1a | One-Click Compliance Checklist v1 | A compliance form pre-filled from the dispatch record (vehicle, driver, route, hours). The dispatcher only confirms exceptions. Feature-flagged to the 3 pilot accounts. 1 eng + designer; the 2nd eng joins in week 3; the CS lead runs the pilot. | Median compliance step ≤ 5 min (from 14.6), abandonment after Route Assignment trending toward 55%, and pilot-manager Compliance CSAT ≥ 3.5. | Weeks 1–4, readout at end of week 4 |

### Next

_The next 1–2 cycles. Scoping has started._

| ID | Feature | Scope |
|---|---|---|
| B1 | One-Click Compliance Checklist (full rollout) | Take B1a to all accounts, add the remaining edge-case fields, and fix stop-status latency (BUG-2072) so pre-filled data is current. |
| B5 | Step Progress Indicator | A 4-step indicator (Assign → Comply → Dispatch → Track) on the new B1 flow. Ship as an A/B test against abandonment. |

### Later

_The 10% explore bets plus the rest of the backlog, held as outcomes. Fill-Ins wait here; they would distract this quarter._

| ID | Feature | Outcome | Request came from |
|---|---|---|---|
| B7 | Contextual AI ETA Display (10 Explore) | Dispatchers trust predictive ETA enough to act on it inline: adoption goes from 11% to 40% once stop status is real-time. | Data science / AI team, plus the 11% adoption telemetry |
| B4 | Mobile-First Coordinator Dashboard (20 Adjacent) | Dispatchers away from the desk can reassign and clear compliance in 2 taps. | Field coordinators in discovery interviews; Sales asks for mobile parity |
| B3 | Shift Handoff Wizard | Outgoing dispatchers hand off open routes in under 2 min with nothing lost (saves about 6.8 min/day). | Discovery time study of the end-of-shift workflow |
| B9 | Compliance Audit Trail Export | Compliance managers produce a regulator-ready audit pack in one click, which protects the 3.9 Compliance CSAT. | Compliance managers / customer audit requests via CS |

### Cut List

| ID | Feature | Reason |
|---|---|---|
| B2 | Smart Daily Report Auto-Fill | Time Sinker. High AI effort on a step that isn't where coordinators abandon, and it risks the Reporting CSAT guardrail (4.5). |
| B8 | Fleet Analytics Manager View | Time Sinker. Managers are already satisfied; spending 2 engineers on exec dashboards does nothing for the Dispatcher's 69% abandonment. |
| B10 | In-App Coordinator Training | Time Sinker. The root cause is the 14.6-min compliance step and 8–60 min sync lag, not missing training; fix the flow first. |

### Now lane mix (70 / 20 / 10)

**Now: 100 / 0 / 0.** B1a and B6 are both 70 Core. This is deliberate: the pilot fixes the core dispatch flow before it extends it, and no explore bet scored Value 4–5, so none earns the second Now slot.
**Whole active roadmap (Now + Next + Later, 8 rows): 75 / 12.5 / 12.5.** Six Core (B1a, B6, B1, B5, B3, B9), one Adjacent (B4), one Explore (B7). That is close to the 70/20/10 target, with Adjacent slightly light until mobile (B4) can be scoped.

## PRD snippets

_The key elements of your simplified PRD._

_____

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

_[screenshot or link to your prototype]_
