# Shastra Hackathon Mangement System 
# 🚀 Hackathon Management & Break Monitoring System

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
