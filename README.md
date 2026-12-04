# AegisFIM — AI-Based File Integrity Checker and Monitoring System

A full-stack cybersecurity platform built with **React, Vite, Tailwind CSS, Node.js, Express, MongoDB, and Python Scikit-learn**.

## Key Features
- **13 Connected Cybersecurity Pages**: Login, Register, Admin Dashboard, File Upload, File Integrity Verification, File Monitoring, File Management, Security Alerts, Activity Logs, AI Security Analysis, Reports (PDF Export), User Management, and Settings.
- **Genuine SHA-256 Cryptography**: Files are hashed server-side using Node.js `crypto`. Protected baseline hashes are stored separately in `FileHash` (`immutable: true`) and never trusted from the browser.
- **Real-Time & Scheduled Integrity Monitoring**: Scans application-managed files for unauthorized modifications, missing files, deletions, and newly uploaded baselines. *(Note: Monitoring arbitrary local PC folders outside the web application requires a separate local desktop agent.)*
- **AI Anomaly Detection**: Evaluates real activity logs using **Python Scikit-learn Isolation Forest** (`ai-service/app.py`), with an automatic, honestly labeled **Rule-Based Heuristic Fallback** if the Python service is offline.
- **PDF Security Reports**: Generates real downloadable PDF audit reports using `pdfkit`.

---

## Quick Start on Windows (Beginner Friendly)

### Option A: One-Click Startup
Double-click **`start-dev.bat`** in the project root folder. It opens three terminal windows (Backend, Python AI Service, Frontend) and you can open:
- **Web Application**: `http://localhost:5173`
- **Backend API**: `http://localhost:5000/api/health`
- **AI Service**: `http://localhost:5001/health`

### Option B: Manual Startup in VS Code
1. Open the `file-integrity-monitoring-system` folder in VS Code.
2. **Backend**:
   ```powershell
   cd backend
   npm install
   npm run seed   # Optional: creates demo Admin, Analyst, Viewer & 3 sample files
   npm run dev
   ```
3. **Python AI Service (Optional but recommended)**:
   ```powershell
   cd ai-service
   .\venv\Scripts\python.exe app.py
   ```
4. **Frontend**:
   ```powershell
   cd frontend
   npm install
   npm run dev
   ```

### Optional Seeded Demo Accounts (Created by `npm run seed`)
| Role | Email | Password |
| :--- | :--- | :--- |
| Administrator | `admin@aegisfim.local` | `Admin@1234` |
| Security Analyst | `analyst@aegisfim.local` | `Analyst@1234` |
| Read-Only Viewer | `viewer@aegisfim.local` | `Viewer@1234` |

---

## Environment Variables
Copy `.env.example` values into `backend/.env` and `frontend/.env`:
- `MONGODB_URI`: Local MongoDB (`mongodb://127.0.0.1:27017/file_integrity_db`) or your **MongoDB Atlas** connection string.
- `JWT_SECRET`: Long random secret key for signing authentication tokens.
- `FRONTEND_URL`: Allowed CORS origin (e.g., `http://localhost:5173` locally or `https://your-site.netlify.app` in production).
- `AI_SERVICE_URL`: URL of the Python Flask AI service (`http://127.0.0.1:5001` locally).
- `VITE_API_URL`: Backend REST API URL for the React frontend (e.g., `http://localhost:5000/api`).

---

## Free Cloud Deployment Guide
1. **Database (MongoDB Atlas Free Tier)**: Create an M0 cluster, whitelist `0.0.0.0/0` (or Render IPs), and copy your connection string.
2. **Backend & AI Service (Render Free Tier)**: Connect your GitHub repository to Render using `render.yaml` (Blueprint) or deploy `backend/` as a Node Web Service and `ai-service/` as a Python Web Service.
3. **Frontend (Netlify Free Tier)**: Connect your GitHub repository to Netlify with Base directory `frontend`, Build command `npm run build`, Publish directory `frontend/dist`, and set `VITE_API_URL` to your Render backend `/api` URL. SPA routing is pre-configured via `frontend/netlify.toml` and `frontend/public/_redirects`.
