# Driver Alert Notifications, Simplified PRD (RouteLogic)

**Author:** Me · **Status:** Draft · **Target:** High-Fidelity Prototype · **Persona:** The Live Fleet Dispatcher

## 1. The Big Picture
- **Vision:** Eliminate mid-shift emergency WhatsApp threads and 20-minute recovery phone calls by delivering live route modifications to drivers with confirmed acknowledgment in under 30 seconds.
- **Press release:** Today, RouteLogic launches Driver Alert Notifications for our three Velocity pilot accounts, closing the operational blind spot between live dispatch edits and driver execution. Previously, frontline Live Fleet Dispatchers managing urgent mid-shift exceptions faced a noisy, reporting-heavy console where driver statuses lagged by 20 to 60 minutes and live route modifications took 8 to 15 minutes to reach driver devices with zero push alerts—forcing coordinators to abandon RouteLogic for WhatsApp and 20-minute recovery phone calls.

Now, saving a live route modification inside RouteLogic immediately fires an actionable push notification to the assigned driver's device, forces an instant stop-sequence refresh, and returns a one-tap confirmation directly to the dispatcher's console. Dispatchers stay inside the Shift Scheduling Module during peak emergencies, stopping drivers from executing stale routes without picking up the phone.
- **Success metric:** Scheduling feature CSAT (+15 percentage points across the 3 pilot accounts) and Shift Scheduling Module adoption (85% of active pilot shifts managed end-to-end inside RouteLogic without external emergency workarounds).
- **Guardrail:** Coordinator NPS (zero regression during the 4-week pilot; +10 point lift post-pilot as recovery call volume drops).

## 2. The Details
### User stories
- As a Live Fleet Dispatcher, I want saving a mid-shift route modification to immediately trigger an actionable push notification to the assigned driver, so that they see the exact stop change before executing a stale stop.
### Screens to build
- 1. Screen 1 — Entry Point: Live Dispatch Exception Console
- Purpose: Stripped-down active-shift view for resolving a mid-shift delivery emergency without reporting clutter.
- UI Elements: Pilot account header (3-account selector, active driver count), active route stop list showing a flagged stale/delayed stop, inline "Modify Live Route" action panel (reorder stop, edit time window, or remove stop), prototype simulation toggle (Normal Delivery vs. Simulate Offline Device), and primary CTA "Save & Alert Driver".
- 2. Screen 2 — Feature Core: Split-View Live Sync & Driver Push Simulator
- Purpose: Demonstrates the end-to-end sub-30-second loop between the dispatcher's console and the driver's mobile device on a single screen.
- UI Elements:
- Left Pane (Dispatcher Console): Modified route row displaying inline status badge (Sending → Sent or Delivery Failed), live elapsed latency timer (counting from 00:00), and inline driver phone number (revealed only on failure).
- Right Pane (Simulated Driver Mobile Device): Lock-screen push notification banner with structured change summary (e.g., "Route Updated: Stop #4 moved to Stop #2 — Tap to refresh"); tapping transitions the mobile pane to the force-refreshed stop list with a single prominent "Acknowledge Update" button.
- 3. Screen 3 — Success / Confirmation: Confirmed Live Route State
- Purpose: Closes the dispatcher's anxiety loop and proves no WhatsApp or recovery call is needed.
- UI Elements: Updated route row with green Acknowledged badge and exact round-trip time (e.g., Ack in 14s), cleared stale-status warning on the modified stop, subtle confirmation banner ("Driver synced on updated route — no recovery call needed"), and a "Reset Scenario" button to test the offline/failure path.
### Functional requirements
- 1. FR-1 (Sub-30-Second Push Trigger): Saving any live route edit must bypass the legacy 8–15 minute sync queue and trigger a push notification in under 30 seconds (simulated at 2 seconds in the prototype with a visible timer).
- 2. FR-2 (Structured Change Payload): Every push notification must render the exact mutation type (Reordered, Added, Removed, or Time Window Changed) and stop ID; generic alerts like "Route changed" are prohibited.
- 3. FR-3 (Forced Route Refresh on Tap): Opening the push notification must immediately overwrite the driver's local stop sequence and clear any falsely marked "in progress" stops before the driver can interact with the route.
- 4. FR-4 (One-Tap Closed-Loop Acknowledgment): The refreshed driver view must present a single "Acknowledge Update" CTA that transitions the dispatcher's inline console badge from Sent to Acknowledged in under 5 seconds.
- 5. FR-5 (60-Second Failure Detection): If push delivery fails (offline device, expired token, or disabled OS notifications), the dispatcher console must flip the inline badge to Delivery Failed within 60 seconds (simulated at 4 seconds in prototype failure mode) and surface the driver's phone number.
- 6. FR-6 (Inline-Only Console Status): All notification states (Sending, Sent, Acknowledged, Delivery Failed) must render inline on the route row—zero modal popups, separate alert tabs, or reporting widgets.
### Smart behaviors (Situation → Outcome)
- Situation (If...)	System Outcome (Then...)
- Dispatcher saves a live route edit while driver device is online	Bypass sync queue, fire structured push with stop diff, set console badge to Sent, and start live elapsed timer.
- Driver taps the push notification banner	Force-sync the updated stop sequence immediately, highlight the changed stop, and enable the "Acknowledge Update" button.
- Driver taps "Acknowledge Update"	Flip dispatcher console badge to green Acknowledged with round-trip time and stop the elapsed timer.
- Driver device is offline or has OS push permissions disabled	Trigger red Delivery Failed — Call Driver badge within 60 seconds and display the driver's direct phone number inline.
- Dispatcher submits a second route edit before the first is acknowledged	Supersede the first alert, push only the latest canonical stop diff, and reset status to Sent (Updated) so the driver cannot confirm a stale version.
- Status remains Sent without acknowledgment past 3 minutes	Shift badge styling to amber Unacknowledged (3m+) to draw attention without adding modal noise.
### Technical constraints
- - State Management: Use local React useState only (no Redux, Zustand, external state stores, or databases).
- - No External APIs: Do not integrate Firebase/FCM, APNs, Twilio, WebSockets, or backend endpoints; simulate push latency, route sync, and offline failure deterministically with setTimeout and a prototype toggle.
- - No Login or Auth: Boot directly into the pre-loaded Live Fleet Dispatcher console for a pilot account—no sign-in screens, permissions menus, or account setup flows.
- - No Multi-Page Routing: Keep all 3 screens/states within a single interactive view driven by state transitions.

