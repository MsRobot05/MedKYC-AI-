<div align="center">

# MedKYC-AI

**Structured patient KYC, consent-controlled health records and emergency tools, with an AI agent that asks before it acts.**

![Node.js](https://img.shields.io/badge/Node.js-20%2B-339933?logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Express](https://img.shields.io/badge/Express-API-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?logo=mongodb&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-v4-06B6D4?logo=tailwindcss&logoColor=white)
![Socket.io](https://img.shields.io/badge/Socket.io-realtime-010101?logo=socketdotio&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

[Live demo](#live-demo) · [Features](#features) · [Quick start](#quick-start) · [API](#api-reference) · [Deploy for free](#deploy-for-free)

</div>

---

## Why this exists

India has a national digital health mission (ABDM) and ABHA health IDs, but at a small clinic the patient's history is usually still on paper or typed into a free-text box. There is no structure to search, no automatic check for a prescription that clashes with a known allergy, and no way for the patient to say which parts of their record a doctor may see. Emergencies make it worse: finding blood or an ambulance still means a round of phone calls.

MedKYC-AI is a MERN platform that closes those gaps for a small clinic:

- **Structured intake.** Coded fields instead of free text, so the data is searchable and checkable.
- **The patient controls the record.** Field-level consent is enforced on the server, and every access is logged where the patient can see it.
- **Emergency tools in the same place.** Blood banks, ambulances, and a scannable emergency card.
- **AI that cannot act on its own.** The Care Agent can look things up and propose a booking, but nothing happens until the patient taps Confirm.

> This is a student project (MCA, MIT World Peace University, Pune). It is **not a medical device**. Use dummy data only.

## Live demo

| | |
|---|---|
| App | `https://<your-vercel-url>` |
| API health check | `https://<your-render-url>` should say *MedKYC-AI backend is running* |

The free backend sleeps when idle, so the first request after a quiet period can take about a minute. Register your own account on the live site and use dummy data only. There are no shared demo logins online, on purpose: a shared doctor login would let anyone read every record on the site.

<!--
SCREENSHOTS: add your images to docs/screenshots/ and uncomment this block.

| Dashboard | KYC and consent |
|---|---|
| ![Dashboard](docs/screenshots/dashboard.png) | ![KYC](docs/screenshots/kyc.png) |

| Care Agent | Emergency card |
|---|---|
| ![Care Agent](docs/screenshots/care-agent.png) | ![Emergency](docs/screenshots/emergency.png) |

| Ambulance tracking | Admin console |
|---|---|
| ![Ambulance](docs/screenshots/ambulance.png) | ![Admin](docs/screenshots/admin.png) |
-->

## Contents

- [Features](#features)
- [How the Care Agent works](#how-the-care-agent-works)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Project structure](#project-structure)
- [Quick start](#quick-start)
- [Environment variables](#environment-variables)
- [API reference](#api-reference)
- [Data model](#data-model)
- [Security and privacy design](#security-and-privacy-design)
- [Deploy for free](#deploy-for-free)
- [Testing](#testing)
- [Troubleshooting](#troubleshooting)
- [Known limitations](#known-limitations)
- [Roadmap](#roadmap)

## Features

Three roles, each with its own sidebar and guarded routes: **patient**, **doctor**, **admin**.

### Patient

| Feature | What it does |
|---|---|
| **Structured KYC** | Date of birth, gender, mobile, city, optional ABHA number, blood group, allergies, medications, past surgeries and an emergency contact. Input is validated on the server, and a completeness ring shows what is still missing. |
| **Consent switches** | Separate on/off for allergies, medications and history. Enforced server-side when a doctor opens the record. |
| **ID scan** | Tesseract.js runs in the browser and reads a date of birth and blood group from a photo of an ID. The patient reviews the result before saving. |
| **Health card** | One-click PDF with name, blood group, allergies, medications, emergency contact and a QR code. |
| **Emergency card** | A revocable public page behind a QR code. Off by default. Shows blood group, allergies, medications and the emergency contact, and nothing else. Each scan is logged. |
| **Vitals** | Blood pressure, sugar, pulse, SpO2 and weight, with a trend chart and normal / watch / high labels from general reference ranges. |
| **Appointments** | Book a 30-minute slot with a doctor. A database index stops two people booking the same slot. |
| **Blood banks** | Search, filter by blood group, sort by distance, see stock per group, call, or pre-register a request. |
| **Ambulance** | Live map, distance and ETA, booking with a step-by-step tracker over Socket.io, nearby real hospitals from OpenStreetMap, and one-tap national numbers (108, 112, 102). |
| **Care Agent** | An AI agent with tools. See [below](#how-the-care-agent-works). |
| **Symptom Check** | A short chat that suggests which department to visit. |
| **Who accessed me** | A timeline of every doctor view and every emergency QR scan. |
| **Extras** | Ctrl+K command palette, toast notifications, Hindi / English toggle for navigation labels. |

### Doctor

- Search patients by name or email.
- Open a record. Fields the patient has withheld show as *Withheld by patient*.
- Add a visit with diagnosis and prescription. The allergy-conflict check **always runs against the full allergy list**, even when the patient hid it from the doctor's view, because a safety check should not be bypassed by a privacy switch.
- Appointment agenda: confirm, complete or cancel.

### Admin

- Overview: KPI cards, 7-day activity chart, accounts-by-role donut, blood inventory with a low-stock alert, recent activity feed.
- Edit blood stock per bank and per group.
- Mark ambulances available or busy.
- Confirm or reopen blood requests.
- Users: search, change roles, export CSV (cells are escaped so spreadsheets do not run them as formulas).

## How the Care Agent works

The Care Agent is an agent, not a chatbot: Gemini decides which tools to call, calls several in a row, and reasons over the results. The tools are:

| Tool | Type | Purpose |
|---|---|---|
| `get_my_health_profile` | read | Reads the signed-in patient's own saved profile |
| `find_blood_banks` | read | Lists banks with stock, optionally filtered by group, nearest first |
| `find_ambulances` | read | Lists free ambulances, nearest first |
| `propose_ambulance_booking` | **propose only** | Queues a booking for the patient to confirm |
| `propose_blood_request` | **propose only** | Queues a blood request for the patient to confirm |

```mermaid
sequenceDiagram
  actor P as Patient
  participant UI as React UI
  participant API as Express API
  participant G as Gemini
  participant DB as MongoDB

  P->>UI: "Find O+ blood near me"
  UI->>API: POST /api/agent/chat (JWT + location)
  loop up to 5 steps
    API->>G: messages + tool declarations
    G-->>API: functionCall(find_blood_banks)
    API->>DB: query, user id taken from the JWT
    DB-->>API: result
  end
  G-->>API: answer + proposed action
  API-->>UI: reply + pendingActions
  P->>UI: taps Confirm
  UI->>API: POST /api/bloodbanks/request
```

Design rules that keep it safe:

- **The model never receives or chooses a user id.** The server takes it from the verified JWT, so the agent can only read the signed-in patient's own data.
- **Side effects need a human tap.** Booking and blood-request tools only *propose*. The UI shows a Confirm card, and the existing authenticated endpoints do the real work.
- **Bounded loop.** At most 5 model calls per message, and the AI routes are rate limited.
- **Emergency first.** The prompt tells the model to say "call 108 or 112" first for emergencies, and the page keeps a permanent 108 call button.

## Architecture

```mermaid
flowchart LR
  subgraph Client["Client: React + Vite + Tailwind"]
    UI["Role-based UI"]
    MAP["Leaflet maps"]
    WSC["Socket.io client"]
  end

  subgraph Server["Server: Node.js + Express"]
    API["REST API"]
    GUARD["JWT auth + role guard"]
    AGENT["Care Agent tool loop"]
    WS["Socket.io server"]
    LIMIT["Rate limiting"]
  end

  DB[("MongoDB Atlas")]
  GEM["Gemini API"]
  OSM["OpenStreetMap<br/>tiles + Overpass"]

  UI --> API
  WSC <--> WS
  MAP --> OSM
  UI --> OSM
  API --> GUARD
  GUARD --> AGENT
  API --> LIMIT
  API --> DB
  AGENT --> GEM
  AGENT --> DB
```

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React 19, Vite, Tailwind CSS v4, React Router 7, Axios, lucide-react |
| Maps | Leaflet and react-leaflet on OpenStreetMap tiles, Overpass API for nearby hospitals |
| Realtime | Socket.io |
| Backend | Node.js, Express, Mongoose |
| Database | MongoDB Atlas |
| Auth | JSON Web Tokens, bcryptjs, role middleware |
| AI | Google Gemini over REST (function calling), Tesseract.js for OCR |
| PDF and QR | jsPDF, qrcode |
| i18n | i18next |
| Hosting (free) | Render (API), Vercel (web), MongoDB Atlas M0 |

## Project structure

```text
MedKYC-AI-/
├── client/
│   ├── vercel.json                  SPA rewrites so refreshing a route does not 404
│   ├── .env.example
│   └── src/
│       ├── api/axios.js             API client, token header, 401 handling
│       ├── context/AuthContext.jsx
│       ├── components/              Sidebar, DashboardLayout, CommandPalette,
│       │                            AuthShell, Toast, navLinks.js, ui.jsx
│       ├── pages/                   Login, Register, Dashboard, KYCForm, Vitals,
│       │                            Emergency, EmergencyPublic, History,
│       │                            Appointments, BloodBank, Ambulance, AgentChat,
│       │                            SymptomCheck, AccessLog, DoctorDashboard,
│       │                            AdminDashboard
│       ├── i18n.js
│       ├── App.jsx                  Routes and role guards
│       └── main.jsx
└── server/
    ├── server.js                    App, CORS allowlist, rate limits, Socket.io
    ├── seed.js                      Demo blood banks, ambulances, demo users
    ├── scripts/makeAdmin.js         Create or promote an admin account
    ├── .env.example
    ├── models/                      User, Patient, Visit, BloodBank, BloodRequest,
    │                                Ambulance, Appointment, AccessLog, Vital
    ├── controllers/                 auth, patient, doctor, admin, bloodbank,
    │                                ambulance, appointment, accesslog, emergency,
    │                                vitals, symptom, agent
    ├── routes/                      One router per controller
    ├── middleware/                  auth.middleware.js, role.middleware.js, upload.js
    └── utils/                       gemini.js, audit.js, vitals.js
```

## Quick start

### Prerequisites

- **Node.js 20 or newer** (the server uses the built-in `fetch`)
- **Git**
- A free **MongoDB Atlas** cluster, with **Network Access** allowing your IP (`0.0.0.0/0` is the quickest for development)
- A free **Gemini API key** from [aistudio.google.com/apikey](https://aistudio.google.com/apikey)

### 1. Clone and install

```bash
git clone https://github.com/MsRobot05/MedKYC-AI-.git medkyc-ai
cd medkyc-ai

cd server && npm install
cd ../client && npm install
cd ..
```

### 2. Configure the server

Copy the example file and fill in your values (see [Environment variables](#environment-variables)).

PowerShell, from the project root:

```powershell
Copy-Item server\.env.example server\.env
notepad server\.env
```

macOS or Linux, from the project root:

```bash
cp server/.env.example server/.env
```

To generate a `JWT_SECRET`, run this on any OS:

```bash
node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
```

The client needs no `.env` locally. It falls back to `http://localhost:5000`.

### 3. Seed demo data (optional)

This **wipes and recreates** the blood banks and ambulances, and creates demo users. Run it only against a database you do not mind resetting.

```bash
cd server
node seed.js
```

| Role | Email | Password |
|---|---|---|
| Patient | `priya.k@example.com` | `demo1234` |
| Patient | `arjun.m@example.com` | `demo1234` |
| Doctor | `dr.rao@medkyc.com` | `demo1234` |
| Doctor | `dr.shah@medkyc.com` | `demo1234` |

These accounts exist only in the database you seeded. Create an admin like this:

```bash
node scripts/makeAdmin.js admin@medkyc.com <choose-a-password>
```

If the email already exists it is promoted to admin. Otherwise the account is created.

### 4. Run it

Two terminals, both left open.

**Terminal 1, API** (from `server/`):

```bash
npm run dev
```

Wait for `MongoDB connected` and `Server running on port 5000`.

**Terminal 2, web app** (from `client/`):

```bash
npm run dev
```

Open the URL Vite prints, normally `http://localhost:5173`.

### Scripts

| Where | Command | What it does |
|---|---|---|
| `server/` | `npm run dev` | API with nodemon auto-restart |
| `server/` | `npm start` | API with plain Node (what Render runs) |
| `client/` | `npm run dev` | Vite dev server |
| `client/` | `npm run build` | Production build into `dist/` |
| `client/` | `npm run preview` | Serve the production build locally |

## Environment variables

### `server/.env`

| Variable | Required | Description |
|---|---|---|
| `MONGO_URI` | yes | Atlas connection string. Include the database name before the `?`, for example `.../medkyc?retryWrites=true&w=majority`. Use a password of letters and digits so it needs no URL-encoding. |
| `JWT_SECRET` | yes | Long random string used to sign login tokens. Use a different one in production. |
| `GEMINI_API_KEY` | for AI | Key from Google AI Studio |
| `GEMINI_MODEL` | no | Defaults to `gemini-flash-latest`. See [Troubleshooting](#troubleshooting) before changing it. |
| `CLIENT_URL` | yes | Allowed browser origin. Comma-separate several. No trailing slash. Locally: `http://localhost:5173` |
| `PORT` | no | Defaults to `5000`. Render sets it for you. |
| `NODE_ENV` | no | Set to `production` when deployed |

### `client/.env` (production builds only)

| Variable | Description |
|---|---|
| `VITE_API_URL` | Full API base, **ending in `/api`**, for example `https://your-api.onrender.com/api` |
| `VITE_SOCKET_URL` | API origin for Socket.io, for example `https://your-api.onrender.com` |

Vite reads these at build time, so changing them means rebuilding or redeploying.

## API reference

Base path `/api`. "JWT" means `Authorization: Bearer <token>`. Role names are enforced by `role.middleware.js`.

| Area | Method and path | Access |
|---|---|---|
| Auth | `POST /auth/register` | public (role limited to patient or doctor) |
| | `POST /auth/login` | public |
| Patient | `GET` and `POST /patient/kyc` | patient |
| | `GET /patient/visits` | patient |
| | `POST /patient/scan-id` | JWT (server-side OCR, optional) |
| Doctor | `GET /doctor/search?query=` | doctor, admin |
| | `GET /doctor/patient/:patientId` | doctor, admin (consent applied, access logged) |
| | `POST /doctor/visit` | doctor, admin (allergy check, access logged) |
| Blood banks | `GET /bloodbanks` | public |
| | `POST /bloodbanks/request` | JWT |
| Ambulances | `GET /ambulances` | public (available only) |
| | `POST /ambulances/book` | JWT (atomic, no double booking) |
| Care Agent | `POST /agent/chat` | JWT, rate limited |
| Symptom Check | `POST /symptom/check` | JWT, rate limited |
| Appointments | `GET /appointments/doctors`, `GET /appointments/taken`, `POST /appointments` | patient |
| | `GET /appointments/mine` | patient, doctor |
| | `PATCH /appointments/:id/status` | patient (cancel only), doctor |
| Vitals | `GET`, `POST /vitals`, `DELETE /vitals/:id` | patient |
| Emergency | `GET` and `POST /emergency/settings` | patient |
| | `GET /emergency/public/:token` | **public**, rate limited, scan logged |
| Access log | `GET /access-log` | patient |
| Admin | `GET /admin/overview`, `GET /admin/users` | admin |
| | `PATCH /admin/users/:id/role` | admin (cannot change your own role) |
| | `GET /admin/bloodbanks`, `PATCH /admin/bloodbanks/:id/stock` | admin |
| | `GET /admin/ambulances`, `PATCH /admin/ambulances/:id` | admin |
| | `GET /admin/blood-requests`, `PATCH /admin/blood-requests/:id` | admin |

Socket.io events: `joinBooking` (join a booking room) and `statusUpdate` (server to client: `Requested`, `Accepted`, `En Route`, `Arrived`).

## Data model

```mermaid
erDiagram
  USER ||--o| PATIENT : "has KYC"
  USER ||--o{ VISIT : "patient or doctor"
  USER ||--o{ APPOINTMENT : "books or attends"
  USER ||--o{ VITAL : logs
  USER ||--o{ ACCESS_LOG : "is viewed in"
  USER ||--o{ BLOOD_REQUEST : submits
  BLOOD_BANK ||--o{ BLOOD_REQUEST : receives

  USER {
    string name
    string email
    string password_hash
    string role "patient, doctor, admin"
  }
  PATIENT {
    date dob
    string bloodGroup
    array allergies
    array medications
    object consent
    object emergency "enabled, token"
  }
  APPOINTMENT {
    date date
    string status
    boolean active "unique per doctor and date while true"
  }
  ACCESS_LOG {
    string action "viewed_record, added_visit, emergency_scan"
  }
  AMBULANCE {
    string vehicleNumber
    boolean available
  }
```

## Security and privacy design

- **Passwords** are hashed with bcrypt. Tokens expire after 7 days. A 401 clears the session in the client.
- **Roles are enforced on the server.** Hiding a sidebar link is only cosmetics. Admin and doctor routes use `requireRole`, and self-registration can only create a patient or a doctor, never an admin.
- **Consent is enforced where the data leaves the server**, not just stored. Withheld fields are replaced before the response is sent.
- **Audit trail.** Doctor views, visits and emergency scans are written to an access log the patient can read. Repeat views within 10 minutes collapse into one entry.
- **The emergency page is public by design**, so it is built to limit the damage: off by default, a 24-character random token, a rate limit on the endpoint, `Cache-Control: no-store`, a minimal field list, one-click regenerate that kills the old QR, and every scan logged.
- **Abuse limits.** AI routes are rate limited to protect the free quota, CORS is an allowlist from `CLIENT_URL`, search input is regex-escaped, and CSV export neutralises spreadsheet formulas.
- **Secrets** live in `.env`, which is git-ignored. `.env.example` files hold names only.

## Deploy for free

Everything below has a free tier. Details change, so check each provider's current limits.

| Piece | Service | Notes |
|---|---|---|
| Database | MongoDB Atlas M0 | 512 MB. Network Access must allow `0.0.0.0/0` because Render's free instances have no fixed IP. |
| API | Render web service | Free instances sleep after about 15 idle minutes and take roughly a minute to wake. |
| Web | Vercel | Hobby plan, for personal non-commercial use |

**1. API on Render**

- New → Web Service → pick this repo
- Root Directory `server`, Build Command `npm install`, Start Command `npm start`, Health Check Path `/`
- Environment: `MONGO_URI`, `JWT_SECRET`, `GEMINI_API_KEY`, `GEMINI_MODEL=gemini-flash-latest`, `NODE_ENV=production`. Do not set `PORT`.
- Open the Render URL. It should say *MedKYC-AI backend is running*.

**2. Web on Vercel**

- Add New → Project → same repo, Root Directory `client`
- Environment: `VITE_API_URL=https://<render-url>/api` and `VITE_SOCKET_URL=https://<render-url>`
- Deploy, then copy the Vercel URL.

**3. Connect them.** On Render add `CLIENT_URL=https://<vercel-url>` with no trailing slash. Render redeploys, and the browser stops blocking requests.

After that, every `git push` to `main` redeploys both.

> Render and Vercel run Linux, which is **case-sensitive**. An import like `./pages/bloodbank` works on Windows and fails in the cloud if the file is `BloodBank.jsx`.

## Testing

There is no automated test suite yet. This is the manual smoke test used before each release:

1. Register a patient, log in, and check the sidebar shows no Admin link.
2. Save the KYC, refresh, and confirm the data persists and the dashboard and health card use it.
3. Switch off *Allergies* consent, open the record as a doctor, and confirm it shows *Withheld by patient*.
4. As a doctor, prescribe a drug matching a recorded allergy and confirm the conflict warning appears.
5. Ask the Care Agent for blood and confirm a **Confirm** card appears and nothing is saved until it is pressed.
6. Book the same appointment slot from two patients and confirm the second is refused.
7. Turn on the emergency card, open the link in a private window, then turn it off and confirm the link stops working. Check the scan appears under *Who accessed me*.
8. As a patient, open `/admin` and call `GET /api/admin/overview` with that token. Expect a redirect and a 403.

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| No `MongoDB connected` line, or *buffering timed out* | Atlas Network Access is missing your IP or `0.0.0.0/0`, or the password in `MONGO_URI` is wrong. Restart the server after fixing. |
| Everything on the login page says *Login failed* | The API is not running. Check the server terminal first. |
| AI says unavailable, server log shows `404` and *no longer available* | Google retires Gemini models. Set `GEMINI_MODEL=gemini-flash-latest`. If you want another model, test it first with a direct call, because a model can be listed and still return 404 for new keys. Restart after editing `.env`. |
| Browser console shows a CORS error | `CLIENT_URL` is missing, has a trailing slash, or does not match the site URL exactly. |
| *Network Error* only on the deployed site | `VITE_API_URL` is wrong (it must end in `/api`). Fix it and redeploy Vercel. |
| 404 when refreshing a page on Vercel | `client/vercel.json` is missing from the repo. |
| `Cannot find module '../something'` | A file is missing from the repo, or its name differs in letter case. |
| *Port 5000 is already in use* | An old Node process is running. On Windows: `taskkill /F /IM node.exe`. |
| Ambulance stays busy after a demo | Booking marks it busy and a timer frees it after a minute. If the server restarted, free it from **Admin → Ambulance fleet**, or run `node seed.js` again. |

## Known limitations

- **Ambulance tracking is simulated.** There is no driver app. The server emits timed status events. The booking, atomic availability check, map, distance and ETA are real.
- **Blood stock and ambulances are seeded data.** No public Indian API exposes live hospital inventory. An admin maintains the numbers.
- **Doctor accounts are not verified.** A real product would check a medical registry.
- **Gemini's free tier may use prompts to improve Google's products.** The Care Agent sends profile data to the model, so only use dummy data here. A real deployment needs a paid or enterprise tier with data-protection terms, and a legal review under India's data-protection rules.
- **Vitals ranges are general references**, not a diagnosis, and the page says so.
- **Render's free tier** sleeps when idle, and a restart drops the in-memory ambulance timers.
- The sidebar is desktop-only. The public emergency page is mobile-first.

## Roadmap

- Document scanner using Gemini vision to read prescriptions and lab reports
- Appointment booking as an agent tool
- Doctor dashboard redesign with a patient timeline and AI visit summary
- Installable PWA with an offline health card
- Automated tests (API integration tests and component tests)
- ABDM sandbox integration so a clinic can also push structured records to a patient's ABHA

## Author

Built by **Shrestha Sengupta** as a Mini Project for the Master of Computer Applications (SY MCA, 2026-2027) at **Dr. Vishwanath Karad MIT World Peace University, Pune**, under the guidance of **Mr. Kaustubh Keer**.

## License

MIT. See [LICENSE](LICENSE).
