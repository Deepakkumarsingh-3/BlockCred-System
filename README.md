# BlockCred — Blockchain-Based Academic Credential Verification

BlockCred is a MERN application for issuing, managing, and verifying academic credentials. It includes a React + Vite client and an Express + MongoDB API.

## Project structure

```text
blockcred-mern/
├── client/              # React + Vite frontend
├── server/              # Express + MongoDB backend
├── .gitignore
├── package.json         # Root development scripts
└── README.md
```

## Requirements

- Node.js 18 or newer (Node.js 20 LTS is recommended)
- npm
- MongoDB running locally, or a MongoDB Atlas database

## Run locally

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
cd blockcred-mern
```

### 2. Configure the backend

Create `server/.env` by copying `server/.env.example`.

Windows PowerShell:

```powershell
Copy-Item server/.env.example server/.env
```

macOS / Linux:

```bash
cp server/.env.example server/.env
```

Edit `server/.env` and set your own `MONGODB_URI`, `ADMIN_EMAIL`, `ADMIN_PASSWORD`, `JWT_SECRET`, and `SIGNING_SECRET`. Never commit the real `.env` file or publish database credentials.

### 3. Install dependencies

Run these commands from the project root:

```bash
npm install
npm install --prefix server
npm install --prefix client
```

### 4. Start the application

Open two terminals from the project root.

Terminal 1 — backend:

```bash
npm run dev --prefix server
```

Terminal 2 — frontend:

```bash
npm run dev --prefix client
```

Vite normally serves the frontend at `http://localhost:5173`; the API uses port `5000` by default.

## Useful commands

From the project root:

```bash
npm test
npm run check:db
```

Frontend production build:

```bash
npm run build --prefix client
```

## Environment variables

See [`server/.env.example`](server/.env.example). The backend has development fallback values, but you should configure strong, unique secrets in every real environment.

If using MongoDB Atlas, add your current public IP to the Atlas Network Access allowlist and use a database user with only the permissions the app needs.

## Upload to GitHub

1. Create a new **empty** repository on GitHub.
2. Extract this ZIP file.
3. Open a terminal inside the extracted `blockcred-mern` folder.
4. Run:

```bash
git init
git add .
git commit -m "Initial commit - BlockCred"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
```

Replace the remote URL with your own GitHub repository URL.

## Security note

The original uploaded archive contained a backend `.env` file with database credentials and application secrets. That file has been excluded from this GitHub-ready package. If those credentials were real or have been used, rotate the MongoDB database password and replace the admin password, JWT secret, and signing secret before running or deploying the application.
