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

[gemini-code-1796218674890.html](https://github.com/user-attachments/files/35746093/gemini-code-1796218674890.html)
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>RouteLogic Velocity — Product Roadmap</title>
  <style>
    :root {
      --bg: #f4f6f9;
      --surface: #ffffff;
      --surface-subtle: #f8fafc;
      --border: #e2e8f0;
      --border-strong: #cbd5e1;
      --text-primary: #0f172a;
      --text-secondary: #475569;
      --text-muted: #64748b;

      --brand: #1d4ed8;
      --brand-dark: #1e3a8a;
      --brand-soft: #eff6ff;

      --now-accent: #10b981;
      --now-bg: #ecfdf5;
      --next-accent: #3b82f6;
      --next-bg: #eff6ff;
      --later-accent: #64748b;
      --later-bg: #f1f5f9;
      --cut-accent: #ef4444;
      --cut-bg: #fef2f2;

      --qw-bg: #dcfce7;
      --qw-text: #166534;
      --qw-border: #86efac;

      --mp-bg: #dbeafe;
      --mp-text: #1e40af;
      --mp-border: #93c5fd;

      --fi-bg: #fef3c7;
      --fi-text: #92400e;
      --fi-border: #fcd34d;

      --ts-bg: #fee2e2;
      --ts-text: #991b1b;
      --ts-border: #fca5a5;

      --shadow-sm: 0 1px 2px rgba(15, 23, 42, 0.05);
      --shadow-md: 0 4px 12px rgba(15, 23, 42, 0.08);
      --radius-lg: 12px;
      --radius-md: 8px;
      --radius-sm: 6px;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Inter, Helvetica, Arial, sans-serif;
      background-color: var(--bg);
      color: var(--text-primary);
      line-height: 1.5;
      -webkit-font-smoothing: antialiased;
    }

    /* Header */
    .topbar {
      background: linear-gradient(135deg, #0f172a 0%, #1e293b 100%);
      color: #ffffff;
      padding: 20px 32px;
      border-bottom: 1px solid rgba(255, 255, 255, 0.08);
    }

    .topbar-inner {
      max-width: 1380px;
      margin: 0 auto;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
    }

    .brand-group {
      display: flex;
      align-items: center;
      gap: 14px;
    }

    .brand-mark {
      width: 40px;
      height: 40px;
      border-radius: 10px;
      background: linear-gradient(135deg, #3b82f6, #10b981);
      display: grid;
      place-items: center;
      font-weight: 800;
      font-size: 16px;
      letter-spacing: -0.5px;
      color: #ffffff;
      box-shadow: 0 4px 12px rgba(16, 185, 129, 0.25);
    }

    .brand-title {
      font-size: 20px;
      font-weight: 700;
      letter-spacing: -0.02em;
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .brand-pill {
      font-size: 11px;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      padding: 3px 8px;
      border-radius: 999px;
      background: rgba(59, 130, 246, 0.22);
      color: #93c5fd;
      border: 1px solid rgba(147, 197, 253, 0.25);
    }

    .brand-meta {
      font-size: 13px;
      color: #94a3b8;
      margin-top: 2px;
    }

    .header-stats {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
    }

    .stat-chip {
      background: rgba(255, 255, 255, 0.07);
      border: 1px solid rgba(255, 255, 255, 0.12);
      border-radius: 8px;
      padding: 8px 14px;
      font-size: 12px;
      color: #cbd5e1;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .stat-chip strong {
      color: #ffffff;
      font-weight: 600;
    }

    /* Main container */
    .container {
      max-width: 1380px;
      margin: 0 auto;
      padding: 24px 32px 56px;
    }

    /* Controls bar */
    .controls {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 14px;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius-lg);
      padding: 14px 18px;
      margin-bottom: 24px;
      box-shadow: var(--shadow-sm);
    }

    .controls-left {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
    }

    .filter-label {
      font-size: 12px;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      color: var(--text-muted);
      margin-right: 4px;
    }

    .filter-btn {
      appearance: none;
      border: 1px solid var(--border);
      background: var(--surface-subtle);
      color: var(--text-secondary);
      padding: 6px 12px;
      border-radius: 999px;
      font-size: 12.5px;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .filter-btn:hover {
      border-color: var(--border-strong);
      background: #f1f5f9;
    }

    .filter-btn.active {
      background: var(--text-primary);
      color: #ffffff;
      border-color: var(--text-primary);
    }

    .controls-right {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 10px;
    }

    .search-input {
      border: 1px solid var(--border);
      border-radius: var(--radius-md);
      padding: 7px 12px;
      font-size: 13px;
      color: var(--text-primary);
      width: 230px;
      outline: none;
      transition: border-color 0.15s ease, box-shadow 0.15s ease;
    }

    .search-input:focus {
      border-color: var(--brand);
      box-shadow: 0 0 0 3px rgba(29, 78, 216, 0.12);
    }

    .reset-btn {
      border: 1px solid var(--border);
      background: var(--surface);
      color: var(--text-secondary);
      padding: 7px 12px;
      border-radius: var(--radius-md);
      font-size: 12.5px;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .reset-btn:hover {
      background: #f8fafc;
      color: var(--text-primary);
      border-color: var(--border-strong);
    }

    .drag-hint {
      font-size: 12px;
      color: var(--text-muted);
      margin-bottom: 14px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 8px;
    }

    /* Roadmap Board */
    .board {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 20px;
      align-items: start;
    }

    .lane {
      background: var(--surface-subtle);
      border: 1px solid var(--border);
      border-radius: var(--radius-lg);
      display: flex;
      flex-direction: column;
      min-height: 320px;
      transition: border-color 0.15s ease, background-color 0.15s ease;
    }

    .lane.drag-over {
      border-color: var(--brand);
      background-color: #eff6ff;
      box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.15);
    }

    .lane-header {
      padding: 16px 18px 14px;
      border-bottom: 1px solid var(--border);
      background: var(--surface);
      border-radius: var(--radius-lg) var(--radius-lg) 0 0;
      position: relative;
    }

    .lane-header::before {
      content: "";
      position: absolute;
      top: 0;
      left: 0;
      right: 0;
      height: 4px;
      border-radius: var(--radius-lg) var(--radius-lg) 0 0;
    }

    .lane[data-lane="now"] .lane-header::before { background: var(--now-accent); }
    .lane[data-lane="next"] .lane-header::before { background: var(--next-accent); }
    .lane[data-lane="later"] .lane-header::before { background: var(--later-accent); }

    .lane-title-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
    }

    .lane-name {
      font-size: 15px;
      font-weight: 800;
      letter-spacing: 0.04em;
      text-transform: uppercase;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .lane-dot {
      width: 9px;
      height: 9px;
      border-radius: 50%;
    }

    .lane[data-lane="now"] .lane-dot { background: var(--now-accent); }
    .lane[data-lane="next"] .lane-dot { background: var(--next-accent); }
    .lane[data-lane="later"] .lane-dot { background: var(--later-accent); }

    .lane-count {
      font-size: 12px;
      font-weight: 700;
      padding: 2px 9px;
      border-radius: 999px;
      background: var(--bg);
      color: var(--text-secondary);
      border: 1px solid var(--border);
    }

    .lane-subtitle {
      font-size: 12.5px;
      color: var(--text-muted);
      margin-top: 4px;
      font-weight: 500;
    }

    .lane-body {
      padding: 14px;
      display: flex;
      flex-direction: column;
      gap: 12px;
      flex: 1;
    }

    /* Feature Card */
    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius-md);
      padding: 15px 16px;
      box-shadow: var(--shadow-sm);
      cursor: grab;
      transition: transform 0.14s ease, box-shadow 0.14s ease, border-color 0.14s ease, opacity 0.14s ease;
    }

    .card:hover {
      transform: translateY(-2px);
      box-shadow: var(--shadow-md);
      border-color: var(--border-strong);
    }

    .card:active {
      cursor: grabbing;
    }

    .card.dragging {
      opacity: 0.45;
      transform: scale(0.98);
    }

    .card-top {
      display: flex;
      align-items: flex-start;
      justify-content: space-between;
      gap: 10px;
      margin-bottom: 8px;
    }

    .card-id {
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
      font-size: 11.5px;
      font-weight: 700;
      color: var(--text-muted);
      background: var(--bg);
      border: 1px solid var(--border);
      padding: 2px 7px;
      border-radius: 5px;
      flex-shrink: 0;
    }

    .badge {
      font-size: 11px;
      font-weight: 700;
      padding: 3px 9px;
      border-radius: 999px;
      border: 1px solid transparent;
      white-space: nowrap;
      letter-spacing: 0.02em;
    }

    .badge-quick-win {
      background: var(--qw-bg);
      color: var(--qw-text);
      border-color: var(--qw-border);
    }

    .badge-major-project {
      background: var(--mp-bg);
      color: var(--mp-text);
      border-color: var(--mp-border);
    }

    .badge-fill-in {
      background: var(--fi-bg);
      color: var(--fi-text);
      border-color: var(--fi-border);
    }

    .badge-time-sinker {
      background: var(--ts-bg);
      color: var(--ts-text);
      border-color: var(--ts-border);
    }

    .card-title {
      font-size: 15px;
      font-weight: 700;
      color: var(--text-primary);
      margin-bottom: 6px;
      line-height: 1.35;
    }

    .card-rationale {
      font-size: 13px;
      color: var(--text-secondary);
      line-height: 1.5;
    }

    .card-footer {
      margin-top: 12px;
      padding-top: 10px;
      border-top: 1px dashed var(--border);
      display: flex;
      align-items: center;
      justify-content: space-between;
      font-size: 11.5px;
      color: var(--text-muted);
    }

    .scores {
      display: flex;
      gap: 10px;
    }

    .score-pill {
      font-weight: 600;
      color: var(--text-secondary);
    }

    .move-select {
      font-size: 11.5px;
      padding: 3px 6px;
      border-radius: 5px;
      border: 1px solid var(--border);
      background: var(--surface-subtle);
      color: var(--text-secondary);
      cursor: pointer;
    }

    .empty-state {
      text-align: center;
      padding: 32px 14px;
      font-size: 13px;
      color: var(--text-muted);
      border: 1.5px dashed var(--border-strong);
      border-radius: var(--radius-md);
      background: rgba(255, 255, 255, 0.55);
    }

    /* Cut List Section */
    .cut-section {
      margin-top: 32px;
      background: var(--surface);
      border: 1px solid #fecaca;
      border-radius: var(--radius-lg);
      overflow: hidden;
      box-shadow: var(--shadow-sm);
      transition: border-color 0.15s ease, box-shadow 0.15s ease;
    }

    .cut-section.drag-over {
      border-color: var(--cut-accent);
      box-shadow: 0 0 0 3px rgba(239, 68, 68, 0.15);
    }

    .cut-header {
      background: var(--cut-bg);
      padding: 16px 20px;
      border-bottom: 1px solid #fecaca;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      cursor: pointer;
      user-select: none;
    }

    .cut-header-left {
      display: flex;
      align-items: center;
      gap: 12px;
      flex-wrap: wrap;
    }

    .cut-title {
      font-size: 15px;
      font-weight: 800;
      text-transform: uppercase;
      letter-spacing: 0.04em;
      color: #991b1b;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .cut-subtitle {
      font-size: 13px;
      color: #b91c1c;
    }

    .cut-toggle {
      font-size: 12.5px;
      font-weight: 600;
      color: #991b1b;
      background: #ffffff;
      border: 1px solid #fca5a5;
      padding: 5px 11px;
      border-radius: 6px;
      cursor: pointer;
    }

    .cut-grid {
      padding: 18px 20px 20px;
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 14px;
      background: #fffafa;
    }

    .cut-grid.collapsed {
      display: none;
    }

    .cut-grid .card {
      border-color: #fecaca;
      background: #ffffff;
    }

    .cut-grid .card-title {
      color: #334155;
    }

    /* Responsive */
    @media (max-width: 1040px) {
      .board {
        grid-template-columns: 1fr;
      }
      .lane {
        min-height: auto;
      }
      .cut-grid {
        grid-template-columns: 1fr;
      }
    }

    @media (max-width: 640px) {
      .topbar, .container {
        padding-left: 16px;
        padding-right: 16px;
      }
      .search-input {
        width: 100%;
      }
    }
  </style>
</head>
<body>

  <header class="topbar">
    <div class="topbar-inner">
      <div class="brand-group">
        <div class="brand-mark">RL</div>
        <div>
          <div class="brand-title">
            RouteLogic Velocity
            <span class="brand-pill">Product Roadmap</span>
          </div>
          <div class="brand-meta">Team: 2 engineers + 1 designer + 1 CS lead · Pilot Horizon: 4 weeks, 3 accounts</div>
        </div>
      </div>
      <div class="header-stats" id="headerStats"></div>
    </div>
  </header>

  <main class="container">
    <section class="controls" aria-label="Roadmap filters">
      <div class="controls-left">
        <span class="filter-label">Quadrant:</span>
        <button class="filter-btn active" data-filter="all">All</button>
        <button class="filter-btn" data-filter="Quick Win">Quick Win</button>
        <button class="filter-btn" data-filter="Major Project">Major Project</button>
        <button class="filter-btn" data-filter="Fill-In">Fill-In</button>
        <button class="filter-btn" data-filter="Time Sinker">Time Sinker</button>
      </div>
      <div class="controls-right">
        <input
          type="search"
          id="searchInput"
          class="search-input"
          placeholder="Search features or rationale..."
          aria-label="Search features"
        />
        <button class="reset-btn" id="resetBtn" title="Restore finalized prioritization">Reset Order</button>
      </div>
    </section>

    <div class="drag-hint">
      <span>Drag and drop cards across lanes or use the move selector to explore scope trade-offs.</span>
      <span id="visibleCount"></span>
    </div>

    <section class="board" aria-label="Roadmap lanes">
      <div class="lane" data-lane="now">
        <div class="lane-header">
          <div class="lane-title-row">
            <h2 class="lane-name"><span class="lane-dot"></span>NOW</h2>
            <span class="lane-count" data-count="now">0</span>
          </div>
          <div class="lane-subtitle">Pilot (4 weeks, 3 accounts)</div>
        </div>
        <div class="lane-body" data-dropzone="now"></div>
      </div>

      <div class="lane" data-lane="next">
        <div class="lane-header">
          <div class="lane-title-row">
            <h2 class="lane-name"><span class="lane-dot"></span>NEXT</h2>
            <span class="lane-count" data-count="next">0</span>
          </div>
          <div class="lane-subtitle">GA Release (weeks 5–8)</div>
        </div>
        <div class="lane-body" data-dropzone="next"></div>
      </div>

      <div class="lane" data-lane="later">
        <div class="lane-header">
          <div class="lane-title-row">
            <h2 class="lane-name"><span class="lane-dot"></span>LATER</h2>
            <span class="lane-count" data-count="later">0</span>
          </div>
          <div class="lane-subtitle">Backlog</div>
        </div>
        <div class="lane-body" data-dropzone="later"></div>
      </div>
    </section>

    <section class="cut-section" data-lane="cut" aria-label="Cut List">
      <div class="cut-header" id="cutHeader">
        <div class="cut-header-left">
          <h2 class="cut-title">Cut List <span class="lane-count" data-count="cut">0</span></h2>
          <span class="cut-subtitle">Explicitly deprioritized to protect pilot focus and engineering capacity</span>
        </div>
        <button class="cut-toggle" id="cutToggle" type="button">Hide</button>
      </div>
      <div class="cut-grid" id="cutGrid" data-dropzone="cut"></div>
    </section>
  </main>

  <script>
    const INITIAL_FEATURES = [
      {
        id: "B1",
        name: "One-Click Compliance Checklist",
        rationale: "Reclaims admin time for marginal Coordinator NPS lift, but ignores live scheduling emergencies and consumes backend mapping effort across 3 accounts.",
        quadrant: "Major Project",
        value: 4,
        effort: 3,
        lane: "now"
      },
      {
        id: "B6",
        name: "Driver Alert Notifications",
        rationale: "Directly attacks the Moment of Misery by alerting drivers on live route changes, cutting emergency WhatsApp and recovery calls.",
        quadrant: "Quick Win",
        value: 5,
        effort: 2,
        lane: "now"
      },
      {
        id: "B3",
        name: "Shift Handoff Wizard",
        rationale: "Modestly supports Shift Scheduling Module adoption and Coordinator NPS at shift boundaries, but does not fix mid-shift emergency lag.",
        quadrant: "Fill-In",
        value: 3,
        effort: 2,
        lane: "later"
      },
      {
        id: "B5",
        name: "Step Progress Indicator",
        rationale: "Cheap UI polish that slightly softens console noise, but delivers zero relief during a live route modification emergency.",
        quadrant: "Fill-In",
        value: 2,
        effort: 1,
        lane: "later"
      },
      {
        id: "B9",
        name: "Compliance Audit Trail Export",
        rationale: "Regulatory and Sales checkbox with zero relevance to live dispatch exceptions, Scheduling CSAT, or Coordinator NPS.",
        quadrant: "Fill-In",
        value: 1,
        effort: 2,
        lane: "later"
      },
      {
        id: "B10",
        name: "In-App Coordinator Training",
        rationale: "Helps new hires adopt the Shift Scheduling Module with CS-led effort, though it cannot stop experienced dispatchers from fleeing to WhatsApp.",
        quadrant: "Fill-In",
        value: 3,
        effort: 2,
        lane: "later"
      },
      {
        id: "B2",
        name: "Smart Daily Report Auto-Fill",
        rationale: "Doubles down on the reporting-heavy bloat the persona resents while burning both engineers on AI accuracy and edge cases.",
        quadrant: "Time Sinker",
        value: 1,
        effort: 4,
        lane: "cut"
      },
      {
        id: "B4",
        name: "Mobile-First Coordinator Dashboard",
        rationale: "Impossible to ship in 4 weeks with 2 engineers, and putting a mobile wrapper on 20–60 minute stale data still drives dispatchers to WhatsApp.",
        quadrant: "Time Sinker",
        value: 3,
        effort: 5,
        lane: "cut"
      },
      {
        id: "B7",
        name: "Contextual AI ETA Display",
        rationale: "Surfacing predictive ETAs on top of 20–60 minute stale stop statuses erodes trust and adds console noise—explaining its 11% adoption.",
        quadrant: "Time Sinker",
        value: 2,
        effort: 3,
        lane: "cut"
      },
      {
        id: "B8",
        name: "Fleet Analytics Manager View",
        rationale: "Built for executives and Sales demos rather than the Live Fleet Dispatcher, delivering zero lift to Scheduling CSAT or Coordinator NPS.",
        quadrant: "Time Sinker",
        value: 1,
        effort: 4,
        lane: "cut"
      }
    ];

    let features = structuredClone(INITIAL_FEATURES);
    let activeQuadrant = "all";
    let searchQuery = "";
    let draggedId = null;

    const LANE_LABELS = {
      now: "NOW (Pilot)",
      next: "NEXT (GA)",
      later: "LATER (Backlog)",
      cut: "Cut List"
    };

    function badgeClass(quadrant) {
      switch (quadrant) {
        case "Quick Win": return "badge-quick-win";
        case "Major Project": return "badge-major-project";
        case "Fill-In": return "badge-fill-in";
        default: return "badge-time-sinker";
      }
    }

    function matchesFilters(item) {
      const qMatch = activeQuadrant === "all" || item.quadrant === activeQuadrant;
      const text = `${item.id} ${item.name} ${item.rationale} ${item.quadrant}`.toLowerCase();
      const sMatch = !searchQuery || text.includes(searchQuery.toLowerCase());
      return qMatch && sMatch;
    }

    function createCardElement(item) {
      const card = document.createElement("article");
      card.className = "card";
      card.draggable = true;
      card.dataset.id = item.id;

      card.innerHTML = `
        <div class="card-top">
          <span class="card-id">${item.id}</span>
          <span class="badge ${badgeClass(item.quadrant)}">${item.quadrant}</span>
        </div>
        <h3 class="card-title">${item.name}</h3>
        <p class="card-rationale">${item.rationale}</p>
        <div class="card-footer">
          <div class="scores">
            <span class="score-pill">Value: ${item.value}/5</span>
            <span class="score-pill">Effort: ${item.effort}/5</span>
          </div>
          <select class="move-select" aria-label="Move ${item.id} to lane">
            ${Object.entries(LANE_LABELS)
              .map(([key, label]) => `<option value="${key}" ${item.lane === key ? "selected" : ""}>${label}</option>`)
              .join("")}
          </select>
        </div>
      `;

      card.addEventListener("dragstart", (e) => {
        draggedId = item.id;
        card.classList.add("dragging");
        e.dataTransfer.effectAllowed = "move";
        e.dataTransfer.setData("text/plain", item.id);
      });

      card.addEventListener("dragend", () => {
        draggedId = null;
        card.classList.remove("dragging");
        document.querySelectorAll(".drag-over").forEach((el) => el.classList.remove("drag-over"));
      });

      const select = card.querySelector(".move-select");
      select.addEventListener("change", (e) => {
        moveFeature(item.id, e.target.value);
      });

      return card;
    }

    function moveFeature(id, targetLane) {
      const feature = features.find((f) => f.id === id);
      if (feature && feature.lane !== targetLane) {
        feature.lane = targetLane;
        render();
      }
    }

    function render() {
      const lanes = ["now", "next", "later", "cut"];
      let totalVisible = 0;

      lanes.forEach((laneKey) => {
        const dropzone = document.querySelector(`[data-dropzone="${laneKey}"]`);
        const countEl = document.querySelector(`[data-count="${laneKey}"]`);
        const laneItems = features.filter((f) => f.lane === laneKey && matchesFilters(f));
        const allLaneItems = features.filter((f) => f.lane === laneKey);

        totalVisible += laneItems.length;
        countEl.textContent = laneItems.length === allLaneItems.length
          ? `${allLaneItems.length}`
          : `${laneItems.length}/${allLaneItems.length}`;

        dropzone.innerHTML = "";
        if (laneItems.length === 0) {
          const empty = document.createElement("div");
          empty.className = "empty-state";
          empty.textContent = allLaneItems.length === 0
            ? "No features scheduled — drop a card here"
            : "No matching features in this lane";
          dropzone.appendChild(empty);
        } else {
          laneItems.forEach((item) => dropzone.appendChild(createCardElement(item)));
        }
      });

      document.getElementById("visibleCount").textContent =
        `Showing ${totalVisible} of ${features.length} features`;

      const nowCount = features.filter((f) => f.lane === "now").length;
      const nextCount = features.filter((f) => f.lane === "next").length;
      const laterCount = features.filter((f) => f.lane === "later").length;
      const cutCount = features.filter((f) => f.lane === "cut").length;

      document.getElementById("headerStats").innerHTML = `
        <div class="stat-chip">NOW <strong>${nowCount}</strong></div>
        <div class="stat-chip">NEXT <strong>${nextCount}</strong></div>
        <div class="stat-chip">LATER <strong>${laterCount}</strong></div>
        <div class="stat-chip">CUT <strong>${cutCount}</strong></div>
      `;
    }

    // Drag and drop wiring for lanes and cut list
    document.querySelectorAll("[data-lane]").forEach((container) => {
      const laneKey = container.dataset.lane;

      container.addEventListener("dragover", (e) => {
        e.preventDefault();
        e.dataTransfer.dropEffect = "move";
        container.classList.add("drag-over");
      });

      container.addEventListener("dragleave", (e) => {
        if (!container.contains(e.relatedTarget)) {
          container.classList.remove("drag-over");
        }
      });

      container.addEventListener("drop", (e) => {
        e.preventDefault();
        container.classList.remove("drag-over");
        const id = draggedId || e.dataTransfer.getData("text/plain");
        if (id) moveFeature(id, laneKey);
      });
    });

    // Quadrant filter buttons
    document.querySelectorAll(".filter-btn").forEach((btn) => {
      btn.addEventListener("click", () => {
        document.querySelectorAll(".filter-btn").forEach((b) => b.classList.remove("active"));
        btn.classList.add("active");
        activeQuadrant = btn.dataset.filter;
        render();
      });
    });

    // Search filter
    document.getElementById("searchInput").addEventListener("input", (e) => {
      searchQuery = e.target.value.trim();
      render();
    });

    // Reset button
    document.getElementById("resetBtn").addEventListener("click", () => {
      features = structuredClone(INITIAL_FEATURES);
      activeQuadrant = "all";
      searchQuery = "";
      document.getElementById("searchInput").value = "";
      document.querySelectorAll(".filter-btn").forEach((b) => {
        b.classList.toggle("active", b.dataset.filter === "all");
      });
      render();
    });

    // Collapsible Cut List
    const cutGrid = document.getElementById("cutGrid");
    const cutToggle = document.getElementById("cutToggle");
    document.getElementById("cutHeader").addEventListener("click", () => {
      const collapsed = cutGrid.classList.toggle("collapsed");
      cutToggle.textContent = collapsed ? "Show" : "Hide";
    });

    render();
  </script>
</body>
</html>
