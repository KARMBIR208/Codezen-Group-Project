## Shastra Hackathon Mangement System 


A secure, responsive, and real-time web application designed to manage hackathon teams, monitor their break durations, and automatically disqualify teams that exceed the permitted break time.

The system provides separate portals for **Administrators, Testers, Judges, and Team Leaders**, ensuring controlled access and efficient hackathon management.

---

## 📌 Project Overview

The Hackathon Management & Break Monitoring System simplifies the management of hackathon participants and their break schedules.

The system allows administrators to register teams, assign and monitor breaks, and manage team records. Team leaders can check their team's break status and remaining time, while judges can access team information and evaluate assigned projects.

The most important feature is the **automatic 2-hour break enforcement mechanism**, which uses server-side timestamps to prevent timer manipulation.

---

## 🎯 Project Objectives

- Automate hackathon team registration and management.
- Provide separate portals according to user roles.
- Monitor team break durations in real time.
- Enforce a maximum break duration of 120 minutes.
- Automatically disqualify teams exceeding the permitted duration.
- Provide judges with a dedicated team evaluation portal.
- Maintain accurate break history and audit records.
- Ensure secure authentication and role-based access.

---

## 👥 User Roles and Portals

### 1. Admin Portal

The administrator has complete control over the hackathon management system.

**Features:**
- Secure administrator login.
- Register and manage hackathon teams.
- Automatically generate unique Team IDs.
- Add team leader and member details.
- Assign and start team breaks.
- Monitor active breaks in real time.
- View remaining break duration.
- Automatically disqualify teams after 120 minutes.
- View completed and disqualified teams.
- Access break history.
- Manually correct records with audit logging.
- Manage system information.

### 2. Tester Portal

The tester is responsible for checking the functionality and reliability of the application.

**Features:**
- Secure tester login.
- Access testing-related dashboard.
- Test team registration functionality.
- Verify break calculations and countdown accuracy.
- Test team status updates.
- Verify automatic disqualification.
- Check role-based access restrictions.
- Test API responses and application workflows.

Testers cannot perform administrator-only operations unless explicitly authorized.

### 3. Judge Portal

The judge portal provides judges with a dedicated interface for accessing hackathon team information and evaluating projects.

**Features:**
- Secure judge login.
- View assigned teams.
- View team IDs and team names.
- Access permitted team and project details.
- Evaluate team projects.
- Submit scores and feedback.
- View submitted evaluations.
- Access only authorized information.

### 4. Team Leader Portal

The team leader portal provides students with access to their team's break information.

**Features:**
- Enter Team ID to access team information.
- View team name and leader details.
- Check current team status.
- View break start time.
- View maximum permitted break duration.
- Monitor live countdown.
- View elapsed and remaining break time.
- Check completed or disqualified status.

---

## ⚙️ Core Features

### 1. Team Registration
- Unique Team ID generation.
- Team name and leader information.
- Multiple team member registration.
- Registration date tracking.
- Active and disqualified team status.

### 2. Break Management
- Maximum break duration: 120 minutes.
- Only administrators can start or complete breaks.
- Server-side timestamp recording.
- One active break session per team.
- Shared break allowance for all team members.
- Persistent countdown even after browser closure.
- Automatic disqualification after the permitted duration.
- Prevention of restarting disqualified teams.

### 3. Real-Time Break Monitoring

- Live countdown timer.
- Automatic remaining-time calculation.
- Server-side time validation.
- Live coordinator dashboard updates.
- Teams sorted by remaining break time in ascending order.

### 4. Judge Evaluation
- Separate judge authentication.
- Assigned team access.
- Project evaluation and scoring.
- Feedback submission.
- Evaluation record management.

### 5. Security
- Password hashing.
- Secure login and session management.
- Role-based access control.
- API authentication and authorization.
- Input validation.
- Rate limiting.
- Environment variable configuration.
- Audit logs for administrative activities.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, HTML5, CSS3, JavaScript |
| Styling | Tailwind CSS |
| Backend | Python, Flask |
| Database | MongoDB |
| Database Integration | PyMongo |
| API | REST API |
| Real-Time Communication | Socket.IO / WebSocket |
| Frontend Hosting | Netlify |
| Backend Hosting | Render |
| Infrastructure | Cloudflare |
| Containerization | Docker |
| Availability Monitoring | UptimeRobot |
| Version Control | Git, GitHub |

*Note: PyMongo is used for Python-MongoDB integration. Mongoose is a Node.js ODM and is not required in this Flask-based architecture.*

---

## 🏗️ System Architecture

The application follows a client-server architecture.

```text
             USERS
               |
    -------------------------
    |       |       |       |
   Admin  Tester  Judge  Team Leader
    |       |       |       |
    -------------------------
               |
        React Frontend
               |
          REST API
               |
         Flask Backend
               |
    -------------------------
    |          |            |
 Authentication Team      Break
              Service   Management
    |          |            |
    -------------------------
               |
          MongoDB
               |
       Real-Time Updates
          Socket.IO
```

---

## 🗄️ Database Architecture

MongoDB is used as the centralized database.

The application maintains the following collections:

| Collection | Purpose |
|---|---|
| users | Admin, tester, judge, and team leader accounts |
| teams | Team registration information |
| team_members | Individual team member details |
| break_sessions | Break start, end, and duration records |
| evaluations | Judge scores and feedback |
| audit_logs | Administrative activity history |

