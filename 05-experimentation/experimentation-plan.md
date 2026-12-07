# Experimentation Plan (Module 5)

## Get your documents ready
- **From M3, your hypothesis sentence:** Based on interviews showing route changes take 8–15 minutes to reach drivers, so the team runs dispatch through WhatsApp, and data showing 69% of coordinators abandon the workflow after Route Assignment, I believe that syncing route changes and stop status in real time for the Fleet Dispatcher will move daily dispatch back into RouteLogic, as measured by a 14-point (≈20% relative) reduction in post-assignment abandonment (69% → 55%). I will protect Manager CSAT on Reporting and Compliance and will make a go/no-go decision after an 8-week pilot.
- **From M3, your primary success metric & guardrail metric:** Primary: the percentage of coordinators that abandon the workflow after Route Assignment reduced from 69% to 55%, a 14-point drop (about 20% relative). Supporting signal: time for a route change to reach the drivers drops from 8-15 minutes (BUG-2044) to under a minute. Guardrail: Manager CSAT on Reporting (4.5) and Compliance (3.9) stays ≥ 3.5.
- **From M4, the feature you scoped in your PRD this is what you're testing:** Two-Way Live Sync (B6 + B11a) : Driver Alert Notifications + Live Stop-Status Sync v1

## Define your experiment parameters
- **Feature under test pull from your M4 PRD:** Two-Way Live Sync (B6 + B11a)
- **Persona pull your M2 persona:** The Fleet Dispatcher (coordinator) uses the dispatch board to assign and reassign routes and track every stop.
- **Expected outcome the behaviour change you expect, from your M3 hypothesis:** Fleet Dispatchers finish route assignment and follow-up inside RouteLogic instead of using WhatsApp.
- **Primary success metric the one number that defines success, from M3:** The percentage of Fleet Dispatchers that abandon the workflow after Route Assignment reduced from 69% to 55%, a 14-point drop (about 20% relative).
- **Baseline rate today's rate of your primary metric, from your M3 data:** 69% of Fleet Dispatchers abandon the workflow after Route Assignment.
- **Guardrail metric & boundary what must not break, and how far it can move before you investigate:** Manager CSAT on Reporting (4.5) and Compliance (3.9) must not fall below the "OK" band (3.5). Managers are the satisfied users, so simplifying the frontline must not break their tools.
- **Minimum Detectable Effect (MDE) the smallest improvement worth shipping, your floor:** MDE: −14 percentage points (69% → 55%), ≈20% relative.
- **Sample size per arm use the calculator in the builder, baseline + MDE:** ~188 coordinators per arm (the unit is the coordinator, because the metric is the % of coordinators who abandon). From the course calculator using the mirror framing: completion 31% → 45% (+14 pts), equivalent to abandonment 69% → 55%; the calculator doesn't accept negative MDEs. The CS lead confirms the coordinator headcount in each arm before launch. If either arm has fewer than 188, the test has less than 80% power, and that is noted at the readout.
- **Traffic split & test duration 50/50 standard · cover ≥ 2 weekly cycles:** Split by account, not by user, because dispatchers and drivers in an account share routes. The 3 pilot accounts get the variant (feature flag on); comparable non-pilot accounts are Control, aiming for a similar number of coordinators in each arm. Duration: 8 weeks after the 4-week build, which covers more than 2 weekly cycles.
- **Significance threshold p < 0.05 is standard, explain any deviation:** p < 0.05, two-sided, 80% power. No deviation from the standard.

