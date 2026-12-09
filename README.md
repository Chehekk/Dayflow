# Dayflow — Daily Planner

A responsive React + Vite personal planner with a premium minimal interface.

## Features
- Daily schedule with add, complete and delete actions
- Habit tracker
- Goal tracker with editable progress
- Weekly progress snapshot
- Water and sleep logging
- Reminder list and browser notification permission prompt
- Local persistence using browser localStorage
- Installable PWA shell

## Run locally

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```

## Deploy on Vercel
Import this GitHub repository at https://vercel.com/new. Framework: Vite. Build command: npm run build. Output directory: dist.

## Install on Android
Open the deployed HTTPS URL in Chrome, then choose menu → Add to Home screen / Install app.

## Limitations
Data is stored locally in the browser and does not sync between devices. Reminder entries do not yet schedule reliable background Android notifications. Multi-device sync and reliable push notifications require a backend and push service.