The database uses unique identifiers, references, validation rules, and appropriate indexes to maintain data consistency.

---

## ⏱️ Break Calculation Logic

Maximum permitted break duration:

**120 minutes (2 hours)**

Calculation:

```text
Elapsed Time = Current Server Time - Break Start Time

Remaining Time = 120 Minutes - Elapsed Time
```

The backend is responsible for calculating elapsed time and enforcing the deadline.

When the elapsed time reaches 120 minutes:

- Team status changes to DISQUALIFIED.
- Disqualification timestamp is recorded.
- Disqualification reason is stored.
- The team cannot restart its break.

The countdown displayed on the frontend is only a visual representation. The backend remains the authority for all break calculations.

---

## 📂 Project Folder Structure

```text
hackathon-management/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   │   ├── Admin/
│   │   │   ├── Tester/
│   │   │   ├── Judge/
│   │   │   └── Student/
│   │   ├── services/
│   │   ├── hooks/
│   │   ├── context/
│   │   └── App.jsx
│   └── package.json
│
├── backend/
│   ├── app.py
│   ├── config.py
│   ├── requirements.txt
│   │
│   ├── database/
│   │   └── connection.py
│   │
│   ├── models/
│   │   ├── user.py
│   │   ├── team.py
│   │   ├── break_session.py
│   │   └── evaluation.py
│   │
│   ├── routes/
│   │   ├── auth_routes.py
│   │   ├── team_routes.py
│   │   ├── break_routes.py
│   │   └── judge_routes.py
│   │
│   ├── services/
│   │   ├── break_service.py
│   │   └── disqualification_service.py
│   │
│   └── middleware/
│       └── auth.py
│
├── docker/
├── .env.example
├── .gitignore
├── docker-compose.yml
└── README.md
```

---

## 🔐 Login Credentials Configuration

The application supports separate login credentials for different roles.

Credentials must be configured securely and stored in the database as password hashes.

| Role | Username | Password |
|---|---|---|
| Admin | `admin` | Configure securely |
| Tester | `tester` | Configure securely |
| Judge | Created by Admin | Assigned password |
| Team Leader | Registered account | Assigned password |

**Important:** These are example usernames, not working default accounts. Actual passwords should be created during secure account initialization and must never be committed to GitHub.

---

## 🧪 Testing Requirements

The following test cases must be verified:

1. Admin successfully registers a team.
2. Duplicate Team IDs are rejected.
3. Tester cannot access unauthorized admin operations.
4. Judge can access only authorized team information.
5. Team leader cannot start or modify breaks.
6. Admin successfully starts a team break.
7. All team members share the same break session.
8. Remaining time is calculated correctly.
9. Teams are sorted by remaining break time.
10. Closing the browser does not stop the timer.
11. Reaching 120 minutes triggers disqualification.
12. Refreshing the page does not reset the timer.
13. Disqualified teams cannot restart breaks.
14. One team cannot access another team's private details.
15. Simultaneous requests cannot create duplicate active breaks.
16. Judges can submit project evaluations.

---

## 🚀 Installation and Setup

### Prerequisites

Install the following:

- Python 3.x
- Node.js and npm
- MongoDB
- Git
- Visual Studio Code

### 1. Clone the Repository

```bash
git clone <repository-url>
cd hackathon-management
```

### 2. Backend Setup

```bash
cd backend

python -m venv venv
```

Activate the virtual environment:

Windows:

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Configure the `.env` file with MongoDB credentials and secure application settings.

Run the backend:

```bash
python app.py
```

### 3. Frontend Setup

Open another terminal:

```bash
cd frontend

npm install

npm run dev
```

### 4. Database Setup

- Start MongoDB.
- Configure the MongoDB connection string.
- Initialize the required collections and indexes.
- Create administrator and tester accounts securely.

---

## 🌐 Deployment

| Component | Deployment Platform |
|---|---|
| Frontend | Netlify |
| Backend | Render |
| Database | MongoDB Atlas |
| DNS and Security | Cloudflare |
| Containerization | Docker |
| Uptime Monitoring | UptimeRobot |

Environment variables must be configured securely on the deployment platforms.

---

## 🔮 Future Enhancements

- Advanced judge evaluation and ranking system.
- Hackathon leaderboard.
- Detailed team performance reports.
- Exportable evaluation results.
- Advanced analytics dashboard.
- Multiple hackathon event support.
- Improved real-time monitoring.

---

## 👨‍💻 Project Information

**Project Name:** Hackathon Management & Break Monitoring System

**Project Type:** Full-Stack Web Application

**Primary Objective:** Team management, break monitoring, and automated disqualification.

**Core Technology:** React.js, Python Flask, MongoDB, and Socket.IO.

---

## 📜 License

This project is developed for educational and hackathon management purposes. Licensing and distribution terms can be added according to the project requirements.


index.html:

<!DOCTYPE html>
<html lang="en" data-theme="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Hackathon Management & Break Monitoring — Architecture Diagram</title>
  <link rel="stylesheet" href="styles.css" />
