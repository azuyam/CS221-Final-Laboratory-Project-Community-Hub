# CommunityHub: A Community Website

A centralized, responsive web platform designed to streamline community communication, event participation, problem tracking, and volunteer coordination for barangays, neighborhood associations, schools, and civic non-profits.

- **Live Deployment:** [YOUR_VERCEL_APP_URL_HERE](YOUR_VERCEL_APP_URL_HERE)
- **Repository:** [https://github.com/azuyam/CS221-Final-Laboratory-Project-Community-Hub](https://github.com/azuyam/CS221-Final-Laboratory-Project-Community-Hub)
- **Course:** CS221 - Web Design and Development 2 (Final Laboratory Project)

---

## 1. System Overview & Problem Statement

Neighborhood news, safety advisories, and civic problems are frequently scattered across unstructured chat groups, bulletin boards, and physical flyers. As a result, critical notices are lost, event attendance is unpredictable, volunteer efforts are uncoordinated, and community complaints are forgotten.

**CommunityHub** resolves these issues by consolidating all community activity into an accessible, mobile-first web application.

---

## 2. Technology Stack & Architecture

- **Frontend:** React (Vite), React Router v6, Lucide React (Icons), Mobile-Responsive CSS.
- **Backend Server:** Node.js with Express.js deployed as serverless functions on Vercel.
- **Database:** MongoDB Atlas (M0 Free Tier) using Mongoose ODM.
- **Authentication:** Custom JWT-based authentication with bcrypt password hashing.
- **Deployment & Hosting:** Vercel (Frontend SPA + `/api` serverless rewrites).
- **Version Control:** Git & GitHub.

### Architectural Data Flow
[ Visitor / Member / Admin ]
│ (HTTPS / REST)
▼
[ Vercel CDN ]
├── Static Assets (React SPA Build)
└── /api/* Rewrites
│
▼
[ Express Serverless Entrypoint (api/index.js) ]
├── Auth / Role Verification Middleware
└── Express Route Controllers
│ (Mongoose Cached Connection)
▼
[ MongoDB Atlas ]
(Database: communityhub)

The React frontend never connects to MongoDB directly. Database connection credentials and secret keys reside exclusively on the server side via environment variables.

---

## 3. User Roles & Capabilities

| Role | Permissions & Features |
| :--- | :--- |
| **Visitor (Public)** | Read announcements; browse upcoming events; view volunteer activities; use real-time search on all lists; register an account or log in. |
| **Member (Logged In)** | All visitor capabilities, plus: RSVP / leave events with live slot tracking; sign up for / withdraw from volunteer activities; submit community problem reports (described in words); track real-time status of personal reports; update personal profile (name, email, password). |
| **Admin (Staff)** | All member capabilities, plus: full CRUD operations for announcements, events, and volunteer activities; manage problem reports (update status between `New`, `In progress`, and `Resolved`); view dashboard metric counts; promote members to Admin. |

### Strict Application-Wide UX Rules
1. **Search On Every List:** Announcements, Events, Volunteer Activities, Reports, and Admin User management all feature real-time search filtering.
2. **Explicit Confirmation First:** Every save, update, and delete action triggers a confirmation modal before network execution.
3. **Feedback Alerts:** Every completed action immediately provides visual success or error banner feedback.
4. **Scope Discipline:** Excludes payments, chat engines, native apps, file/photo uploads, maps, and third-party OAuth to preserve lightweight operation within free-tier resource boundaries.

---

## 4. Database Schema Design (7 Collections)

Database Name: `communityhub`

1. **`users`**: `name`, `email` (unique index), `password` (bcrypt-hashed), `role` (`member` | `admin`).
2. **`announcements`**: `title`, `message`, `category`, `datePosted`, `postedBy` (ref: `User`).
3. **`events`**: `title`, `details`, `date`, `place`, `maxPeople`.
4. **`rsvps`**: `event` (ref: `Event`), `member` (ref: `User`) — *Compound unique index `{ event: 1, member: 1 }` prevents duplicate registrations.*
5. **`reports`**: `title`, `details`, `category`, `place` (in words), `status` (`New` | `In progress` | `Resolved`), `reportedBy` (ref: `User`), `date`.
6. **`activities`**: `title`, `details`, `date`, `slots`.
7. **`signups`**: `activity` (ref: `Activity`), `member` (ref: `User`) — *Compound unique index `{ activity: 1, member: 1 }` prevents duplicate sign-ups.*

---

## 5. Security & Privacy Compliance

- **Password Hashing:** Passwords are never stored in plaintext; salted hashes are generated via `bcryptjs`.
- **Environment Isolation:** Database URIs and JWT secrets reside exclusively in `.env` (local) and Vercel Environment Variables (production). The `.env` file is excluded via `.gitignore`.
- **Role Verification:** Critical endpoints enforce server-level role validation middleware (`requireAuth`, `requireAdmin`); manual API requests from unauthorized users return HTTP `401` or `403`.
- **Data Minimization:** Complies with privacy principles (such as the Data Privacy Act of 2012 in the Philippines) by collecting only essential data (`name`, `email`). Only fictitious seed data is used for testing and demonstration.

---

## 6. Local Development Setup

### Prerequisites
- Node.js (v18 or higher)
- Git
- MongoDB Atlas cluster account

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/azuyam/CS221-Final-Laboratory-Project-Community-Hub.git
   cd CS221-Final-Laboratory-Project-Community-Hub

       Install dependencies:
    Bash

    npm install

    Configure environment variables:
    Create a .env file in the root directory:
    Env

    MONGODB_URI=mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/communityhub?retryWrites=true&w=majority
    JWT_SECRET=your_super_secret_jwt_key_at_least_32_characters
    PORT=5000

    Run the development server (starts local Express API and Vite concurrently):
    Bash

    npm run dev

        Frontend interface: http://localhost:5173

        Express API: http://localhost:5000

    Build for production:
    Bash

    npm run build

Code

Commit this updated file:
```bash
git add README.md
git commit -m "Phase 6: Update comprehensive project documentation in README"
git push origin main
