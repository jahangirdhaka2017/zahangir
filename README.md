# জাহাঙ্গীর সিস্টেম v7 Final

This package now includes:
- Backend-ready auth scaffold
- bcrypt password hashing on the server
- JWT session flow
- Google OAuth token verification scaffold
- improved service worker caching
- offline fallback page

## Notes
The frontend still supports a local demo fallback so the app can run even before the backend is deployed.
For production, connect the frontend to `/api/auth/login`, `/api/auth/register`, and `/api/auth/google/verify` over HTTPS.


## Planner Update

Added a professional **To-Do & Meetings** tab with task prioritization, category/time sorting, and Google Calendar planning support.