## Define your control and variant
- **Control (A) the current experience, reference your M2 moment of misery and M3 funnel/workflow data:** Dispatchers and drivers use WhatsApp for route assignment and communication as they do not trust the board. The dispatcher has become the sync layer. Every change is entered twice, the two copies drift apart, and the board they pay for is the one they trust least. WhatsApp leaves no structured record, so the delivery data that feeds RouteLogic's reporting is wrong or missing. 69% of coordinators abandon after Route Assignment; route changes take 8–15 min with no alert (BUG-2044); stop status lags 20–60 min (BUG-2072); 31 min/day lost to workarounds.
- **Variant (B) your single change, copy the relevant screens & functional requirements from your M4 PRD:** A reassigned route reaches the driver as a push alert in under 60 seconds, and Delivered/Failed stop status reaches the board within 60 s (from 20–60 min), with 'Last synced X min ago' when a driver's phone goes quiet (FR1–FR10).
- **Isolation check, what has NOT changed? list everything identical between arms (app version, recommendation engine, notifications, onboarding). If something changed inadvertently, your test is compromised.:**
  - App builds: same dispatch board and driver app versions. Two-Way Live Sync is behind a feature flag (FR8), off for Control.
  - Dispatch workflow: the route assignment flow, the optimizer (Assign Routes, 8.2 min), and the compliance step (14.6 min) are unchanged. The compliance checklist (B1/B1a), Step Progress Indicator (B5), AI ETA (B7) and mobile dashboard (B4) don't ship during the test.
  - Manager tools: reporting and compliance dashboards are untouched (W6), which protects the CSAT guardrail.
  - Other notifications: all non-route alerts stay as they are.
  - Onboarding and training: no new training (B10 was cut), and WhatsApp isn't banned in either group.
  - Support: the CS lead gives Control accounts the same level of contact, so extra attention doesn't inflate Variant results.
  - Measurement: the same definition of "abandon after Route Assignment", the same event tracking, the same 8-week window, and the same readout date.
  - Release freeze: no other dispatch-board changes ship to either group during the 8 weeks.

## Formalize your hypothesis & shipping criteria
- **Your hypothesis (filled in):** I believe that Two-Way Live Sync (route changes pushed to drivers as an alert in under 60 s, and Delivered/Failed stop status back on the dispatch board in under 60 s) for the Fleet Dispatcher will result in dispatchers running route changes and delivery follow-up inside RouteLogic instead of WhatsApp, as measured by a −14 percentage point (≈20% relative) change in abandonment after Route Assignment (69% → 55%) within an 8-week pilot. We will protect Manager CSAT on Reporting (4.5) and Compliance (3.9) throughout the test.
- **Your shipping criteria (filled in):**
  - We will SHIP if abandonment after Route Assignment drops by ≥ 14 pts (to ≤ 55%) at 95% confidence (p < 0.05), and Manager CSAT on Reporting and Compliance stays ≥ 3.5, after 8 weeks.
  - We will ITERATE if abandonment falls but by less than 14 pts (55–64%): extend 4 weeks and ask dispatchers what still sends them to WhatsApp.
  - We will KILL if abandonment improves by less than 5 pts (stays above 64%) or gets worse. Sync wasn't the main cause, so the next bet is the 14.6-min compliance step.
  - If either CSAT drops below 3.5: switch the feature flag off and Investigate which managers were harmed before deciding.
  - Not a test result: if route changes still take over 60 s to reach drivers, the fix didn't ship as designed. Pause the clock until it does.
  - The read date is fixed at the end of pilot week 8; abandonment results aren't reviewed before this date. Sync speed and Manager CSAT are monitored throughout, only to trigger the pause or flag-off rules above. A pilot week 4 operational check (sync live, route changes reaching Received ✓, tracking complete) can fix delivery issues but never ship, kill or change the feature.
- **Hardest parameter to define, and did it change your hypothesis? quick debrief:** The MDE. I first had to decide whether my target or the smallest-worth-shipping lift was the MDE. My Module 3 decision bands made them the same: −14 pts. Then the course calculator wouldn't accept a negative MDE and returned 145 users per arm for a rise to 83%. I re-ran it as completion 31% → 45% and got ~188. Yes, it changed my hypothesis: I now state the effect explicitly in percentage points with the direction (69% → 55%), and sizing the test showed a 4-week pilot was too short. I moved to an 8-week pilot after a 4-week build.

## Findings & decision _(after running it)_

_____
