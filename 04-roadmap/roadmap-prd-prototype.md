# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## Roadmap

_Velocity · RouteLogic. Persona: Fleet Dispatcher. Primary metric: coordinator abandonment after Route Assignment drops from 69% to 55%. Supporting signal: route change reaches the driver in under 1 min (now 8–15 min, BUG-2044). Guardrail: Manager CSAT on Reporting (4.5) and Compliance (3.9) stays at or above 3.5. Capacity: 2 eng + 1 designer + 1 CS lead. 4-week build cycle, then an 8-week pilot in 3 accounts._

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
| B5 | Step Progress Indicator | 4 | 1 | Quick Win | 70 Core | Next | Cheap abandonment lever, held in Next so the pilot tests one change: shipped alongside sync, an abandonment drop couldn't be credited to either (M5: the variant changes one thing). Run it as its own A/B test after the pilot readout. |
| B6 | Driver Alert Notifications | 5 | 2 | Quick Win | 70 Core | Now | Fixes BUG-2044 (no push, 8–15 min lag), the outbound half of the WhatsApp workaround: no more retyping changes or calling drivers. |
| B7 | Contextual AI ETA Display | 3 | 2 | Fill-In | 10 Explore | Later | Only 11% adoption. ETAs become trustworthy only after B11 makes stop status real-time. |
| B8 | Fleet Analytics Manager View | 2 | 4 | Time Sinker | 20 Adjacent | Cut | Serves managers, who are already satisfied (Reporting 4.5). Doesn't help the frontline Dispatcher at all. |
| B9 | Compliance Audit Trail Export | 3 | 2 | Fill-In | 70 Core | Later | Protects the Compliance CSAT guardrail (3.9) once B1 changes the form, but it doesn't lower abandonment. |
| B10 | In-App Coordinator Training | 2 | 3 | Time Sinker | 20 Adjacent | Cut | Abandonment comes from a broken flow and sync, not a skills gap. Training around it would just teach the workaround. |
| B11a | Live Stop-Status Sync v1 (BUG-2072, 3 pilot accounts) | 5 | 3 | Major Project | 70 Core | Now | Fixes the inbound half of the WhatsApp workaround: delivery confirmations and board reconciliation. Restores "I can trust the board" (UXR-09). |
| B11 | Live Stop-Status Sync (full rollout) | 5 | 4 | Major Project | 70 Core | Next | Take real-time status to all accounts, including offline catch-up, once the pilot holds. |

### Now

_This cycle: a 4-week build for the 3 pilot accounts. One major project (B11a, first shippable version) plus one quick win (B6). Build lands by mid-week 3; the 8-week pilot clock starts once B6 and B11a are both live: about 4 weeks for dispatchers to move off WhatsApp, then about 4 weeks of steady usage (the M3 decision window)._

| ID | Feature | What ships | Done when | Timing |
|---|---|---|---|---|
| B6 | Driver Alert Notifications | A push alert to the driver app the moment a dispatcher reassigns a route, shipped with the BUG-2044 route-sync fix. Eng 1 + designer. | p90 from reassignment to driver alert < 60 s across the 3 pilot accounts, with zero silent reassignments in the pilot log. | Weeks 1–2 |
| B11a | Live Stop-Status Sync v1 | Delivered / failed / in-progress stop status pushed from the driver app to the dispatch board in near real time (BUG-2072). Feature-flagged to the 3 pilot accounts. Eng 2. | p90 from stop completion to board update < 60 s (from 20–60 min), and pilot dispatchers stop asking for delivery confirmations in WhatsApp (CS lead checks weekly). | Weeks 1–4 |

_Pilot checkpoints (CS lead). **Throughout:** sync speed (p90 < 60 s) and Manager CSAT are monitored, only to trigger the pause or flag-off rules. **Pilot week 4, operational check:** sync under 60 s in all 3 accounts, route changes reaching Received ✓, tracking complete. Abandonment isn't reviewed; this check can only pause the clock or fix delivery issues, never ship, kill or change the feature (M5: no peeking, no mid-flight changes). **End of pilot week 8, the readout:** abandonment after Route Assignment vs 55%, WhatsApp groups measurably quieter, Reporting/Compliance CSAT ≥ 3.5. The M3 decision rules (scale / iterate / pivot / kill / not a test result) apply._

