# Deploy Guide — Zahangir v7

এই ZIP এখন ২ ভাগে সাজানো:

- `frontend/` → Netlify-এ upload হবে
- `backend/` → Render-এ deploy হবে

## 1) Netlify-এ কি upload করবেন
`frontend/` ফোল্ডারের ভেতরের সব ফাইল:

- `index.html`
- `manifest.json`
- `offline.html`
- `sw.js`

Netlify settings:
- **Publish directory**: `frontend`
- **Build command**: none / blank

## 2) Render-এ কি upload করবেন
`backend/` ফোল্ডারের ভেতরের সব ফাইল:

- `package.json`
- `server.js`
- `storage.js`
- `schema.sql`
- `.env.example`
- `README.md`

Render settings:
- **Root Directory**: `backend`
- **Build Command**: `npm install`
- **Start Command**: `npm start`

## 3) যে ফাইলগুলো edit করতে হবে

### frontend/index.html
এই লাইনে আপনার Render backend URL বসাবেন:

```js
API_BASE_URL: 'https://YOUR-RENDER-BACKEND.onrender.com/api'
```

এখানে `YOUR-RENDER-BACKEND` এর জায়গায় আসল Render service URL বসান।

### backend/.env
`.env.example` কপি করে `.env` বানান এবং এগুলো সেট করুন:

- `PORT=8080`
- `JWT_SECRET=` long random secret
- `COOKIE_SECURE=true`
- `APP_BASE_URL=https://your-backend.onrender.com`
- `FRONTEND_DIR=../frontend`

## 4) গুরুত্বপূর্ণ সতর্কতা
এই backend এখনো `storage.js`-এর in-memory store ব্যবহার করছে। এর মানে:
- Render restart হলে ডেটা হারাবে
- production-এর জন্য PostgreSQL/অন্য database লাগবে

`schema.sql` আছে, কিন্তু কোড এখনো DB-এর সাথে connect করা হয়নি।

## 5) local testing
লোকালি চালাতে:

```bash
cd backend
npm install
npm start
```

তারপর frontend-এর `API_BASE_URL` লোকাল হলে `http://localhost:8080/api` ব্যবহার করুন।
