# PRD & Prototype Sprint (Module 4)

## Pick & scope with MoSCoW
- **The “Now” feature I’m scoping (name + one-line core description):** B6: Driver Alert Notifications. Directly attacks the Moment of Misery by alerting drivers on live route changes, cutting emergency WhatsApp and recovery calls.
- **My finalized Must-Haves (after overriding the AI):** 1. Sub-30-Second Push Trigger on Live Route Edits

- Requirement: Bypass the existing 8–15 minute sync queue. Saving a live route modification (stop added, removed, reordered, or time-window changed) immediately fires an OS-level push notification to the assigned driver's device.

- Anchor link: Directly eliminates the silent 8–15 minute black hole that forces emergency WhatsApp messages.

2 Forced Route Sync on Notification Delivery / Tap

- Requirement: Pair the push alert with a data-refresh trigger (and force-pull on notification tap) so the driver's app immediately loads the new stop sequence.

- Anchor link: A push notification that opens a stale route destroys trust and guarantees a 20-minute recovery call.

3 Actionable Change Summary in the Push Payload

- Requirement: Display the specific route change right on the lock screen (e.g., "Route Updated: Stop #4 moved to Stop #2 — Tap to refresh") instead of a generic "Route changed" message.

- Anchor link: Prevents the driver from executing a stale stop before opening the app.

4 One-Tap Driver Acknowledgment & Live Dispatcher Status Badge

- Requirement: Give the driver a single "Acknowledge Update" button upon opening the refreshed route, and display a minimal inline status indicator (Sent → Acknowledged) next to the route edit on the dispatcher's console.

- Anchor link: Without confirmation that the driver actually saw the change, the dispatcher will still pick up the phone "just to be sure."

5 Immediate Delivery-Failure Flag

- Requirement: If the push fails to send (device offline, token expired, or notifications disabled), surface a clear inline warning on the dispatcher's console within 60 seconds.

- Anchor link: Tells the dispatcher immediately when a phone call is genuinely required rather than letting them assume the route update landed.
- **What I demoted from Must → Should/Won’t, and why:** Nothing

## Generate your Simplified PRD
- **One thing my PRD makes explicit that a vague brief would have missed:** _(not filled in)_

## Prompt-to-prototype sprint
- **Where did the prototype reveal a gap in my PRD logic? (what I had to update):** Yes, I have nothing to update
- **My prototype, as a link or a screenshot (publish or share from your tool; in Lovable that is Share → Share Preview, in Bolt Publish → Web. No share URL? Screenshot the working flow):** https://lovable.dev/preview/5R68QvPGouth2TWQFFSdBcLWYkGMv7Fi