### Next

_The next 1–2 cycles. Scoping has started._

| ID | Feature | Scope |
|---|---|---|
| B1a | One-Click Compliance Checklist v1 | A compliance form pre-filled from the now-accurate dispatch record (vehicle, driver, route, hours), with the dispatcher confirming exceptions only, for the 3 pilot accounts. |
| B11 | Live Stop-Status Sync (full rollout) | Roll out real-time stop status to all accounts and add offline queue and catch-up for dead zones. |
| B5 | Step Progress Indicator | A 4-step indicator (Assign → Comply → Dispatch → Track) on the live-sync flow, shipped as an A/B test against abandonment. |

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

**Now: 100 / 0 / 0.** B6 and B11a are both 70 Core. This is deliberate: the pilot repairs the core dispatch loop to beat the WhatsApp workaround before it extends anything, and no explore bet scored Value 4–5, so none earns a Now slot.
**Whole active roadmap (Now + Next + Later, 10 rows): 80 / 10 / 10.** Eight Core (B6, B11a, B1a, B11, B5, B1, B3, B9), one Adjacent (B4), one Explore (B7). Core runs heavy on purpose while trust in the board is being rebuilt; Adjacent catches up when mobile (B4) is scoped.

## PRD snippets

**Two-Way Live Sync (B6 + B11a)** · Author: Me · Status: Draft · Target: High-Fidelity Prototype

_Framework: M4 Simplified PRD (big picture → details → logistics), scoped by the MoSCoW below. Kill test: "If we remove this, can the Dispatcher still run a route change and a delivery confirmation entirely in RouteLogic?"_

**MoSCoW (approved)**
- **Must:** M1 reassign → push alert ≤ 60 s (p90) to **every driver whose route changed**: the one gaining stops and the one losing them · M2 alert opens the updated route; for the driver losing stops, the alert names each removed stop ("Northgate Depot moved to Ben") · M3 "Received" = the driver app fetched the updated route version (not a push-delivery receipt) · M4 Delivered/Failed reaches the board ≤ 60 s (p90) · M5 staleness flag from the last-contact time ("Last synced X min ago" after 2 min of silence) · M6 hold & send: a Delivered/Failed tap made with no signal is saved to the phone's storage with its tap time (it survives app close, crash or phone restart) and sent automatically once the app has signal _(added after prototype testing; see decision log)_
- **Should:** S1 unacknowledged-alert escalation + one-click call · S2 change diff in the alert · S3 delivery timestamp + confirmer on each stop
- **Could:** C1 distinct alert sound · C2 Failed-reason picker · C3 bulk reassign · C4 "changed in last 15 min" filter
- **Won't (now):** W1 long-outage bulk catch-up and complex conflict handling (beyond the M6 rules) · W2 rollout beyond 3 pilot accounts · W3 in-app chat · W4 proof-of-delivery photos · W5 predictive ETA, compliance pre-fill · W6 changes to manager reports/dashboards · W7 customer notifications

### 1. The Big Picture

**Vision:** The dispatch board becomes the only place a Fleet Dispatcher needs to look: a route change reaches the driver in under a minute, and the board shows what actually happened on the road, or says honestly when it doesn't know.

**Press release:**
> **RouteLogic Velocity gives dispatchers their board back.** Today a Fleet Dispatcher who reassigns a route waits 8–15 minutes for it to reach the driver, with no alert, while the driver keeps driving the wrong way. So dispatchers retype every change into a WhatsApp group their teams call "the real system", then phone drivers who haven't read it. With Two-Way Live Sync, a reassignment pushes an alert to the driver within 60 seconds. One tap opens the new route, and the board shows a "Received" check the moment the driver's app has it.
>
> The same loop runs in reverse. When a driver marks a stop Delivered or Failed, the board updates within 60 seconds instead of 20–60 minutes later, so a stop no longer shows "in progress" an hour after delivery. If a driver's phone goes quiet, the board says "Last synced 4 min ago" instead of guessing. Pilot dispatchers stop asking drivers to confirm deliveries in WhatsApp and stop reconciling the board against chat threads by hand.

