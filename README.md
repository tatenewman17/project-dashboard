# Project Coordinator Dashboard

A full-stack project coordination app with status report forms for team leads.

## Features
- Dashboard with live project status and metrics
- Unique form links generated per team lead
- Ready-to-copy email with the form link embedded
- Submissions automatically update the dashboard
- SQLite database — no external database needed

---

## Deploying to GitHub + Render (step-by-step)

### Step 1 — Create a GitHub account
Go to https://github.com and sign up (free).

### Step 2 — Create a new repository
1. Click the **+** icon (top right) → **New repository**
2. Name it `project-dashboard`
3. Keep it **Public** (required for free Render hosting)
4. Click **Create repository**

### Step 3 — Upload the code
On the repository page, click **uploading an existing file**.
Upload ALL the files in this folder, keeping the folder structure intact:
- `server.js`
- `package.json`
- `render.yaml`
- `.gitignore`
- `db/database.js`
- `routes/projects.js`
- `routes/reports.js`
- `routes/tokens.js`
- `public/index.html`
- `public/form.html`
- `public/css/style.css`
- `public/js/dashboard.js`
- `public/js/form.js`

Click **Commit changes**.

### Step 4 — Create a Render account
Go to https://render.com and sign up with your GitHub account (free).

### Step 5 — Deploy on Render
1. Click **New** → **Web Service**
2. Click **Connect account** and authorize GitHub
3. Select your `project-dashboard` repository
4. Render will auto-detect the settings from `render.yaml`
5. Click **Create Web Service**
6. Wait ~2 minutes for the build to finish
7. Your live URL will appear at the top (e.g. `https://project-dashboard-xxxx.onrender.com`)

---

## How to use

### Sending a status report form
1. Go to **Send reports** in the sidebar
2. Click **Generate link** next to a team lead
3. Copy the ready-made email and paste it into your email client
4. Send it — your team lead clicks the link, fills out the form, and submits

### What happens on submission
- The project's progress % and status update immediately on the dashboard
- The submission appears in the **Submissions** tab
- The last report date shows on the project card

### Adding a new project
1. Go to **Projects** in the sidebar
2. Click **+ Add project**
3. Fill in the project name, owner, due date, and the team lead's name and email

---

## Running locally (optional)
```bash
npm install
npm start
# Open http://localhost:3000
```
Requires Node.js 18+. Download from https://nodejs.org
