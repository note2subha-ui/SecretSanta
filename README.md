# Dot & Key Secret Santa 2026

Premium festive employee-engagement MVP prototype.

## Current status

This repository contains a **frontend demonstration only**. It uses illustrative demo employees and in-memory state. It does not yet connect to Supabase, send real OTPs, securely reserve employee selections, or provide production HR controls.

**Do not use this prototype with real employee data or distribute it as a live competition system.**

## Run locally

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
npm run preview
```

## Deploy to Vercel

1. Import this GitHub repository into Vercel.
2. Framework preset: Vite.
3. Build command: `npm run build`.
4. Output directory: `dist`.
5. Deploy.

## Production work required

- Configure Supabase project and environment variables.
- Implement email OTP authentication and employee allow-list provisioning.
- Create database migrations, constraints, RPC/Edge Functions and Row Level Security.
- Implement atomic reservation logic and complete one-to-one assignment validation.
- Enforce HR role permissions server-side.
- Implement immutable administrative audit events.
- Complete security and privacy testing.
- Obtain Dot & Key approval for branding, hosting and employee-data processing.

Never commit service-role keys or employee records into this repository.
