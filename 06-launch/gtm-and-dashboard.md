# GTM Launch Plan, RouteLogic (B2B)

| Field | Value |
|---|---|
| Feature | Driver Alert Notifications. Directly attacks the Moment of Misery by alerting drivers on live route changes, cutting emergency WhatsApp and recovery calls. |
| Goal | Engagement |
| Launch tier | M, Targeted |

## Goal & Audience
- **Goal:** Engagement, Engagement is the right goal right now because RouteLogic's immediate threat is losing existing enterprise customers—not failing to attract new ones. Dispatchers already have accounts and log in daily, yet console clutter and friction drive them off-platform into WhatsApp during urgent emergencies
- **Target audience:** Existing Frontline Operations Coordinators (Live Fleet Dispatchers)

## Launch Tier
- **M, Targeted**, Tier M (Targeted) is justified because reach is focused on existing dispatchers (specifically the 58% abandoning the app before Shift Scheduling), revenue impact is high due to an at-risk anchor customer testing a rival, and staying silent would fail to break entrenched WhatsApp workarounds before renewal.

## Channels
1. **Owned: In-App Contextual Nudges (Owned): Intercepts the exact 58% of dispatchers right at the compliance-check drop-off point—showing them the decluttered "Live Shift" toggle and Shift Scheduling workflow at the exact moment they usually flee to WhatsApp.**
2. **Owned: Customer Success & Targeted Lifecycle Email (Owned): Reaches Fleet Managers and shift leads at our at-risk anchor customer and high-abandonment accounts with a guided rollout and direct proof that we fixed live dispatch speed before renewal.**
3. **Earned: Pilot Hub Peer Advocacy (Earned): Turns early pilot dispatchers at the anchor customer into internal champions who share real speed wins across shifts—leveraging peer trust to break entrenched WhatsApp habits organically.**

## Enablement & Assets
- Team Needs: Sales/AM needs a competitive renewal talk track against the faster rival; CS needs a 6-week pilot playbook to move high-abandonment hubs off WhatsApp and track Scheduling CSAT/adoption; Support needs first-contact troubleshooting for Live Shift mode and push alerts.

- Assets to Build: 1-page Competitive Battlecard (Sales/CS), 60-second "Before vs. After" Demo Clip (All Teams), CS Pilot Rollout Playbook with outreach templates (CS), Quick-Start Troubleshooting FAQ (Support), and In-App Post-Compliance Tooltip Copy (Product/CS).

## Ownership, Budget & Timeline
- **Ownership & budget:** Activity / Deliverable	Named Owner	Accountability
Live Shift Feature Rollout & Telemetry	Sofia Lindqvist (Senior PM)	Owns feature flag rollout, post-compliance tooltip copy, and the 6-week Go/No-Go readout.
Push Alerts & Sync Stability Readiness	David Morales (Lead Engineer)	Owns sub-10s delta reassignment sync, driver push alerts, and Android crash-free stability gate.
Competitive Battlecard & 60-Sec Demo	Maya Patel (Product Marketing Manager)	Owns the 1-page Competitive Defense One-Pager and the "Before vs. After" demo clip.
Anchor Pilot, Playbook & Peer Advocacy	Jonas Berg (Lead CSM)	Owns the CS Pilot Playbook, shift-lead walkthroughs, lifecycle emails, and peer champion quotes.
Enterprise Renewal Defense	Claire Dubois (Enterprise AE)	Owns executive renewal briefings with the at-risk anchor account using the battlecard and pilot results.
Support FAQ & Live-Shift Readiness	Samir Haddad (Support Team Lead)	Owns the 1-page Troubleshooting FAQ and ensures first-contact resolution for live-shift tickets.
- **Timeline:** Phase	Timing	Key Sequence of Work	Exit Gate / Target Signal
Phase 1: Beta (Anchor Customer Pilot)	Weeks 1–2	
• David & Sofia enable Live Shift mode + push alerts for 1–2 regional hubs at the at-risk anchor account.