## 3. The Logistics
### Features out
- - Compliance Flag Notifications: Cut from pilot scope; compliance reminders do not trigger emergency WhatsApp dispatch and create alert fatigue for drivers.
- - In-App Two-Way Driver Chat: Explicitly excluded; building a messaging client drains our 2-engineer team and pulls focus from fixing route-sync latency.
- - Fleet-Wide Broadcast Alerts: Dispatchers need surgical alerts for individual affected drivers, not mass announcements.
- - Configurable Alert Rules Engine: Hardcode clean defaults for all 3 pilot accounts; zero notification preference screens.
- - Frontend Alert Analytics Dashboard: Measure pilot latency and acknowledgment rates via backend logs and SQL—do not add reporting bloat to a console the persona already resents.
### Edge cases & safety guard
- - Rapid Sequential Edits: If a dispatcher edits Stop #4 twice within 20 seconds, the system must invalidate version 1 so the driver's acknowledgment always maps strictly to the latest route state.
- - Driver Offline / Dead Zone: Never leave a failed push silently stuck in Sent for 15 minutes; fail loudly within 60 seconds so the dispatcher calls immediately.
- - Stale Screen State on Tap: If the driver's app is already open on a 40-minute-old "in progress" stop, tapping the alert must force-overwrite the local stop list before enabling "Acknowledge Update".
- - Safety & Hallucination Guard: Never optimistically mark a route as Delivered or Acknowledged based on a timer, and never use AI to generate free-text route instructions. Every push payload must be strictly templated from deterministic route-diff fields (Stop ID, Mutation Type, New Position/Time), and Acknowledged may only render after an explicit driver click event.
### Decision log
- 1. Stripped Compliance Flags Out of B6: The original backlog bundled route changes and compliance flags together. Cutting compliance flags keeps our 2 engineers 100% focused on sub-30-second route sync and prevents alert fatigue during the 4-week pilot.
- 2. One-Tap Acknowledgment Over Two-Way Chat: Instead of building an in-app WhatsApp clone, a single "Acknowledge Update" button solves the dispatcher's core uncertainty ("Did the driver see the new stop?") at minimal engineering cost while keeping drivers' hands off keyboards during active shifts.
### Evals
- 1. Payload & Sync Accuracy (100%): 100% of simulated live edits (add, remove, reorder, time-window) display the exact matching stop diff in the driver push payload and force-sync the driver's stop list with zero stale-stop discrepancies.
- 2. End-to-End Time-on-Task (Under 30 Seconds): Dispatcher completes a live route edit, sends the push, and verifies driver acknowledgment in under 30 seconds (replacing 8–15 minutes of blind sync lag and 20-minute recovery phone calls).
- 3. Failure & Safety Trigger Reliability (100%): 100% of simulated offline or push-disabled scenarios surface the Delivery Failed warning within the 60-second SLA (4 seconds in prototype) with zero false-positive Acknowledged states.

