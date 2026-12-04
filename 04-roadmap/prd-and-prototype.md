# PRD & Prototype Sprint

> **Module 4 · Lab 2.** Repo file `04-roadmap/prd-and-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 2 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It deepens the top feature from your `roadmap-prd-prototype.md` and feeds the **Roadmap, PRD & Prototype** slide of your Module 6 deck.

## Responses

- **The "Now" feature I'm scoping (name + one-line core description):** **Two-Way Live Sync (B6 Driver Alert Notifications + B11a Live Stop-Status Sync v1).** A reassigned route reaches the driver as a push alert in under 60 s, and Delivered/Failed stop status reaches the dispatch board in under 60 s, so the Fleet Dispatcher can run the day from RouteLogic instead of the WhatsApp group the team calls "the real system" (UXR-02). Fixes BUG-2044 (8–15 min, no alert) and BUG-2072 (20–60 min status lag).
- **My finalized Must-Haves (after overriding the AI):**
  - **M1** Reassign → push alert within 60 s (p90) to every driver whose route changed: the one gaining stops and the one losing them.
  - **M2** The alert opens the updated route in one tap; for the driver losing stops, it names each removed stop and its new driver.
  - **M3** "Received ✓" = the driver app fetched the updated route version. *Override:* I rejected push-delivery receipts. They're unreliable when the app is in the background on iOS/Android, and a false "not received" sends the Dispatcher back to phoning drivers. An unreliable receipt adds zero value.
  - **M4** Delivered/Failed reaches the board within 60 s (p90), down from 20–60 min.
  - **M5** Staleness flag ("Last synced X min ago", open stops shown as Unconfirmed) after 2 min of silence. *Override:* built from the last-contact time M4 already records, with no new heartbeat service.
  - **M6** Hold & send: a Delivered/Failed tap made with no signal is saved to phone storage with its tap time and sent once there's signal. *Override:* the first version kept taps in memory and asked drivers to keep the app open. I rejected that, and I also rejected making the app run in the background, which can't be enforced on iOS/Android and drains batteries. Phone storage survives app close and phone restart.
- **What I demoted from Must → Should/Won't, and why:**
  - **Escalation for unacknowledged alerts (S1) → Should.** M3 already shows "Sent, not opened", so the Dispatcher can see who to call without an extra feature.
  - **In-app chat (W3) → Won't.** It would rebuild WhatsApp inside RouteLogic instead of removing the need for it.
  - **Long-outage catch-up and complex conflict handling (W1) → Won't (B11 full rollout, Next).** The durable part (taps surviving the app closing) moved *back* into M6 after the prototype showed the cut had left a hole.
  - **B5 Step Progress Indicator → Next.** It isn't part of this PRD. It's held back so the 8-week pilot tests one change and an abandonment drop can be credited to sync.
  - **The compliance checklist (B1) → Next/Later.** It's too high effort to build alongside two-way sync in a 4-week build.
- **One thing my PRD makes explicit that a vague brief would have missed:** the exact meaning of **"Received ✓"** (FR3). A vague brief ("show the dispatcher when the driver gets the route") would likely have produced a push-delivery receipt, which misses many real deliveries while the app is in the background. Routes would sit at "Sent" when the driver already had them, Dispatchers would keep calling drivers, and the board would be wrong again ("I can't trust the board", UXR-09). The PRD defines Received as "the driver app fetched route version N", treats a route staying at Sent as the true state, and never fakes Received, even when push is disabled.
- **Where the prototype revealed a gap in my PRD logic (what I updated):** testing the prototype turned up three gaps, each logged as "Found in prototype" in the decision log:
  1. **Dead-zone deliveries (biggest).** With the offline queue cut (W1), a Delivered tap with no signal had nowhere to go, so the stop stayed Unconfirmed forever and the Dispatcher went back to WhatsApp. I added **M6 / FR9** (saved to phone storage, sent once there's signal, with the original tap time) and narrowed W1.
  2. **The driver losing stops.** A reassignment changes two routes, but FR1 only covered the driver gaining stops. I updated **M1/M2, FR1–FR3** so both drivers are alerted, removed stops are named, and a change is confirmed only when both drivers have it.
  3. **Several alerts in a row.** There was no rule for back-to-back changes. I added **FR10**: one alert per route showing the net change since the driver last opened it, withdrawn if the changes cancel out, with every change tracked until confirmed.
- **My shareable prototype URL:** https://mni-medallia.github.io/pm-final-project/04-roadmap/prototype.html (source: [`04-roadmap/prototype.html`](prototype.html); PRD: `## PRD snippets` in [`roadmap-prd-prototype.md`](roadmap-prd-prototype.md))
