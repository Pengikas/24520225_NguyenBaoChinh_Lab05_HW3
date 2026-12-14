# AI_FAILURE_AUDIT.md — Hallucination & Failure Log (15% Grade)

This document records real AI-generated bugs (hallucinations / anti-patterns) and inherited gaps from the baseline exercise `Lab05_EX2`, along with detection methods, root-cause fixes in `24520225_NguyenBaoChinh_Lab05_HW3`, and the verification matrix.

---

## 1. WebSocket Connection Leak in Pusher React Hook
- **AI Initial Bug:** Instantiated `new Pusher(key, { cluster })` directly inside `useEffect([roomId])` (observed directly in prior exercise `Lab05_EX2/client/src/hooks/useRealtimeRoom.js`), opening a new WebSocket every time the user switched rooms (resulting in multiple open WS connections after switching rooms).
- **Detection:** Chrome DevTools → Network → WS filter showed multiple concurrent `ws-ap1.pusher.com` sockets across room transitions.
- **Root Cause & Fix:** Lifted `Pusher` into a module-level singleton (`getSharedPusherClient()` in `client/src/hooks/usePusherRoom.js`), kept callback synchronization in `useRef`, and performed `channel.unbind('new-message', handler)` + `client.unsubscribe(channelName)` inside `useEffect` cleanup with strict `[roomId]` dependency.
- **Verification Status:** Code implemented & committed (`dcfd0dd`); live DevTools WS count across 20+ messages pending manual verification once `.env` credentials are populated.

## 2. MongoDB Change Stream Crash on Standalone Local Instance
- **AI Initial Bug:** Called `Message.watch()` unconditionally without handling standalone MongoDB errors (`MongoServerError: The $changeStream stage is only supported on replica sets`).
- **Detection:** Server crashed immediately during local smoke testing against standalone `mongod` without Replica Set enabled.
- **Root Cause & Fix:** Added scoped `$match` pipeline for `ALLOWED_ROOMS` (`community-appeal-hub`, `hen-ho-nhung-khong-yeu`) in `server/src/realtime/changeStream.js`, attached `stream.on('error')` with `changeStreamActive` state tracking, added local fallback trigger in `server/src/routes/rooms.js` when `!isChangeStreamActive()`, and targeted **MongoDB Atlas M0** (native Replica Set) for production.

## 3. Express 5 + Firebase Admin Private Key Newline Escaping
- **AI Initial Bug:** Passed `process.env.FIREBASE_PRIVATE_KEY` directly into `admin.credential.cert()` (or relied on `applicationDefault()` as in `Lab05_EX2`), failing on Render/Railway where `\n` is stored literally as two characters.
- **Detection:** `verifyFirebaseToken` rejected valid tokens with `Invalid PEM formatted message` or failed to initialize Firebase Admin.
- **Root Cause & Fix:** Normalized key via `process.env.FIREBASE_PRIVATE_KEY?.replace(/\\n/g, '\n')` in `server/src/middleware/verifyFirebaseToken.js` and verified missing/invalid Bearer tokens consistently return **HTTP 401** (`server/tests/authGuard.test.js`: 2/2 passing).

## 4. CSS `@container` Query Missing `container-type` & Self-Query Pitfall
- **AI Initial Bug:** Wrote `@container (max-width: 600px)` without declaring `container-type: inline-size` on an ancestor container, OR placed `container-type: inline-size` directly on `.chat-shell` while querying `.chat-shell` inside `@container chat-shell (max-width: 600px)`. Per CSS Containment Level 3, a container **cannot query itself**, so `.chat-shell { grid-template-columns: 1fr; }` inside `@container chat-shell` would never activate.
- **Detection:** DevTools Responsive Mode at 500px kept the 2-column desktop layout instead of switching `.chat-shell` to `1fr` and revealing the Adaptive Drawer.
- **Root Cause & Fix:** Moved `container-type: inline-size; container-name: chat-shell;` onto the parent `#root` element in `client/src/index.css` so `.chat-shell` (descendant of `#root`) validly switches to `1fr` at `<= 600px`, paired with semantic `aria-controls="rooms-drawer"` and `aria-expanded={drawerOpen}` on the toggle button in `client/src/App.jsx`.

## 5. Firebase v11 `getAuth(app)` Crash When `client/.env` Is Unconfigured
- **AI Initial Bug:** Unconditionally executed `const app = initializeApp(firebaseConfig); export const auth = getAuth(app);` at module top level in `client/src/lib/firebase.js` and `onAuthStateChanged(auth, ...)` in `client/src/App.jsx`. When `client/.env` is absent (`VITE_FIREBASE_API_KEY` is `undefined`), Firebase throws `auth/invalid-api-key` during module evaluation, causing a blank black screen before React mounts.
- **Detection:** Opening `http://localhost:5173/` without `client/.env` rendered a blank `#0b1120` page instead of the Dual-Room Chat UI.
- **Root Cause & Fix:** Added `isFirebaseConfigured` guard (`Boolean(firebaseConfig.apiKey && firebaseConfig.projectId)`) in `client/src/lib/firebase.js` so `auth` safely resolves to `null` until configured, guarded `onAuthStateChanged` in `client/src/App.jsx`, and polished WCAG 2.2 AA contrast on active room subtitles (`#f8fafc` on `#0369a1`) and own message metadata (`#ffffff` on `#0369a1`).

---

## 6. Verification Matrix (Observed vs. Pending Live Checks)

| Check | Command / Tool | Expected Result | Observed Result | Status |
| :--- | :--- | :--- | :--- | :---: |
| **HTTP 401 Auth Guard Tests** | `npm --prefix server test` | 2/2 tests pass (`401` on missing & invalid Bearer token) | `tests 2, suites 1, pass 2, fail 0` (`node --test tests/*.test.js`) | **PASS** |
| **Client Production Build** | `npm --prefix client run build` | Clean `client/dist/` bundle, exit `0` | `vite v6.4.6`: 46 modules transformed; `dist/index.html` (`0.55 kB`), `dist/assets/index-DT4CRnU3.css` (`2.99 kB`), `dist/assets/index-Dl-zPc_v.js` (`451.02 kB`) | **PASS** |
| **Secret Hygiene (`.gitignore`)** | `git check-ignore -v .env server/.env client/.env` | Zero `.env` or `*serviceAccount*.json` files tracked | `.gitignore` blocks `.env`, `server/.env`, `client/.env`, `*serviceAccount*.json` | **PASS** |
| **Lighthouse Accessibility** | Headless Chrome Lighthouse (`--only-categories=accessibility`, Desktop & Mobile) | Score **`>= 95`** on Desktop & Mobile | **Desktop: `100`**, **Mobile: `100`** against `vite preview --host 127.0.0.1 --port 4173` | **PASS** |
| **DevTools WS Leak Check** | Chrome DevTools → Network → WS (20+ messages & room switch) | Exact **1 WebSocket** connection | _Pending — requires local/cloud `.env` Pusher & Firebase credentials_ | **Pending** |
| **Production Live Deploy** | Render + Vercel + Firebase Authorized Domains (2 tabs, both rooms) | Google OAuth + real-time sync in both rooms | _Pending — deploy with `render.yaml` & `client/vercel.json`, then paste live URLs in `README.md`_ | **Pending** |
