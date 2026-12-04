# MedKYC-AI

A MERN web application that combines structured patient KYC and health records with safety checks, blood bank pre-registration and live ambulance tracking.


## Features

- **Role-based access** for patients, doctors, blood bank staff, ambulance drivers and admins (JWT, bcrypt)
- **Structured KYC** with OCR auto-fill from an ID or prescription (Tesseract.js)
- **Field-level consent:** patients choose which sections each role can see
- **Symptom pre-check chatbot** that suggests a department (not a diagnosis)
- **Allergy and drug-interaction alerts:** a rule-based engine that runs before a prescription is confirmed
- **Blood banks:** nearby search, stock by blood group and request pre-registration
- **Ambulance booking:** nearest available driver within 15 km, with live tracking (Socket.io)
- **Admin:** account approval and usage reports

## Tech stack

| Layer | Tools |
|---|---|
| Frontend | React 18, Vite, Tailwind CSS, Leaflet, OpenStreetMap |
| Backend | Node.js 20, Express, Socket.io, JWT, bcrypt |
| Database | MongoDB 7 or Atlas, Mongoose, 2dsphere indexes |
| AI and logic | Tesseract.js, symptom chatbot, rule-based conflict engine, Haversine matching |

## Project structure

```
medkyc-ai/
├── client/
│   └── src/
│       ├── pages/
│       ├── components/
│       └── services/
└── server/
    ├── models/
    ├── routes/
    ├── middleware/
    ├── services/
    ├── sockets/
    └── server.js
```

## Getting started

Requirements: Node.js 20 or later, and MongoDB (local or Atlas).

```bash
git clone https://github.com/MsRobot05/MedKYC-AI-.git
cd MedKYC-AI-
```

Create a `.env` file for the server with the MongoDB URI, JWT secret (`JWT_SECRET`) and client URL. Do not commit it.

Run the server and the client in separate terminals:

```bash
cd server && npm install && npm run dev
```

```bash
cd client && npm install && npm run dev
```

A seed script loads demonstration blood banks, ambulances and users. The 2dsphere indexes must exist before location searches will work.

## Main API endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/auth/register`, `/api/auth/login` | Create account, log in |
| GET, PUT | `/api/kyc/me` | Own KYC record |
| PUT | `/api/kyc/consent` | Update consent |
| GET | `/api/patients/:id/kyc` | Consent-filtered record |
| POST | `/api/prescriptions/check` | Allergy and interaction check |
| POST | `/api/visits`, `/api/prescriptions` | Save visit and prescription |
| GET | `/api/blood/nearby?lat&lng&km` | Nearby blood banks |
| POST | `/api/blood/requests` | Pre-register a request |
| PUT | `/api/blood/inventory` | Update stock |
| POST | `/api/ambulance/book` | Book an ambulance |
| PUT | `/api/ambulance/:id/status` | Update ride status |
| GET | `/api/admin/users`, `/api/admin/reports` | Accounts and reports |

## Testing

Ten automated unit tests cover the allergy engine, ambulance matching, status transitions and consent filtering. All ten passed, as recorded in the project report.

```bash
node --test tests.test.js
```

## Limitations

- No live ABDM / ABHA integration; the ABHA number is not verified
- Blood stock and ambulance data are seeded for demonstration
- The conflict engine covers a limited set of drugs and does not replace clinical judgement
- OCR results must be reviewed by the user
- No payments, native mobile app or offline mode
- No formal security audit or load testing

## Future scope

ABDM integration, a full drug database, ML-based triage, traffic-aware ETA, multi-factor authentication, audit logs and encryption at rest.

