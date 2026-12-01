[competitive-and-journey.md](https://github.com/user-attachments/files/35683791/competitive-and-journey.md)
# Competitive Analysis & Journey Map (Module 2)

## Responses
- **Role, who are you solving for? (the specific user segment or profile):** Persona 1: The Live Fleet Dispatcher
Role: A frontline operations coordinator responsible for monitoring active fleets, resolving mid-shift exceptions, and keeping dozens of time-sensitive deliveries on schedule.
- **Goal, what is this user ultimately trying to achieve?:** To spot stalled routes immediately and push urgent stop reassignments to drivers in seconds without ever leaving the dispatch console.
- **Friction, the main barrier (moment of misery) stopping them from succeeding:** During an urgent delivery emergency, the dispatcher faces a noisy, reporting-heavy console where driver status updates lag by 20 to 60 minutes, leaving completed stops falsely marked as "in progress." When they attempt a live route modification inside RouteLogic, the change takes 8 to 15 minutes to reach the driver's device and triggers no push notification, forcing the dispatcher to abandon the platform and run active emergency dispatch over WhatsApp and 20-minute recovery phone calls so drivers don't execute stale routes.
- **External tools, the outside platforms or tools the user is forced to use:** During an urgent delivery emergency, The Live Fleet Dispatcher bypasses RouteLogic's cluttered, lagging console by stitching together a "shadow dispatch stack" made of WhatsApp, SMS text messaging, direct voice phone calls, and manual manifest reconstruction (referencing drivers' morning screenshots or paper manifests).
- **The process, the 3 to 5 manual steps the user takes to get the job done:** 1. Abandon the Live Console: Confronted with enterprise reporting clutter and driver statuses that lag by 20 to 60 minutes, the dispatcher stops trusting RouteLogic's "In Progress" indicators and minimizes the dispatch board.

2. Audit Fleet Reality via WhatsApp & SMS: Because drivers also bypass RouteLogic's 3-screen delivery flow by texting completions, the dispatcher scans incoming SMS messages and pings drivers in WhatsApp group chats to verify who is actually stalled and which stops are already done.

3. Run Triage Over 20-Minute Recovery Calls: When a high-volume driver's Android 12/13 app crashes past 40 stops and wipes their stop list, the dispatcher gets pulled onto a 20-minute phone call to trigger a manual server reload and verbally cross-check remaining deliveries against the driver's paper manifest or morning screenshots.

4. Execute Shadow Reassignments in WhatsApp: Knowing a RouteLogic reassignment takes 8 to 15 minutes to propagate and sends no push notification, the dispatcher copies the urgent stop details and pastes them directly into a WhatsApp message to an available driver so they don't execute a stale route.

5. Reconcile After the Shift (or Leave Data Broken): Once the rush subsides, the dispatcher either manually re-enters the off-platform changes into RouteLogic to salvage end-of-day records or leaves the system permanently out of sync.
- **Core frustration, the exact moment the process feels most “broken”:** During a live delivery emergency, the dispatcher fights through a cluttered, reporting-heavy console to push an urgent mid-route reassignment—only to realize they are flying blind. The live board is already 20 to 60 minutes behind reality, and the urgent route change they just submitted vanishes into an 8-to-15-minute delay with no push alert to the driver. At that exact second, RouteLogic stops functioning as a real-time control tower: the dispatcher has zero confirmation the driver saw the update and knows the driver is actively executing a stale route unless they abandon the platform immediately.
- **The evidence, a specific quote or behavior from the research that proves this:** - Active dispatch abandoned for WhatsApp: Under Delayed Route Reassignments (Critical), route modifications take 8 to 15 minutes to reach drivers and lack push notifications, causing drivers to run stale routes and "pushing logistics teams to run active dispatch through WhatsApp."

- Live fleet board ignored due to false statuses: Under Lagged Dispatcher Dashboard Telemetry (Medium), status updates lag by 20 to 60 minutes, leaving completed stops falsely marked as "in progress" and "eroding dispatcher trust in live fleet boards."

- Emergency workarounds eating 20 minutes at a time: Under Mid-Route Crashes and State Loss (Critical), routes over ~40 stops fatally crash on Android 12/13 and wipe remaining stop lists, "forcing manual server reloads or dispatcher phone calls that cost up to 20 minutes per incident."
- **Your journey map, a shareable link, or the map file you committed (e.g. journey-map.html):** 02-discovery/journey-map.html