</head>
<body>
  <header class="topbar">
    <div class="brand">
      <span class="brand-dot" aria-hidden="true"></span>
      <div>
        <h1>Hackathon Management Architecture</h1>
        <p class="subtitle">Interactive Block Diagram · 2,000-User Scale · 120-Min Server Enforced Break</p>
      </div>
    </div>

    <div class="controls">
      <div class="control-group" role="group" aria-label="Layer filter">
        <button class="chip active" data-layer="all">All Layers</button>
        <button class="chip" data-layer="clients">Clients</button>
        <button class="chip" data-layer="edge">Edge</button>
        <button class="chip" data-layer="app">App</button>
        <button class="chip" data-layer="worker">Worker</button>
        <button class="chip" data-layer="data">Data</button>
      </div>

      <div class="control-group" role="group" aria-label="Flow presets">
        <button class="btn" id="flow-poll" title="Highlight student & coordinator polling flow">Polling Flow</button>
        <button class="btn" id="flow-break" title="Highlight transactional start/complete break flow">Break Tx Flow</button>
        <button class="btn" id="flow-worker" title="Highlight 5s deadline & email worker flow">Worker Flow</button>
        <button class="btn" id="toggle-anim">Pause Flow</button>
      </div>

      <div class="control-group" role="group" aria-label="Viewport controls">
        <button class="btn icon-btn" id="zoom-out" title="Zoom out">−</button>
        <span class="zoom-readout" id="zoom-readout">100%</span>
        <button class="btn icon-btn" id="zoom-in" title="Zoom in">+</button>
        <button class="btn" id="reset-view">Reset</button>
        <button class="btn" id="theme-toggle">Light</button>
      </div>
    </div>
  </header>

  <main class="workspace">
    <section class="canvas-panel" aria-label="Interactive Architecture Diagram">
      <div class="canvas-hint">
        Click any block to inspect · Drag canvas to pan · Scroll to zoom · Hover edges to trace connections
      </div>

      <div class="viewport" id="viewport">
        <div class="diagram-stage" id="diagram-stage">
          <!-- SVG connections rendered dynamically from node coordinates -->
          <svg id="edges-svg" class="edges-svg" aria-hidden="true">
            <defs>
              <marker id="arrow-default" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
                <path d="M 0 1.5 L 8 5 L 0 8.5 z" class="arrow-path" />
              </marker>
              <marker id="arrow-active" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
                <path d="M 0 1.5 L 8 5 L 0 8.5 z" class="arrow-active" />
              </marker>
            </defs>
            <g id="edges-layer"></g>
          </svg>

          <!-- Tier bands -->
          <div class="tier-band" data-tier="clients" style="top: 24px; height: 132px;">
            <span class="tier-label">1. Clients</span>
          </div>
          <div class="tier-band" data-tier="edge" style="top: 184px; height: 118px;">
            <span class="tier-label">2. Edge &amp; Load Balancing</span>
          </div>
          <div class="tier-band" data-tier="app" style="top: 332px; height: 156px;">
            <span class="tier-label">3. Stateless App Tier (Flask + Gunicorn)</span>
          </div>
          <div class="tier-band" data-tier="data" style="top: 522px; height: 226px;">
            <span class="tier-label">4. Data, Cache &amp; Background Enforcement</span>
          </div>

          <!-- Nodes container -->
          <div id="nodes-layer" class="nodes-layer"></div>
        </div>
      </div>

      <footer class="legend">
        <span><i class="swatch s-poll"></i> Polling / Read</span>
        <span><i class="swatch s-tx"></i> Transactional Write (FOR UPDATE)</span>
        <span><i class="swatch s-worker"></i> Worker / Alerts</span>
        <span><i class="swatch s-cache"></i> Cache / Rate Limit</span>
      </footer>
    </section>

    <aside class="inspector" id="inspector" aria-label="Component Inspector">
      <div class="inspector-header">
        <div>
          <span class="badge" id="insp-layer">SYSTEM</span>
          <h2 id="insp-title">Select a block</h2>
        </div>
        <button class="btn" id="clear-selection">Clear</button>
      </div>

      <p class="insp-summary" id="insp-summary">
        Click any block in the diagram to inspect its responsibilities, endpoints, concurrency rules, and connected services.
      </p>

      <div class="insp-section">
        <h3>Key Details</h3>
        <ul id="insp-specs" class="spec-list"></ul>
      </div>

      <div class="insp-section">
        <h3>Connected Flows</h3>
        <div id="insp-flows" class="flow-list"></div>
      </div>

      <div class="insp-section">
        <h3>Endpoints &amp; Contracts</h3>
        <div id="insp-endpoints" class="endpoint-list"></div>
      </div>
    </aside>
  </main>

  <script src="app.js"></script>
</body>
</html>


style.css:-
:root {
  --bg: #0b1020;
  --surface: #121a30;
  --surface-2: #182340;
  --border: #2a3a63;
  --text: #e6ecf8;
  --muted: #98a8c7;
  --accent: #5ea2ff;
  --accent-2: #34d399;
  --warn: #fbbf24;
  --danger: #f87171;
  --edge-poll: #5ea2ff;
  --edge-tx: #f87171;
  --edge-worker: #fbbf24;
  --edge-cache: #34d399;
  --shadow: 0 10px 28px rgba(0, 0, 0, 0.35);
}