## MoSCoW scope
- **Must:** 1. Sub-30-Second Push Trigger on Live Route Edits; - Requirement: Bypass the existing 8–15 minute sync queue. Saving a live route modification (stop added, removed, reordered, or time-window changed) immediately fires an OS-level push notification to the assigned driver's device.; - Anchor link: Directly eliminates the silent 8–15 minute black hole that forces emergency WhatsApp messages.; 2. Forced Route Sync on Notification Delivery / Tap; - Requirement: Pair the push alert with a data-refresh trigger (and force-pull on notification tap) so the driver's app immediately loads the new stop sequence.; - Anchor link: A push notification that opens a stale route destroys trust and guarantees a 20-minute recovery call.; 3. Actionable Change Summary in the Push Payload; - Requirement: Display the specific route change right on the lock screen (e.g., "Route Updated: Stop #4 moved to Stop #2 — Tap to refresh") instead of a generic "Route changed" message.; - Anchor link: Prevents the driver from executing a stale stop before opening the app.; 4. One-Tap Driver Acknowledgment & Live Dispatcher Status Badge; - Requirement: Give the driver a single "Acknowledge Update" button upon opening the refreshed route, and display a minimal inline status indicator (Sent → Acknowledged) next to the route edit on the dispatcher's console.; - Anchor link: Without confirmation that the driver actually saw the change, the dispatcher will still pick up the phone "just to be sure."; 5. Immediate Delivery-Failure Flag; - Requirement: If the push fails to send (device offline, token expired, or notifications disabled), surface a clear inline warning on the dispatcher's console within 60 seconds.; - Anchor link: Tells the dispatcher immediately when a phone call is genuinely required rather than letting them assume the route update landed.
- **Should:** 1. 3-Minute Unacknowledged Escalation Highlight: Visually highlight an unacknowledged route change on the dispatcher's console after 3 minutes so exceptions don't get buried in console noise.; 2. Manual "Resend Alert" Action: Single-click button for the dispatcher to re-ping a driver without making a dummy edit to the route.; 3. Distinct High-Priority Alert Sound: Custom audible chime on the driver's mobile app so route changes stand out from routine OS notifications during active shifts.; 4. Pre-Shift Notification Health Check: Flag drivers across the 3 pilot accounts who have OS push permissions disabled so the CS lead can fix device settings during pilot onboarding.
- **Could:** 1. Short Dispatcher Note on Push: Optional 140-character field (e.g., "Loading dock B closed, use C") appended to the route-change notification.; 2. Automated SMS Fallback: Trigger an SMS if a push remains unacknowledged after 5 minutes (requires vendor setup and per-message cost approvals).; 3. Before/After Stop Diff View: Highlight exact added, removed, or reordered stops inside the driver app for faster scanning.; 4. Shift Alert Activity Log: Lightweight chronological feed of route-change pushes and acknowledgment timestamps per shift.
- **Won't (now):** 1. Compliance Flag Notifications: Although bundled in the original B6 backlog description ("route changes/compliance flags"), compliance alerts do not drive emergency WhatsApp calls and add alert fatigue for drivers. Defer until live route alerts prove Scheduling CSAT lift.; 2. In-App Two-Way Driver Chat: Building a WhatsApp replacement inside RouteLogic will blow up a 2-engineer sprint and pull focus from fixing sync reliability.; 3. Fleet-Wide Broadcast Alerts: Dispatchers need surgical exception alerts for individual affected drivers, not mass announcements.; 4. Configurable Alert Rules Engine: No per-account or per-user notification preference UI during the pilot—hardcode clean defaults for all 3 pilot accounts.; 5. Frontend Alert Analytics Dashboard: Measure push latency, acknowledgment rates, and time-to-ack via backend logs and SQL queries for the pilot review; do not add more reporting bloat to a console the persona already resents.

---
**Builder hook:** Build a working prototype based on this PRD. Use the User Story as the core flow, Functional Requirements as build constraints, and prioritize speed and clarity over visual complexity.
