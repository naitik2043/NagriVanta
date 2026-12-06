# NagriVanta

<p align="center">
  <img src="client/public/icon.svg" alt="NagriVanta logo" width="72" />
</p>

<h3 align="center">From pothole to proof of fix.</h3>

<p align="center">
  An AI-assisted civic issue reporting and resolution platform for residents and municipal teams.
</p>

<p align="center">
  <a href="https://github.com/naitik2043/NagriVanta/actions/workflows/ci.yml"><img src="https://github.com/naitik2043/NagriVanta/actions/workflows/ci.yml/badge.svg?branch=main" alt="NagriVanta CI" /></a>
  <a href="https://github.com/naitik2043/NagriVanta/blob/main/LICENSE"><img src="https://img.shields.io/github/license/naitik2043/NagriVanta" alt="MIT License" /></a>
  <img src="https://img.shields.io/badge/Node.js-20%2B-339933?logo=node.js&logoColor=white" alt="Node.js 20+" />
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black" alt="React 19" />
</p>

<p align="center">
  <a href="https://nagrivanta-web-topaz.vercel.app/"><strong>Live application</strong></a> ·
  <a href="https://nagrivanta-api-iota.vercel.app/api/docs"><strong>API documentation</strong></a> ·
  <a href="docs/DEMO_GUIDE.md"><strong>Demo guide</strong></a> ·
  <a href="docs/ARCHITECTURE.md"><strong>Architecture</strong></a>
</p>

---

## Overview

NagriVanta helps residents report civic problems such as potholes, waste accumulation, water leaks, damaged streetlights, and blocked drains. Municipal teams can review reports, assign work, update case status, and record resolution evidence. Residents can follow progress and see public, privacy-limited service metrics.

The current pilot is configured for **Ghaziabad and Noida, Uttar Pradesh**.

> **AI recommends. Rules validate. People decide.**
>
> Classification, priority scoring, duplicate matching, and evidence checks support staff workflows. Authorized staff remain responsible for decisions.

NagriVanta is an independent pilot project. It is **not an official government portal or an emergency-response service**. For emergencies in India, call **112**.

## Product screenshots

### Report an issue

<p align="center">
  <img src="docs/preview/IssueReport.png" alt="Issue report form with category selection and map location" width="100%" />
</p>

### Explore the public scorecard

<p align="center">
  <img src="docs/preview/PublicScorecard.png" alt="Public scorecard showing civic issue statistics and map visualizations" width="100%" />
</p>

## Features

### Resident experience
- Submit reports with a description, category, location, photos, and a short video.
- Use English or Hindi, voice input, map search, or photo GPS metadata.
- Receive a reference ID and follow the case timeline.
- See nearby reports, add a “Me too” vote, and provide feedback on a resolution.
- Queue supported reports for submission when connectivity returns.

### Staff workflow
- Review and route reports by city, department, and category.
- Use explainable priority signals and duplicate suggestions.
- Update case status, add notes, and attach resolution evidence.
- Monitor workload, service deadlines, and overdue cases.

### Transparency and integrations
- Browse public scorecards and aggregated open data.
- Track a case using its reference ID.
- Connect compatible systems through Open311 GeoReport v2 endpoints.
- Inspect API routes and schemas through Swagger UI.

AI classification and evidence checks are assistive signals. They do not prove that a municipal issue has been resolved.

## How it works

```mermaid
flowchart LR
  R[Resident] --> W[Web app]
  R --> M[Mobile app]
  W --> A[Express API]
  M --> A
  O[Open311 partner] --> A
  A --> V[Validation and access control]
  V --> S[Complaint services]
  S --> D[(MongoDB)]
  S --> L[Local classifier and rules]
  S -. optional refinement .-> G[Google Gemini]
  S --> H[Routing, history, notifications and SLA]
```

A typical case moves from report submission through triage and department routing to staff review, resolution evidence, and resident feedback. The exact status transitions depend on the case and the user's role. See the [system architecture](docs/ARCHITECTURE.md) for details.

## Technology

| Area | Stack |
| --- | --- |
| Web | React 19, Vite, Tailwind CSS |
| Mobile | Expo, React Native |
| API | Node.js 20+, Express 5 |
| Database | MongoDB, Mongoose |
| Authentication | JWT, bcryptjs |
| Validation and security | Zod, Helmet, CORS, express-rate-limit |
| Triage | Local Naive Bayes classifier, deterministic rules, optional Google Gemini |
| Maps and charts | Leaflet, React Leaflet, Recharts |
| API reference | OpenAPI 3.1, Swagger UI |
| Hosting and CI | Vercel, GitHub Actions |

## Repository layout