html[data-theme="light"] {
  --bg: #f3f6fb;
  --surface: #ffffff;
  --surface-2: #eef3fa;
  --border: #cfd9ea;
  --text: #132038;
  --muted: #526382;
  --accent: #2563eb;
  --accent-2: #059669;
  --warn: #d97706;
  --danger: #dc2626;
  --edge-poll: #2563eb;
  --edge-tx: #dc2626;
  --edge-worker: #d97706;
  --edge-cache: #059669;
  --shadow: 0 8px 20px rgba(19, 32, 56, 0.08);
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial, sans-serif;
  background: var(--bg);
  color: var(--text);
  height: 100vh;
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.topbar {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  padding: 12px 18px;
  background: var(--surface);
  border-bottom: 1px solid var(--border);
  z-index: 20;
}

.brand {
  display: flex;
  align-items: center;
  gap: 12px;
}

.brand-dot {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: var(--accent-2);
  box-shadow: 0 0 12px var(--accent-2);
}

.topbar h1 {
  margin: 0;
  font-size: 16px;
  font-weight: 700;
}

.subtitle {
  margin: 2px 0 0;
  font-size: 12px;
  color: var(--muted);
}

.controls {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 8px;
}

.control-group {
  display: flex;
  align-items: center;
  gap: 4px;
  background: var(--surface-2);
  padding: 3px;
  border-radius: 8px;
  border: 1px solid var(--border);
}

.btn,
.chip {
  appearance: none;
  border: 1px solid transparent;
  background: transparent;
  color: var(--text);
  font-size: 12px;
  font-weight: 600;
  padding: 5px 10px;
  border-radius: 6px;
  cursor: pointer;
  transition: background 0.15s ease, border-color 0.15s ease, color 0.15s ease;
}

.btn:hover,
.chip:hover {
  background: rgba(94, 162, 255, 0.14);
}

.chip.active,
.btn.active {
  background: var(--accent);
  color: #fff;
}

.icon-btn {
  padding: 5px 9px;
  font-size: 14px;
}

.zoom-readout {
  font-size: 12px;
  color: var(--muted);
  min-width: 44px;
  text-align: center;
  font-variant-numeric: tabular-nums;
}

.workspace {
  flex: 1;
  display: grid;
  grid-template-columns: 1fr 340px;
  min-height: 0;
}

.canvas-panel {
  position: relative;
  display: flex;
  flex-direction: column;
  min-width: 0;
  background:
    radial-gradient(circle at 1px 1px, var(--border) 1px, transparent 0);
  background-size: 24px 24px;
}

.canvas-hint {
  position: absolute;
  top: 12px;
  left: 14px;
  z-index: 10;
  font-size: 11px;
  color: var(--muted);
  background: var(--surface);
  border: 1px solid var(--border);
  padding: 5px 10px;
  border-radius: 999px;
  pointer-events: none;
}

.viewport {
  flex: 1;
  position: relative;
  overflow: hidden;
  cursor: grab;
}

.viewport.dragging {
  cursor: grabbing;
}

.diagram-stage {
  position: relative;
  width: 1120px;
  height: 780px;
  transform-origin: 0 0;
}

.tier-band {
  position: absolute;
  left: 20px;
  right: 20px;
  border: 1px dashed var(--border);
  border-radius: 14px;
  background: rgba(94, 162, 255, 0.03);
  pointer-events: none;
}

.tier-label {
  position: absolute;
  top: -10px;
  left: 16px;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  color: var(--muted);
  background: var(--bg);
  padding: 0 8px;
}

.edges-svg {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
}

.arrow-path {
  fill: var(--muted);
}

.arrow-active {
  fill: var(--accent);
}

.edge-line {
  fill: none;
  stroke-width: 2;
  opacity: 0.55;
  transition: opacity 0.2s ease, stroke-width 0.2s ease;
}

.edge-line.poll { stroke: var(--edge-poll); }
.edge-line.tx { stroke: var(--edge-tx); stroke-dasharray: 6 4; }
.edge-line.worker { stroke: var(--edge-worker); }
.edge-line.cache { stroke: var(--edge-cache); stroke-dasharray: 3 3; }

.edge-line.dimmed {
  opacity: 0.12;
}

.edge-line.highlighted {
  opacity: 1;
  stroke-width: 3.2;
}

.flow-pulse {
  fill: none;
  stroke-width: 3;
  stroke-linecap: round;
  stroke-dasharray: 10 110;
  animation: dashFlow 2.2s linear infinite;
}

.flow-pulse.paused {
  animation-play-state: paused;
}

.flow-pulse.poll { stroke: var(--edge-poll); }
.flow-pulse.tx { stroke: var(--edge-tx); }
.flow-pulse.worker { stroke: var(--edge-worker); }
.flow-pulse.cache { stroke: var(--edge-cache); }

@keyframes dashFlow {
  to {
    stroke-dashoffset: -120;
  }
}

.nodes-layer {
  position: relative;
  width: 100%;
  height: 100%;
}

.node-card {
  position: absolute;
  background: var(--surface);
  border: 1.5px solid var(--border);
  border-radius: 12px;
  padding: 12px 14px;
  box-shadow: var(--shadow);
  cursor: pointer;
  user-select: none;
  transition: transform 0.15s ease, border-color 0.15s ease, opacity 0.2s ease, box-shadow 0.15s ease;
}

.node-card:hover {
  transform: translateY(-2px);
  border-color: var(--accent);
}

.node-card.selected {
  border-color: var(--accent);
  box-shadow: 0 0 0 3px rgba(94, 162, 255, 0.28), var(--shadow);
}

.node-card.dimmed {
  opacity: 0.22;
}

.node-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  margin-bottom: 4px;
}

