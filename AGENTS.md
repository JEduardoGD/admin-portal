# Repository guidance

- This is a single-package Vue 3/Vite app (not Angular, despite stale comments in `Dockerfile`). App entry is `src/main.js`; `src/App.vue` owns the page and `src/affiliation.js` contains independently tested lookup/record parsing logic.
- Install with `npm ci`; run `npm run dev`, `npm test` (Node's built-in test runner), and `npm run build`. There are no configured lint or typecheck scripts. Tests live alongside the domain module in `src/affiliation.test.js`; run that file alone with `node --test src/affiliation.test.js`.
- Local API calls use the Vite `/api` proxy to `http://localhost:8080` by default; set `VITE_API_PROXY_TARGET` in `.env.local` to change it. `VITE_API_BASE_URL` instead changes the browser request origin; `VITE_APP_BASE_URL` configures Vite's public asset/base path. Both are embedded at build time. The lookup posts URL `id` and `rnd` as JSON to `/api/public`.
- Production serves the static `dist/` bundle; `nginx.conf` provides SPA fallback, so keep it when changing client-side routes/deployment. Docker builds the bundle and serves it with Nginx.