• Jonas runs 15-min shift-lead walkthroughs and collects early speed wins.


• Samir stress-tests the Support FAQ against real emergency tickets.


• Maya captures pilot clips and quotes from 2–3 early dispatcher champions.

Crash-free Android rate >99.5%, reassignment sync <10s, and confirmed <40s emergency triage in live shifts.
Phase 2: Launch Moment (Targeted Tier M Rollout)	Weeks 3–4	
• Sofia activates Live Shift mode and post-compliance in-app nudges for all remaining anchor hubs and high-abandonment accounts (the 58% non-adopters).


• Jonas sends the targeted CS lifecycle email featuring pilot peer quotes and the 60-sec demo clip.


• Claire briefs anchor executives using Maya's Competitive Battlecard and Phase 1 speed proof.

100% of target accounts enabled; CS walkthroughs completed across top at-risk hubs; Support first-contact resolution >85%.
Phase 3: Post-Launch (6-Week Measurement & Go/No-Go)	Weeks 5–10 (6-week decision window post-launch)	
• Sofia tracks weekly post-compliance drop-offs, Shift Scheduling adoption, Scheduling CSAT, and Coordinator NPS.


• Jonas runs bi-weekly check-ins with hubs still defaulting to WhatsApp and feeds friction back to Product.


• Sofia leads the Week 10 Go/No-Go Review to scale, iterate, or pivot.

Proceed Threshold: Scheduling CSAT ≥ 3.25 (+25% from 2.6), Shift Scheduling adoption ≥ 52.5% (+25% from 42%), and Coordinator NPS held flat or improved.

## Success Metrics
- **Metrics:** Success Metric (Matches Engagement)	Target (6-Week Window)	Bad Signal to Watch For	What to Do Next
1. Shift Scheduling Module Adoption	42% → 52.5% (+25%)	High in-app nudge clicks, flat adoption (<45%) = activation-to-value gap (dispatchers tried the cleaner view, still didn't trust it under pressure, and reverted to WhatsApp).	Audit sync latency and driver push-alert reliability; shadow 3 pilot dispatchers live to find where trust broke.
2. Scheduling CSAT Score	2.6 → 3.25 (+25%)	Rising adoption, flat or falling CSAT (≤2.6) = forced compliance without relief (shift leads mandated usage, but friction or lag is still making emergencies painful).	Pause broader rollout; interview dissatisfied coordinators to isolate remaining UX friction before scaling.
3. Post-Compliance Workflow Completion (Drop-off reduction)	Measurable drop in exits between compliance checks and Shift Scheduling	Fewer post-compliance exits, but unchanged WhatsApp/phone escalations = false engagement (coordinators enter the module, then still abandon it the moment a real emergency hits).	Inspect mid-workflow bottlenecks (e.g., reassignment speed or missing "Accepted" receipts) and simplify the handoff.
- **Bad signal to watch for:** Bad signal to watch for:  High in-app nudge clicks, flat Shift Scheduling adoption = trust/value gap (they tried the decluttered view but reverted to WhatsApp during real emergencies).  Rising adoption, flat or falling Scheduling CSAT = forced usage without relief (teams are clicking in due to CS/manager pressure, not because the pain is solved).  Lower post-compliance drop-offs, zero drop in WhatsApp/call escalations = false engagement (coordinators open the module but still flee the app when urgent reassignments hit).
- **Likely post-launch decision:** Most likely post-launch decision: Iterate  What would trigger it: Directional progress that falls just short of the 6-week +25% targets (e.g., Shift Scheduling adoption rises from 42% to ~48% and Scheduling CSAT lifts from 2.6 to ~3.0), paired with feedback that dispatchers stay in RouteLogic for routine shifts but still fall back to WhatsApp on specific edge cases—or that hiding clutter accidentally removed a field power users need, causing a slight dip in Coordinator NPS.
