# Feature Roadmap, Module 4 · RouteLogic Velocity

**Team:** 2 engineers + 1 designer + 1 CS lead

## Strategic anchors
- **Persona:** Persona 1: The Live Fleet Dispatcher Role: A frontline operations coordinator responsible for monitoring active fleets, resolving mid-shift exceptions, and keeping dozens of time-sensitive deliveries on schedule.
- **Primary metric:** CSAT score for Scheduling feature + Shift Scheduling Module adoption
- **Moment of misery:** During an urgent delivery emergency, the dispatcher faces a noisy, reporting-heavy console where driver status updates lag by 20 to 60 minutes, leaving completed stops falsely marked as "in progress." When they attempt a live route modification inside RouteLogic, the change takes 8 to 15 minutes to reach the driver's device and triggers no push notification, forcing the dispatcher to abandon the platform and run active emergency dispatch over WhatsApp and 20-minute recovery phone calls so drivers don't execute stale routes.
- **Guardrail:** Coordinator NPS

## Scoring
| Feature | Value | Effort | Quadrant | Decision | Rationale |
|---|---|---|---|---|---|
| B1 One-Click Compliance Checklist | 4 | 3 | Major Project | Now | Reclaims admin time for marginal Coordinator NPS lift, but ignores live scheduling emergencies and consumes backend mapping effort across 3 accounts. |
| B2 Smart Daily Report Auto-Fill | 1 | 4 | Time Sinker | Cut | Doubles down on the reporting-heavy bloat the persona resents while burning both engineers on AI accuracy and edge cases. |
| B3 Shift Handoff Wizard | 3 | 2 | Fill-In | Later | Modestly supports Shift Scheduling Module adoption and Coordinator NPS at shift boundaries, but does not fix mid-shift emergency lag. |
| B4 Mobile-First Coordinator Dashboard | 3 | 5 | Time Sinker | Cut | Impossible to ship in 4 weeks with 2 engineers, and putting a mobile wrapper on 20–60 minute stale data still drives dispatchers to WhatsApp. |
| B5 Step Progress Indicator | 2 | 1 | Fill-In | Later | Cheap UI polish that slightly softens console noise, but delivers zero relief during a live route modification emergency. |
| B6 Driver Alert Notifications | 5 | 2 | Quick Win | Now | Directly attacks the Moment of Misery by alerting drivers on live route changes, cutting emergency WhatsApp and recovery calls. |
| B7 Contextual AI ETA Display | 2 | 3 | Time Sinker | Cut | Surfacing predictive ETAs on top of 20–60 minute stale stop statuses erodes trust and adds console noise—explaining its 11% adoption. |
| B8 Fleet Analytics Manager View | 1 | 4 | Time Sinker | Cut | Built for executives and Sales demos rather than the Live Fleet Dispatcher, delivering zero lift to Scheduling CSAT or Coordinator NPS. |
| B9 Compliance Audit Trail Export | 1 | 2 | Fill-In | Later | Regulatory and Sales checkbox with zero relevance to live dispatch exceptions, Scheduling CSAT, or Coordinator NPS. |
| B10 In-App Coordinator Training | 3 | 2 | Fill-In | Later | Helps new hires adopt the Shift Scheduling Module with CS-led effort, though it cannot stop experienced dispatchers from fleeing to WhatsApp. |

## Roadmap
### NOW, Pilot (4 weeks, 3 accounts)
- **B1 One-Click Compliance Checklist**, Reclaims admin time for marginal Coordinator NPS lift, but ignores live scheduling emergencies and consumes backend mapping effort across 3 accounts.
- **B6 Driver Alert Notifications**, Directly attacks the Moment of Misery by alerting drivers on live route changes, cutting emergency WhatsApp and recovery calls.

### NEXT, GA Release (weeks 5-8)
- _(none)_

### LATER, backlog
- **B3 Shift Handoff Wizard**, Modestly supports Shift Scheduling Module adoption and Coordinator NPS at shift boundaries, but does not fix mid-shift emergency lag.
- **B5 Step Progress Indicator**, Cheap UI polish that slightly softens console noise, but delivers zero relief during a live route modification emergency.
- **B9 Compliance Audit Trail Export**, Regulatory and Sales checkbox with zero relevance to live dispatch exceptions, Scheduling CSAT, or Coordinator NPS.
- **B10 In-App Coordinator Training**, Helps new hires adopt the Shift Scheduling Module with CS-led effort, though it cannot stop experienced dispatchers from fleeing to WhatsApp.

### ✂ Cut List
- **B2 Smart Daily Report Auto-Fill**, Doubles down on the reporting-heavy bloat the persona resents while burning both engineers on AI accuracy and edge cases.
- **B4 Mobile-First Coordinator Dashboard**, Impossible to ship in 4 weeks with 2 engineers, and putting a mobile wrapper on 20–60 minute stale data still drives dispatchers to WhatsApp.
- **B7 Contextual AI ETA Display**, Surfacing predictive ETAs on top of 20–60 minute stale stop statuses erodes trust and adds console noise—explaining its 11% adoption.
- **B8 Fleet Analytics Manager View**, Built for executives and Sales demos rather than the Live Fleet Dispatcher, delivering zero lift to Scheduling CSAT or Coordinator NPS.
roadmap-prd-prototype.md…]()
