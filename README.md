# Clinexa+

Fast-pass digital health app with AI chat, video hero, Plivo telephony, and doctor/patient dashboards.

## Features
- **Hero experience:** 34s looping YouTube background, bold branding, fixed Ask AI entry.
- **AI Health Chat:** quick-launch MorphPanel + bottom-right “Ask AI”.
- **Telephony (Plivo):** SMS `/api/sms-webhook` and IVR `/api/ivr-webhook` keypad booking; logs to `telecom_logs`.
- **Doctor Dashboard:** schedule/queue, status badges, quick-add appointment form, patient notes/reasons, revenue and ratings at-a-glance.
- **Patient flows:** specializations grid, feature highlights, lab tests with pricing/turnaround, medicine delivery entry, emergency doctor route.
- **Admin views:** `/admin/db` for data edits and doctor verification; warm POST `/api/doctor-directory` to refresh IVR/SMS menu.
- **Self-healing / AI admin concept:** health and auto-remediation surfaces (supports reliable ops).

## Tech Stack
- **Frontend:** React + Vite + TypeScript, Tailwind + shadcn/ui, Framer Motion.
- **Backend (local mocks):** Node-style API routes with `localDb` integration.
- **Data:** in-browser local DB (mock supabase) + tables (users, doctors, appointments, telecom_logs, etc.).
- **Telephony:** Plivo webhooks for SMS/IVR.
- **Media:** YouTube iframe embed (no key required) for the hero; YouTube Data API key used server-side for search.

## Env Vars (set in Vercel)
```
YOUTUBE_API_KEY=your_key            # used only in API route, not in client
PLIVO_AUTH_ID=...
PLIVO_AUTH_TOKEN=...
PLIVO_SOURCE_NUMBER=...
RESEND_API_KEY=...                  # Resend key for verification emails
VERIFICATION_FROM_EMAIL="Clinexa <no-reply@yourdomain.com>"
```

## Scripts
```bash
npm install
npm run dev      # start Vite dev server
npm run build    # production build
npm run preview  # preview built output
```

## Deploy to Vercel
```bash
npx vercel
npx vercel --prod
```
Select framework: **Vite**. Add env vars for Preview/Production.

## Plivo Setup
- SMS Request URL: `https://<your-domain>/api/sms-webhook`
- Voice Answer URL: `https://<your-domain>/api/ivr-webhook`
- Method: POST
- After changing doctors/verification, run/warm: `POST /api/doctor-directory`

## Doctor Dashboard Quick-Add
- Located at `/doctor-dashboard`
- Fields: patient name, date, time, reason/notes; creates pending appointment tied to logged-in doctor.

## Notes
- Hero video uses only iframe params (`start=0&end=34&loop=1`); no API key exposed.
- Keep YouTube Data API calls server-side to protect `YOUTUBE_API_KEY`.

## Repo hygiene
- Use `npm run build` before deploy to catch errors.
- Keep env secrets out of client code and `public/`.