.node-title {
  font-size: 13px;
  font-weight: 700;
}

.node-tag {
  font-size: 10px;
  font-weight: 700;
  text-transform: uppercase;
  padding: 2px 6px;
  border-radius: 999px;
  background: var(--surface-2);
  color: var(--muted);
  border: 1px solid var(--border);
}

.node-sub {
  font-size: 11.5px;
  color: var(--muted);
  line-height: 1.35;
}

.legend {
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
  padding: 9px 16px;
  background: var(--surface);
  border-top: 1px solid var(--border);
  font-size: 12px;
  color: var(--muted);
}

.legend span {
  display: inline-flex;
  align-items: center;
  gap: 6px;
}

.swatch {
  width: 18px;
  height: 3px;
  border-radius: 2px;
  display: inline-block;
}

.s-poll { background: var(--edge-poll); }
.s-tx { background: var(--edge-tx); }
.s-worker { background: var(--edge-worker); }
.s-cache { background: var(--edge-cache); }

.inspector {
  background: var(--surface);
  border-left: 1px solid var(--border);
  padding: 18px;
  overflow-y: auto;
}

.inspector-header {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 10px;
}

.badge {
  display: inline-block;
  font-size: 10px;
  font-weight: 800;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  padding: 3px 8px;
  border-radius: 999px;
  background: rgba(94, 162, 255, 0.16);
  color: var(--accent);
}

.inspector h2 {
  margin: 6px 0 0;
  font-size: 18px;
}

.insp-summary {
  font-size: 13px;
  line-height: 1.5;
  color: var(--muted);
  margin: 12px 0 18px;
}

.insp-section {
  margin-bottom: 18px;
}

.insp-section h3 {
  margin: 0 0 8px;
  font-size: 11px;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  color: var(--muted);
}

.spec-list {
  margin: 0;
  padding-left: 18px;
  font-size: 12.5px;
  line-height: 1.55;
}