**Success metrics**
- **Primary:** coordinator abandonment after Route Assignment drops from 69% to 55% (−14 pts, about 20% relative) across the 3 pilot accounts. Supporting signals: route change reaches the driver in < 1 min (from 8–15 min, BUG-2044) and stop status reaches the board in < 1 min (from 20–60 min, BUG-2072).
- **Guardrail:** Manager CSAT on Reporting (4.5) and Compliance (3.9) stays ≥ 3.5 in the pilot accounts. No changes to manager reports (W6), and the delivery data feeding them becomes more complete, not less.

### 2. The Details

**User stories**

1. **As a** Fleet Dispatcher, **I want** a reassigned route to alert the driver immediately **so that** they turn before driving the wrong way and I don't have to retype the change into WhatsApp.
   - *AC:* Saving a reassignment sets **both** affected routes to **Sent** with a timestamp. Both drivers' phones receive a push alert ≤ 60 s (p90); the driver losing stops sees which stops were removed and who took them. The change counts as confirmed only when both routes show **Received ✓**. The Dispatcher enters the change once and nowhere else.
2. **As a** driver on the road, **I want** the alert to open my updated route in one tap **so that** I'm not reading a chat thread while driving.
   - *AC:* Tapping the alert opens the latest route version (stop list + order) with no extra navigation. Opening it flips the board card to **Received ✓ HH:MM**. Stops on an old route version can't be marked. With no signal, a Delivered/Failed tap still works: the stop shows **Saved on phone · not sent**, and it sends by itself when signal returns.
3. **As a** Fleet Dispatcher, **I want** delivered and failed stops to appear on the board within a minute, and to be told when a driver's data is stale, **so that** I can answer customers and plan the next reassignment from the board instead of the chat ("I can't trust the board", UXR-09).
   - *AC:* Delivered/Failed shows on the board ≤ 60 s (p90) with the time it happened. If the device has been silent > 2 min, the route shows **Last synced X min ago** and its open stops show **Unconfirmed**. They are never shown as current "In progress".

**Screens to build (3)**

| # | Screen | UI elements |
|---|---|---|
| 1 | **Entry point: Dispatch Board** | Route cards (route ID, driver name, stop list with status chips: Pending / Delivered / Failed / Unconfirmed). A sync chip per route (Synced / Sent / Received ✓ / Stale). "Last synced" time. **Reassign stops** button. Simulated clock. |
| 2 | **Feature core: Reassign + Driver phone** | Reassign panel (stop checkboxes, target-driver picker, **Send to driver**). A driver phone beside the board showing the push alert banner ("Route R-22 updated: tap to open"), the updated stop list, and **Delivered** / **Failed** buttons per stop. Prototype controls: driver Online/Offline toggle and "Skip 3 min". |
| 3 | **Success / confirmation** | Confirmation banner on the board once **both** drivers have the change: "Route change confirmed: Ben (+1 stop) and Ana (−1 stop) both have it · 0:42 · no call needed". Until then it shows who is still missing it ("Ben has it. Waiting on Ana: Northgate Depot removed"). With several changes in flight, each unconfirmed change gets its own line. The route chip shows **Received ✓ 10:31**. Each updated stop shows "Delivered 10:34 · synced in 3 s". A running tally of changes confirmed without WhatsApp. |

**Functional requirements (from Must Have)**