```text
client/                 React + Vite web application
mobile/                 Expo / React Native application
server/                 Express API, domain services, models and tests
data/                   Synthetic and evaluation datasets
docs/                   Architecture, setup, deployment and user guides
docs/preview/           README screenshots
.github/workflows/      Continuous integration
```

## Run the local demo

### Requirements
- Node.js 20 or newer
- npm
- Internet access on the first run so the in-memory MongoDB binary can be downloaded

The demo uses a temporary in-memory database. No MongoDB account or Gemini API key is required.

**Terminal 1 — API**

```bash
cd server
npm ci
npm run demo
```

**Terminal 2 — web app**

```bash
cd client
npm ci
npm run dev
```

Open [http://localhost:5173](http://localhost:5173/).

### Local demo accounts

Start the backend with <code>npm run demo</code> first.

| Role | Email | Password |
| --- | --- | --- |
| Administrator | <code>admin@nagrivanta.local</code> | <code>Demo@12345</code> |
| Citizen | <code>citizen1@nagrivanta.local</code> | <code>Demo@12345</code> |

These accounts and their data are for the local demo only. Additional officer accounts are listed in the [local setup guide](docs/LOCAL_SETUP.md#local-demo-accounts). Production staff credentials are provisioned separately and must not be published here.

> The in-memory database is reset when the demo server stops. Do not run the persistent seed script against production or a shared database.

### Persistent local development

For data that survives restarts, configure MongoDB and create <code>server/.env</code> from <code>server/.env.example</code>. At minimum, set <code>MONGODB_URI</code>, a strong <code>JWT_SECRET</code>, and the required local <code>CORS_ORIGINS</code>. Then run <code>npm run dev</code> from <code>server</code>.

See the [local setup guide](docs/LOCAL_SETUP.md) for platform-specific instructions, mobile networking, environment variables, and troubleshooting.

## API and deployment

The application API is mounted under <code>/api/v1</code>. Open311 GeoReport v2 endpoints are available under <code>/open311/v2</code>.

| Resource | Link |
| --- | --- |
| Live web application | [NagriVanta Web](https://nagrivanta-web-topaz.vercel.app/) |
| Backend API | [NagriVanta API](https://nagrivanta-api-iota.vercel.app/) |
| Swagger UI | [Interactive API docs](https://nagrivanta-api-iota.vercel.app/api/docs) |
| OpenAPI JSON | [API specification](https://nagrivanta-api-iota.vercel.app/api/openapi.json) |
| Health | [API health endpoint](https://nagrivanta-api-iota.vercel.app/health) |

These are the deployment URLs recorded for the project. A published URL does not guarantee that the service or demo accounts are currently available. Check health and sign-in before a presentation. See the [deployment guide](docs/DEPLOYMENT.md) for configuration and production verification.

## Documentation

| Guide | Description |
| --- | --- |
| [System architecture](docs/ARCHITECTURE.md) | Application boundaries, authentication, triage, routing, workflow, audit history, and data models |
| [API documentation](docs/API_DOCUMENTATION.md) | Endpoints, roles, requests, responses, and errors |
| [Local setup](docs/LOCAL_SETUP.md) | Demo, persistent development, mobile networking, and troubleshooting |
| [Demo walkthrough](docs/DEMO_GUIDE.md) | Resident, administrator, and officer presentation flows |
| [Deployment guide](docs/DEPLOYMENT.md) | Vercel configuration, environment variables, and verification |
| [User guide](docs/NagriVanta-User-Guide.pdf) | User-facing application instructions |

## Quality checks

Run checks from each application directory.

```bash
# Backend tests
cd server
npm ci
npm test

# Web lint and production build
cd ../client
npm ci
npm run lint
npm run build

# Mobile web export
cd ../mobile
npm ci
npx expo export --platform web
```

GitHub Actions runs the web lint/build, backend tests, and mobile web export on pushes and pull requests targeting <code>main</code>. See the [CI workflow](https://github.com/naitik2043/NagriVanta/actions/workflows/ci.yml) for its current status.

## Security and responsible use

- Keep credentials in ignored local environment files or the hosting provider's secret store.
- Never commit API keys, JWT or cron secrets, database connection strings, production passwords, or private deployment details.
- Use synthetic or explicitly authorized data in demos and tests.
- Never run <code>npm run seed</code> against production or a shared database; it deletes NagriVanta collections before inserting sample data.
- Avoid including unnecessary personal information in reports. Public views are designed to omit reporter contact details.
- Review AI suggestions and evidence checks; they can be wrong.
- Do not use the platform to report emergencies.

## Contributing

Contributions are welcome. Open an issue or pull request with context, keep changes focused, and update relevant tests and documentation. Do not include private resident information, credentials, database dumps, or confidential operational logs in issues, commits, screenshots, or pull requests.

---

<p align="center">
  Built to make civic reporting more transparent, accountable, and accessible.
</p>