.flow-list,
.endpoint-list {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.flow-item,
.endpoint-item {
  font-size: 12px;
  padding: 8px 10px;
  border-radius: 8px;
  background: var(--surface-2);
  border: 1px solid var(--border);
}

.endpoint-item code {
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 11px;
  color: var(--accent);
}

@media (max-width: 980px) {
  .workspace {
    grid-template-columns: 1fr;
    grid-template-rows: 1fr 290px;
  }
  .inspector {
    border-left: none;
    border-top: 1px solid var(--border);
  }
}




app.js:-
const NODES = [
  // Tier 1: Clients
  {
    id: "students",
    layer: "clients",
    tier: "clients",
    title: "Student Portals",
    tag: "Up to 2,000",
    sub: "No login · Team ID countdown · Polls every 10s (+0–2s jitter)",
    x: 90, y: 54, w: 340, h: 78,
    summary: "Public mobile-friendly portal where teams enter a random Team ID (e.g. HCK-7F3K9Q2M) to view their live server-synced 120-minute countdown.",
    specs: [
      "Local 1s countdown reconciled against server_time & remaining_seconds.",
      "Effective load: ~200 req/s steady (600 req/s load-test target).",
      "Never receives emails, phone numbers, member lists, or other teams."
    ],
    endpoints: [
      "GET /api/breaks/team/{team_id}",
      "GET /api/notifications/{team_id}"
    ]
  },
  {
    id: "coordinators",
    layer: "clients",
    tier: "clients",
    title: "Coordinator Dashboards",
    tag: "Auth + CSRF",
    sub: "Registration, start/complete break, audit log · Polls every 5s",
    x: 610, y: 54, w: 380, h: 78,
    summary: "Authenticated coordinator UI with dark/light theme, KPI cards, search, notification panel, and audited break controls.",
    specs: [
      "Cannot reset timers or remove disqualifications.",
      "~4 req/s from ~20 active coordinators.",
      "Requires CSRF token on POST, PUT, and DELETE."
    ],
    endpoints: [
      "POST /api/auth/login",
      "POST /api/teams",
      "POST /api/breaks/start",
      "POST /api/breaks/complete"
    ]
  },

  // Tier 2: Edge
  {
    id: "nginx",
    layer: "edge",
    tier: "edge",
    title: "Nginx Reverse Proxy & Load Balancer",
    tag: "HTTPS",
    sub: "TLS termination · Round-robin upstream · Per-IP burst protection",
    x: 240, y: 210, w: 620, h: 72,
    summary: "Entry point for all HTTP/HTTPS traffic. Distributes requests across stateless Flask + Gunicorn nodes and enforces edge rate limits.",
    specs: [
      "Enforces HTTPS and sets Secure cookie context in production.",
      "Protects against shared venue-Wi-Fi IP collisions (500 req/s + burst)."
    ],
    endpoints: ["nginx.conf -> upstream flask_app"]
  },

  // Tier 3: Stateless App Servers
  {
    id: "app1",
    layer: "app",
    tier: "app",
    title: "Flask + Gunicorn #1",
    tag: "4 proc × 8 thr",
    sub: "routes/* · services/* · Flask-WTF · Flask-Limiter",
    x: 80, y: 368, w: 280, h: 96,
    summary: "Stateless application server node. Keeps no local session state so horizontal scaling remains straightforward.",
    specs: [
      "DB pool: 8 connections per Gunicorn process.",
      "Checks deadline on every read/complete request."
    ],
    endpoints: ["GET /api/breaks/active", "GET /api/breaks/history"]
  },
  {
    id: "app2",
    layer: "app",
    tier: "app",
    title: "Flask + Gunicorn #2",
    tag: "4 proc × 8 thr",
    sub: "routes/* · services/* · Flask-WTF · Flask-Limiter",
    x: 410, y: 368, w: 280, h: 96,
    summary: "Replica stateless application server sharing Redis sessions, rate limits, and cache keys with peers.",
    specs: [
      "Parameterized SQL queries only.",
      "Role checks enforced server-side on coordinator routes."
    ],
    endpoints: ["PUT /api/teams/{team_id}", "POST /api/notifications/send"]
  },
  {
    id: "app3",
    layer: "app",
    tier: "app",
    title: "Flask + Gunicorn #3",
    tag: "4 proc × 8 thr",
    sub: "routes/* · services/* · Flask-WTF · Flask-Limiter",
    x: 740, y: 368, w: 280, h: 96,
    summary: "Third starting app node (3 × 4 × 8 = 96 pooled DB connections total).",
    specs: [
      "Invalidates Redis team & dashboard keys after commits.",
      "Never uses cached state to authorize break decisions."
    ],
    endpoints: ["DELETE /api/teams/{team_id}", "POST /api/auth/logout"]
  },

  // Tier 4: Data, Cache & Worker
  {
    id: "redis",
    layer: "data",
    tier: "data",
    title: "Redis",
    tag: "Cache & State",
    sub: "team:{id}:status (10s) · dashboard:active (2s) · sessions · limits",
    x: 70, y: 560, w: 285, h: 120,
    summary: "Shared ephemeral store for coordinator sessions, distributed rate-limit counters, and short-TTL read caches.",
    specs: [
      "Caches deadline_at (not remaining_seconds).",
      "Graceful fallback to MySQL if Redis is unavailable."
    ],
    endpoints: ["missing:{team_id} (10s)", "rate_limit:*"]
  },
  {
    id: "mysql",
    layer: "data",
    tier: "data",
    title: "MySQL 8 (InnoDB)",
    tag: "Source of Truth",
    sub: "users · teams · team_members · break_sessions · notifications · audit_logs",
    x: 405, y: 560, w: 315, h: 120,
    summary: "Authoritative relational store. Enforces one break per team via UNIQUE(team_id) and SELECT ... FOR UPDATE transactions.",
    specs: [
      "All timestamps stored in UTC; NTP clock sync required.",
      "UNIQUE(break_session_id, notification_type) prevents duplicate alerts."
    ],
    endpoints: ["max_connections ~200", "IDX (status, deadline_at)"]
  },
  {
    id: "worker",
    layer: "worker",
    tier: "data",
    title: "Deadline & Email Worker",
    tag: "APScheduler · 5s",
    sub: "disqualification_service · notification_service · runs headless",
    x: 770, y: 560, w: 285, h: 120,
    summary: "Separate background process checking deadlines every 5 seconds, recording WARN_30/15/5/1 & DISQUALIFIED, and dispatching emails.",
    specs: [
      "Disqualifies late teams even when all browsers are closed.",
      "Sends emails outside DB transactions so slow SMTP never locks rows."
    ],
    endpoints: ["worker.py", "PENDING -> SENT | FAILED"]
  },
  {
    id: "email",
    layer: "worker",
    tier: "data",
    title: "Email Provider (SMTP)",
    tag: "External",
    sub: "Delivers 30m, 15m, 5m, 1m warnings & disqualification notices",
    x: 770, y: 702, w: 285, h: 42,
    summary: "External mail relay delivering break warnings and disqualification alerts to team leaders.",
    specs: ["Up to ~2,500 emails across 500 teams × 5 notice types."],
    endpoints: ["SMTP_HOST:SMTP_PORT"]
  }
];

const EDGES = [
  { from: "students", to: "nginx", type: "poll", flow: "poll", label: "Student polling" },
  { from: "coordinators", to: "nginx", type: "tx", flow: "break", label: "Coordinator API" },
  { from: "nginx", to: "app1", type: "poll", flow: "poll" },
  { from: "nginx", to: "app2", type: "tx", flow: "break" },
  { from: "nginx", to: "app3", type: "poll", flow: "poll" },
  { from: "app1", to: "redis", type: "cache", flow: "poll" },
  { from: "app2", to: "redis", type: "cache", flow: "break" },
  { from: "app3", to: "redis", type: "cache", flow: "poll" },
  { from: "app1", to: "mysql", type: "tx", flow: "break" },
  { from: "app2", to: "mysql", type: "tx", flow: "break" },
  { from: "app3", to: "mysql", type: "tx", flow: "break" },
  { from: "worker", to: "mysql", type: "worker", flow: "worker" },
  { from: "worker", to: "redis", type: "cache", flow: "worker" },
  { from: "worker", to: "email", type: "worker", flow: "worker" }
];

const state = {
  selectedId: null,
  layer: "all",
  flow: null,
  animated: true,
  zoom: 1,
  panX: 16,
  panY: 8,
  dragging: false,
  dragStartX: 0,
  dragStartY: 0
};

const nodesLayer = document.getElementById("nodes-layer");
const edgesLayer = document.getElementById("edges-layer");
const viewport = document.getElementById("viewport");
const stage = document.getElementById("diagram-stage");
const zoomReadout = document.getElementById("zoom-readout");

function renderNodes() {
  nodesLayer.innerHTML = "";
  for (const node of NODES) {
    const el = document.createElement("div");
    el.className = "node-card";
    el.dataset.id = node.id;
    el.style.left = `${node.x}px`;
    el.style.top = `${node.y}px`;
    el.style.width = `${node.w}px`;
    el.style.minHeight = `${node.h}px`;
    el.innerHTML = `
      <div class="node-top">
        <span class="node-title">${node.title}</span>
        <span class="node-tag">${node.tag}</span>
      </div>
      <div class="node-sub">${node.sub}</div>
    `;
    el.addEventListener("click", (e) => {
      e.stopPropagation();
      selectNode(node.id);
    });
    nodesLayer.appendChild(el);
  }
}

function getAnchor(node, side) {
  if (side === "top") return { x: node.x + node.w / 2, y: node.y };
  if (side === "bottom") return { x: node.x + node.w / 2, y: node.y + node.h };
  if (side === "left") return { x: node.x, y: node.y + node.h / 2 };
  return { x: node.x + node.w, y: node.y + node.h / 2 };
}

function renderEdges() {
  const byId = Object.fromEntries(NODES.map((n) => [n.id, n]));
  edgesLayer.innerHTML = "";

  for (const edge of EDGES) {
    const a = byId[edge.from];
    const b = byId[edge.to];
    if (!a || !b) continue;

    let start, end;
    if (a.id === "worker" && b.id === "mysql") {
      start = getAnchor(a, "left");
      end = getAnchor(b, "right");
    } else if (a.id === "worker" && b.id === "redis") {
      start = { x: a.x + a.w * 0.25, y: a.y + a.h };
      end = { x: b.x + b.w * 0.75, y: b.y + b.h };
    } else if (a.y < b.y) {
      start = getAnchor(a, "bottom");
      end = getAnchor(b, "top");
    } else {
      start = getAnchor(a, "top");
      end = getAnchor(b, "bottom");
    }

    const midY = (start.y + end.y) / 2;
    const d =
      a.id === "worker" && b.id === "redis"
        ? `M ${start.x} ${start.y} C ${start.x} ${start.y + 52}, ${end.x} ${end.y + 52}, ${end.x} ${end.y}`
        : `M ${start.x} ${start.y} C ${start.x} ${midY}, ${end.x} ${midY}, ${end.x} ${end.y}`;

    const path = document.createElementNS("http://www.w3.org/2000/svg", "path");
    path.setAttribute("d", d);
    path.setAttribute("class", `edge-line ${edge.type}`);
    path.setAttribute("marker-end", "url(#arrow-default)");
    path.dataset.from = edge.from;
    path.dataset.to = edge.to;
    path.dataset.flow = edge.flow;
    edgesLayer.appendChild(path);

    const pulse = document.createElementNS("http://www.w3.org/2000/svg", "path");
    pulse.setAttribute("d", d);
    pulse.setAttribute("class", `flow-pulse ${edge.type}${state.animated ? "" : " paused"}`);
    pulse.dataset.from = edge.from;
    pulse.dataset.to = edge.to;
    pulse.dataset.flow = edge.flow;
    edgesLayer.appendChild(pulse);
  }
}

function selectNode(id) {
  state.selectedId = id;
  state.flow = null;
  syncFlowButtons();
  updateVisualState();
  renderInspector(NODES.find((n) => n.id === id));
}

function renderInspector(node) {
  const layerEl = document.getElementById("insp-layer");
  const titleEl = document.getElementById("insp-title");
  const summaryEl = document.getElementById("insp-summary");
  const specsEl = document.getElementById("insp-specs");
  const flowsEl = document.getElementById("insp-flows");
  const endpointsEl = document.getElementById("insp-endpoints");

  if (!node) {
    layerEl.textContent = "SYSTEM";
    titleEl.textContent = "Select a block";
    summaryEl.textContent = "Click any block in the diagram to inspect its responsibilities, endpoints, and connected flows.";
    specsEl.innerHTML = "";
    flowsEl.innerHTML = "";
    endpointsEl.innerHTML = "";
    return;
  }

  layerEl.textContent = node.layer.toUpperCase();
  titleEl.textContent = node.title;
  summaryEl.textContent = node.summary;

  specsEl.innerHTML = node.specs.map((s) => `<li>${s}</li>`).join("");

  const connected = EDGES.filter((e) => e.from === node.id || e.to === node.id);
  const byId = Object.fromEntries(NODES.map((n) => [n.id, n.title]));
  flowsEl.innerHTML = connected
    .map((e) => `<div class="flow-item">${byId[e.from]} → ${byId[e.to]} <strong>(${e.type})</strong></div>`)
    .join("");

  endpointsEl.innerHTML = node.endpoints
    .map((ep) => `<div class="endpoint-item"><code>${ep}</code></div>`)
    .join("");
}

function updateVisualState() {
  const connectedNodes = new Set();
  if (state.selectedId) {
    connectedNodes.add(state.selectedId);
    for (const e of EDGES) {
      if (e.from === state.selectedId) connectedNodes.add(e.to);
      if (e.to === state.selectedId) connectedNodes.add(e.from);
    }
  }

  for (const card of nodesLayer.querySelectorAll(".node-card")) {
    const id = card.dataset.id;
    const node = NODES.find((n) => n.id === id);
    const matchesLayer = state.layer === "all" || node.layer === state.layer;
    const matchesSelection = !state.selectedId || connectedNodes.has(id);

    card.classList.toggle("selected", id === state.selectedId);
    card.classList.toggle("dimmed", !(matchesLayer && matchesSelection));
  }

  for (const line of edgesLayer.querySelectorAll(".edge-line")) {
    const from = line.dataset.from;
    const to = line.dataset.to;
    const flow = line.dataset.flow;

    const flowMatch = !state.flow || flow === state.flow;
    const selMatch = !state.selectedId || (from === state.selectedId || to === state.selectedId);
    const active = flowMatch && selMatch;

    line.classList.toggle("highlighted", Boolean((state.flow && flow === state.flow) || (state.selectedId && (from === state.selectedId || to === state.selectedId))));
    line.classList.toggle("dimmed", !active);
    line.setAttribute("marker-end", active && (state.flow || state.selectedId) ? "url(#arrow-active)" : "url(#arrow-default)");
  }

  for (const pulse of edgesLayer.querySelectorAll(".flow-pulse")) {
    pulse.classList.toggle("paused", !state.animated);
    const flowMatch = !state.flow || pulse.dataset.flow === state.flow;
    pulse.style.opacity = flowMatch ? "0.95" : "0.15";
  }
}

function syncFlowButtons() {
  document.getElementById("flow-poll").classList.toggle("active", state.flow === "poll");
  document.getElementById("flow-break").classList.toggle("active", state.flow === "break");
  document.getElementById("flow-worker").classList.toggle("active", state.flow === "worker");
}

function applyTransform() {
  stage.style.transform = `translate(${state.panX}px, ${state.panY}px) scale(${state.zoom})`;
  zoomReadout.textContent = `${Math.round(state.zoom * 100)}%`;
}

// Wire controls
document.querySelectorAll(".chip[data-layer]").forEach((chip) => {
  chip.addEventListener("click", () => {
    document.querySelectorAll(".chip[data-layer]").forEach((c) => c.classList.remove("active"));
    chip.classList.add("active");
    state.layer = chip.dataset.layer;
    updateVisualState();
  });
});

for (const [btnId, flowName] of [
  ["flow-poll", "poll"],
  ["flow-break", "break"],
  ["flow-worker", "worker"]
]) {
  document.getElementById(btnId).addEventListener("click", () => {
    state.selectedId = null;
    state.flow = state.flow === flowName ? null : flowName;
    syncFlowButtons();
    renderInspector(null);
    updateVisualState();
  });
}

document.getElementById("toggle-anim").addEventListener("click", (e) => {
  state.animated = !state.animated;
  e.currentTarget.textContent = state.animated ? "Pause Flow" : "Play Flow";
  updateVisualState();
});

document.getElementById("zoom-in").addEventListener("click", () => {
  state.zoom = Math.min(1.6, +(state.zoom + 0.1).toFixed(2));
  applyTransform();
});

document.getElementById("zoom-out").addEventListener("click", () => {
  state.zoom = Math.max(0.55, +(state.zoom - 0.1).toFixed(2));
  applyTransform();
});

document.getElementById("reset-view").addEventListener("click", () => {
  state.zoom = 1;
  state.panX = 16;
  state.panY = 8;
  state.layer = "all";
  state.flow = null;
  state.selectedId = null;
  document.querySelectorAll(".chip[data-layer]").forEach((c) => c.classList.toggle("active", c.dataset.layer === "all"));
  syncFlowButtons();
  renderInspector(null);
  applyTransform();
  updateVisualState();
});

document.getElementById("theme-toggle").addEventListener("click", (e) => {
  const html = document.documentElement;
  const next = html.dataset.theme === "dark" ? "light" : "dark";
  html.dataset.theme = next;
  e.currentTarget.textContent = next === "dark" ? "Light" : "Dark";
});

document.getElementById("clear-selection").addEventListener("click", () => {
  state.selectedId = null;
  state.flow = null;
  syncFlowButtons();
  renderInspector(null);
  updateVisualState();
});

// Pan & zoom
viewport.addEventListener("mousedown", (e) => {
  if (e.target.closest(".node-card")) return;
  state.dragging = true;
  state.dragStartX = e.clientX - state.panX;
  state.dragStartY = e.clientY - state.panY;
  viewport.classList.add("dragging");
});

window.addEventListener("mousemove", (e) => {
  if (!state.dragging) return;
  state.panX = e.clientX - state.dragStartX;
  state.panY = e.clientY - state.dragStartY;
  applyTransform();
});

window.addEventListener("mouseup", () => {
  state.dragging = false;
  viewport.classList.remove("dragging");
});

viewport.addEventListener("wheel", (e) => {
  e.preventDefault();
  const delta = e.deltaY < 0 ? 0.08 : -0.08;
  state.zoom = Math.min(1.6, Math.max(0.55, +(state.zoom + delta).toFixed(2)));
  applyTransform();
}, { passive: false });

renderNodes();
renderEdges();
applyTransform();
updateVisualState();

