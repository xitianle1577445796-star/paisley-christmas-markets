# Paisley Christmas Markets — White-Label Seasonal Event Platform (PoC)

> **Live Website (For Assessment):** https://paisley-christmas-markets-nu.vercel.app  
> *(Note: The frontend is hosted on Vercel and connects to a backend API on Render's free tier. Please allow 30–50 seconds for initial cold-start wake-up on the first visit.)*

- **Module:** COMP10020 Internet Technologies (UWS 2026–27)
- **Assessment:** Coursework 2 — Proof-of-Concept Full-Stack Web Application
- **Tech Stack:** React 18, TypeScript, Vite, Tailwind CSS | Node.js, Express, MongoDB (with zero-config local JSON persistence fallback)

---

## 1. Key Architectural & Commercial Highlights
1. **Scottish Winter Editorial Visual System**: Bespoke design language featuring deep pine green (`#0D1F1A`), warm parchment (`#F7F4EE`), burgundy (`#6B1D2A`), and matte champagne gold (`#C9A66B`), incorporating SVG Paisley Pattern motifs, a Paisley Abbey silhouette, and high-contrast Day/Night themes.
2. **Interactive Abbey Square Chalet Map**: Real-time SVG venue map synced with the backend database. Traders select available chalets directly from the map (auto-filling stall code, zone, utilities, and fee), while visitors explore approved traders by clicking booked chalets.
3. **Live Trader-to-Public Approval Pipeline**: End-to-end database workflow — trader submission locks a chalet as `Pending`; Admin approval immediately publishes the trader to the public directory and updates the interactive map to `Booked`.
4. **White-Label Multi-Tenant Engine (Generic Pattern)**: Demonstrates commercial reusability by storing branding, dates, location, and colour palettes in the database (`SiteConfig`). Admins can switch the entire platform between *Paisley Christmas Markets*, *Glasgow Autumn Food Fair*, and *Edinburgh Summer Makers Market* in one click.
5. **GDPR Compliance Suite**: Informational local-storage notice, explicit application consent logging, and a self-service **GDPR Data Portal** enabling traders to export their personal data (JSON, UK GDPR Article 15) or exercise their Right to Erasure (`DELETE /api/gdpr/erase`, Article 17).

---

## 2. Demo Admin Credentials
Use the following credentials to test the Admin Dashboard, trader approval workflow, and White-Label Template Switcher:
- **Email:** `admin@paisleymarkets.co.uk`
- **Password:** `Paisley2026!`

---

## 3. Production Cloud Architecture (PaaS & CI/CD)
The application uses a decoupled, HTTPS-secured cloud architecture with automated CI/CD linked directly to this GitHub repository:
- **Frontend (Vercel):** Deployed from the `client/` root directory using Vite, connected to the backend API via the `VITE_API_URL` environment variable.
- **Backend (Render):** Deployed from the `server/` root directory running Express (`npm start`), configured with CORS and environment variables (`MONGODB_URI`, `JWT_SECRET`, `ADMIN_PASSWORD`, `CLIENT_ORIGIN`).
- **Backend Base URL:** https://paisley-christmas-markets.onrender.com

---

## 4. Core RESTful API Endpoints
- `GET /api/config` — Retrieve active white-label site configuration and theme presets
- `GET /api/chalets` — Fetch real-time chalet availability and booking statuses
- `GET /api/traders` — Retrieve approved public traders for the directory and map
- `POST /api/traders/apply` — Submit a new trader stall application (locks chalet as `Pending`)
- `POST /api/gdpr/export` — Self-service UK GDPR Article 15 personal data export (JSON)
- `DELETE /api/gdpr/erase` — Self-service UK GDPR Article 17 Right to Erasure for trader records

---

## 5. Local Development Setup

- **Step 1 — Install Dependencies:** Run `npm run install:all` in the project root directory.
- **Step 2 — Start Backend Server (Terminal 1):** Run `npm run dev:server` (runs on `http://localhost:5000`; automatically falls back to `server/data/local-db.json` if `MONGODB_URI` is not set).
- **Step 3 — Start Frontend App (Terminal 2):** Run `npm run dev:client` (runs on `http://localhost:5173`).