| ID | Rule | Target |
|---|---|---|
| FR1 (M1) | Saving a reassignment sends a push alert to every driver whose route changed: the driver gaining stops and the driver losing them. | p90 ≤ 60 s from save to alert (from 8–15 min, no alert) |
| FR2 (M2) | Tapping the alert opens route version *N* directly, with stop list and order identical to the board's version *N*. The alert to a driver losing stops names every removed stop and its new driver. | 1 tap; 0 mismatched stops; 100% of removed stops named |
| FR3 (M3) | The route shows **Received ✓** only when the driver app has fetched route version *N* from the server. Push-delivery receipts are ignored. A reassignment is **confirmed** only when every affected route is **Received ✓**. | Board updates ≤ 10 s after the fetch |
| FR4 (M4) | A Delivered/Failed tap on the driver app updates the stop on the board with the event time. | p90 ≤ 60 s (from 20–60 min) |
| FR5 (M5) | Every device request updates the route's last-contact time. If now − last contact > 2 min, the route shows **Last synced X min ago** and open stops show **Unconfirmed**. | Flag appears ≤ 10 s after the 2-min mark; clears on next contact |
| FR6 (M4/M5) | Every status on the board must come from a device event with a timestamp. No status is inferred. | 0 statuses without a source event |
| FR7 (M2) | The driver app can't submit a stop status against a superseded route version; it forces a refresh first. | 0 updates applied to stale versions |
| FR8 (scope) | The feature is behind a flag for the 3 pilot accounts only. | 0 non-pilot accounts exposed |
| FR9 (M6) | A Delivered/Failed tap with no signal is written to the phone's storage at tap time with its original tap time. It is sent automatically the next time the app is running with signal (and in the background where the OS allows). The board shows the tap time as the delivery time and labels the late arrival. | 0 held taps lost, including after app close, crash or phone restart; 100% reach the board ≤ 60 s after the app is next running with signal |
| FR10 (M1/M2) | Each driver has at most one route-change alert at a time. A newer change replaces the older alert, and its text shows the **net change since the driver last opened the route** (e.g. "+2 stops · Northgate Depot moved to Ben"). If the net change is zero, the alert is withdrawn. | 1 alert per route per driver; 0 drivers opening a superseded version |

**Smart behaviors**

