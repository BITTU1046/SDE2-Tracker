# SDE-2 Prep Tracker — Atlassian

A complete DSA prep tracker with 20 patterns, time estimates, daily journal, and progress tracking.

## Deploy to Vercel (60 seconds)

### Option 1 — Vercel CLI (recommended)
```bash
# Install Vercel CLI
npm install -g vercel

# Deploy from this folder
cd sde2-tracker
vercel

# Follow prompts:
# - Set up and deploy? Y
# - Which scope? (your account)
# - Link to existing project? N
# - Project name: sde2-prep-tracker
# - In which directory is your code? ./
# - Override settings? N

# Your app is live at https://sde2-prep-tracker.vercel.app
```

### Option 2 — GitHub + Vercel (auto-sync on every push)
```bash
# 1. Create a GitHub repo
git init
git add .
git commit -m "initial: sde2 prep tracker"
git remote add origin https://github.com/YOUR_USERNAME/sde2-prep-tracker.git
git push -u origin main

# 2. Go to vercel.com → New Project → Import from GitHub
# 3. Select your repo → Deploy
# 4. Every time you push to main, Vercel auto-deploys
```

## Keep It Synced — How To Update

When Claude gives you an updated version of index.html:
```bash
# Replace index.html with the new version
# Then push to GitHub — Vercel auto-deploys
git add index.html
git commit -m "update: [describe what changed]"
git push
```

## Local Development
```bash
# Just open index.html in your browser
# No build step, no server needed
open index.html
```

## Data Persistence
- Progress is saved in your browser's localStorage
- Use Export JSON button to back up your data
- Use Import JSON to restore on a new device or browser
- Your data never leaves your browser — no server, no account needed

## Features
- 20 DSA patterns for SDE-2 level
- Time estimates: Easy=45min, Medium=90min, Hard=150min
- Total course time calculator that updates as you tick problems
- Daily journal with mood tracking
- 90-day streak tracker
- Progress bars per pattern and phase
- Public view tab — your notes become a learning resource for others
- Export/Import JSON for backup and sync across devices
