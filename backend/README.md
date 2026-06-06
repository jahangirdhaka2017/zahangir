# Zahangir v7 Backend Scaffold

This folder contains a secure backend scaffold for the PWA.

## What it includes
- bcrypt password hashing
- JWT auth
- Google Identity Services token verification
- rate limiting
- helmet-based security headers
- optional in-memory fallback for local demo/testing

## Setup (লোকাল)

1. Copy `.env.example` to `.env`
2. Install dependencies:
   ```bash
   npm install
   ```
3. Run the server:
   ```bash
   npm start
   ```

## Deploy on Render + Netlify
The frontend can talk to:
- `POST /api/auth/register`
- `POST /api/auth/login`
- `POST /api/auth/google/verify`
- `GET /api/health`

## Production notes
- Serve the app over HTTPS
- Set `COOKIE_SECURE=true`
- Use a real PostgreSQL database with `schema.sql`
- Keep `JWT_SECRET` long and random


## নতুন Planner API

- `GET/POST/PUT/DELETE /api/todos`
- `GET/POST/PUT/DELETE /api/meetings`
- Google OAuth শুরু করতে `GET /api/auth/google`
- Google Calendar event template frontend থেকে generate হয়