| Situation (If…) | Outcome (Then…) |
|---|---|
| Dispatcher saves a reassignment | Both affected routes bump a version and show **Sent HH:MM**. Alerts go to both drivers: "+2 stops" to the driver gaining, "Northgate Depot moved to Ben" to the driver losing |
| Driver app fetches version *N+1* (alert tap or app open) | Chip flips to **Received ✓ HH:MM** |
| Only one of the two affected drivers has opened the change | Banner says who has it and who is still missing it, naming the removed stops. Not marked confirmed |
| Both affected drivers have opened the change | Banner: "Route change confirmed: … both have it · elapsed time · no call needed"; counts once in the tally |
| Dispatcher reassigns again before a driver has opened the previous alert | The older alert is replaced by one alert showing the net change since that driver last opened the route; opening it always shows the latest version |
| A driver opens the latest version while several changes to their route are unconfirmed | Every earlier change involving that route counts as received too; each change is confirmed once all its drivers have opened a version that includes it |
| Back-to-back changes cancel out for a driver (stop moved to Ben, then away again before Ben opens) | Ben's alert is withdrawn and his route shows **Synced**: there is nothing new for him. The other drivers' alerts still stand |
| Route stays **Sent** and the device is still in contact | Stays **Sent**. That is the true state (driver hasn't opened it), and the Dispatcher decides whether to call |
| Device silent for > 2 min | **Last synced X min ago** overrides the chip; open stops show **Unconfirmed since HH:MM** |
| Device reconnects | Staleness clears; if a newer version is waiting, the app fetches it and the chip goes to **Received ✓** |
| Driver marks Delivered/Failed on the current version | Stop updates on the board with event time and "synced in N s" |
| Driver taps a stop on an outdated version | Driver app shows "Route updated: reload" and blocks the update until the fetch |
| Driver taps Delivered/Failed with no signal | Phone keeps the tap with its time, saves it to phone storage, and shows **Saved on phone · not sent** with a banner "N updates waiting for signal". The board keeps showing **Unconfirmed** (never guesses) |
| Phone regains signal with held taps | Each held tap is sent; the board shows "Delivered 10:34 · sent 7 min later (held on phone)" |
| App is closed or the phone restarts with taps held | Taps stay in phone storage. On next open the stops still show **Saved on phone · not sent**, and they send as soon as there is signal |
| A held tap is for a stop that was reassigned while the driver was offline | Not applied. The phone shows "Elm St Pharmacy was reassigned while you were offline. Call dispatch", and the stop stays with its new driver |
| Dispatcher tries to reassign a stop already Delivered | Not selectable; Delivered stops can't be moved |

**Technical constraints (what not to build in the prototype)**
- No external APIs: no real push service, maps, or telematics. Push latency and device contact are simulated in the page.
- No login or accounts: one Dispatcher view, three hard-coded drivers (Ana, Ben, Chris) with the routes R-14, R-22, R-31.
- In-memory state only (a single `useState`-style state object, re-rendered on change). No database, backend, or local storage.
- A single self-contained HTML file; no libraries, fonts or CDNs.

### 3. The Logistics

**Features out (Won't Have now):** long-outage bulk catch-up and complex conflict handling beyond the M6 rules (W1, B11 full rollout in Next) · requiring the app to run in the background (rejected; see decision log) · accounts beyond the 3 pilots (W2) · in-app chat (W3; it would rebuild WhatsApp inside RouteLogic) · proof-of-delivery photos (W4) · predictive ETA (B7) and compliance pre-fill (B1a) (W5) · any manager report or dashboard change (W6, protects the CSAT guardrail) · customer notifications (W7). The Should and Could items stay out of the prototype.

**Edge cases**
- **Driver delivers in a dead zone (found in prototype testing):** without M6 the tap had nowhere to go, so the stop stayed **Unconfirmed** forever and the Dispatcher went back to WhatsApp to confirm. That's the same distrust behind 70% of drivers keeping a paper manifest "in case the app dies". Now handled by M6/FR9.
- **Driver closes the app, the app crashes, or the phone restarts while taps are held:** the taps are already in phone storage, so nothing is lost; they send the next time the app is running with signal. Worst case is a delay, not a lost delivery, and the board shows **Unconfirmed** meanwhile, so nothing false is shown.
- **Phone stays off until the end of the shift:** the taps arrive late with their original times. The CS lead tracks how often a held tap arrives more than 30 min late.
- **Driver offline when the route is reassigned:** the route stays **Sent**, and the staleness flag appears after 2 min. On reconnect the app fetches the new version and the chip goes to **Received ✓**.
- **The driver losing stops is already heading to a removed stop (found in prototype testing):** the alert names the stop, so they can turn. If they open the app without reading the alert, the stop is gone from their list. If they tap it on an old route version, FR7 blocks it, and if they tap it offline, the M6 rejection tells them to call dispatch. If they never open the change, the banner keeps saying "Waiting on Ana", so the Dispatcher knows exactly whom to call.
- **Dispatcher makes several changes in quick succession (found in prototype testing):** without FR10 a driver could get a pile of alerts, open an older one, and act on a route that's already out of date; the board would also lose track of earlier unconfirmed changes. Now one alert per route always points to the latest version, and the banner tracks every change until it's confirmed.
- **Push notifications disabled on the driver's phone:** no alert arrives, so the route stays **Sent**. That is truthful, and the Dispatcher calls. We never fake **Received**.
- **Status events arrive out of order or twice:** the latest event time wins, and duplicates are ignored by event ID.
- **Stop marked on a superseded route:** blocked by FR7; the driver must reload.
- **Safety / hallucination guard:** the board never shows a status it can't attribute to a timestamped device event. It never infers Delivered from GPS, ETA or elapsed time, and never shows stale data as current. Unknown is shown as **Unconfirmed** or **Last synced X min ago**.

**Decision log**

| Date | Decision | Why (scope protection) |
|---|---|---|
| 2026-11-30 | **Received** = the driver app fetched the updated route, not a push-delivery receipt (M3) | Background push receipts on iOS/Android are unreliable and would create false *Sent* states, sending the Dispatcher back to phoning drivers. A fetch is certain and is the moment the driver actually has the route. Removes an open-ended cross-platform build. |
| 2026-11-30 | Staleness comes from the last-contact time M4 already records (M5); B5 Step Progress Indicator moved from Now to Next | No new heartbeat service, and Eng 1's week 3 stays free so sync is live by mid-week 3. That leaves about 2 weeks of pilot data before the week-4 readout. |
| 2026-12-04 | Pilot runs **8 weeks after the 4-week build**, not inside it; B5 stays in Next | Matches the M3 decision window (≈4 weeks to move off WhatsApp + ≈4 weeks steady usage) and the M5 floor of at least two full weekly cycles. Replaces the earlier "about 2 weeks of pilot data before a week-4 readout". B5 no longer needs to protect pilot time, but stays in Next so the pilot measures one change. |
| 2026-11-30 | **Found in prototype:** add M6 hold & send, and narrow W1 to a *durable* queue | Testing the prototype showed that a delivery tapped in a dead zone had nowhere to go: the stop stayed **Unconfirmed** forever and the Dispatcher went back to WhatsApp to confirm it. The original "no offline queue" cut (W1) had quietly created that hole. A small on-phone hold sent on reconnect closes it; long-outage bulk catch-up stays in B11 full rollout. |
| 2026-11-30 | Held taps are saved to phone storage; **requiring the app to run in the background was rejected** | The first M6 version kept taps in memory, so closing the app lost them, and a "Keep the app open" warning was not acceptable. Mandatory background running can't be enforced: iOS suspends apps, Android users and battery savers kill them, and restarts close everything. It would also drain batteries over a shift. Writing each tap to phone storage survives all of those for a few days of eng work (to confirm with the eng lead). |
| 2026-11-30 | **Found in prototype:** the driver *losing* stops gets an alert naming the removed stops, and a change is confirmed only when both drivers have it | The prototype had to alert both drivers, because a reassignment changes two routes. The PRD only covered the driver gaining stops, which left the original moment of misery (a driver driving to a stop that's no longer theirs) open for the other driver. Naming removed stops is the one piece of the S2 change diff promoted to Must; the full diff for added stops stays a Should. |
| 2026-12-01 | **Found in prototype:** one alert per route showing the *net* change, and every change tracked until confirmed (FR10) | Making back-to-back reassignments in the prototype showed the PRD had no rule for stacked alerts. Drivers reading old alerts while driving is the WhatsApp problem in a new form, and showing every intermediate step adds reading time. Showing only the net change keeps the alert to what the driver must act on. Kept small: no alert history or change log on the phone (would be a Could). |

**Evals (pilot targets)**
1. **Status accuracy:** in a weekly CS-lead audit of 200 random stops against the device event log, ≥ 99% of board statuses match, 0 statuses lack a source event (FR6), and 100% of taps held offline arrive with their original tap time, including after app close or phone restart (FR9).
2. **Time-on-task:** median time from reassignment to **confirmed** (both affected drivers **Received ✓**) < 2 min, down from 8–15 min plus a WhatsApp retype and a phone call. p90 alert ≤ 60 s and p90 stop-status sync ≤ 60 s.
3. **Safety trigger:** the staleness flag fires in 100% of tests where a device is offline for more than 2 min, with 0 stale stops shown as "In progress". As a check that the workaround is going away, WhatsApp route-change messages per pilot account drop ≥ 50% by pilot week 8 against the CS lead's pre-pilot baseline (counted during build week 1).

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

**Prototype:** [`04-roadmap/prototype.html`](prototype.html), a single self-contained file. Open it in any browser.

It demonstrates the Two-Way Live Sync core loop. A Dispatcher reassigns stops, both affected drivers get a push alert (the one losing stops is told which stop moved and to whom), and the board confirms the change only once both have opened it (no WhatsApp, no call). A Delivered/Failed tap reaches the board in seconds, an offline driver triggers the honest **Last synced X min ago / Unconfirmed** flag instead of a stale "In progress", and a delivery tapped in a dead zone is saved on the phone, survives the app being closed, and reaches the board with its original time once signal returns (M6).
