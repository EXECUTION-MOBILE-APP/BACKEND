# Tesco Execution — Mobile App Backend

This is the backend that serves the Execution **mobile app**. It is the **same Node/Express + MongoDB + JWT backend** as the web Execution Portal — copied here so the mobile app can have its own deployable backend if you want one. It is **not** a new or separate database.

## Important: it must share the web portal's database and JWT

For the mobile app and the web portal to show the **same data** and accept the **same logins**, this backend must use:

- the **same `MONGO_URI`** as the web Execution Portal backend (same MongoDB, same `ep_` collections), and
- the **same `JWT_SECRET`** as the web backend (so a token issued by either backend is accepted by both).

Copy those two values from the web backend's `.env` (`F:\EXECUTION PORTAL\Backend\.env`). Do **not** generate a new `JWT_SECRET` here — that would make mobile logins incompatible with the web portal.

## Setup

```bash
cd "F:\Execution Mobile app\Backend"
npm install
copy .env.example .env        # then edit .env (see below)
npm start                     # runs on PORT (default 5000)
```

`.env` (minimum):

```
MONGO_URI=<exact same connection string as the web Execution backend>
JWT_SECRET=<exact same 32+ char secret as the web Execution backend>
PORT=5000
CORS_ORIGIN=*            # fine for a mobile-only backend (React Native does not enforce CORS)
TZ_NAME=Asia/Kolkata
```

Allow the host's IP in **MongoDB Atlas → Network Access** (same cluster as the web app).

## Do you even need to run this?

**Usually no.** The mobile app already works against your existing deployed backend (set in the app at `Frontend/app.json → expo.extra.apiUrl`). Running this copy only makes sense if you want a **separate backend URL** for mobile (e.g. its own Render/Hostinger deploy) while still sharing the one database.

- **Keep one backend (recommended):** leave `apiUrl` pointing at your live backend (`https://execution.tescomanagement.com`). You can ignore this folder — it's here as reference / an optional deploy.
- **Separate mobile backend:** deploy this folder to a Node host, then set `Frontend/app.json → expo.extra.apiUrl` to that new URL. Because it uses the same `MONGO_URI` + `JWT_SECRET`, all data and logins stay shared with the web portal.

## What it exposes (same as web)

`/api/auth` (login, me, profile), `/api/projects` (+ tasks), `/api/reports` (daily updates + photos), `/api/materials` (+ BOQ), `/api/notifications`, `/api/work-schedules`, `/api/dashboard`, `/api/users`, `/api/designations`, `/api/handovers`, `/api/design-requests`, `/api/exports`.

## Keeping it in sync

This is a copy of the web backend. If you change the web backend's API later, mirror the change here (or just point the mobile app back at the single shared backend to avoid maintaining two copies).
