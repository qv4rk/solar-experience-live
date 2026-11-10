# Solar Experience (live)

A static, client-only build of the orrery app from [qv4rk/solar_exprrience](https://github.com/qv4rk/solar_exprrience), so it can run on GitHub Pages without the Grok App Builder host, auth, or a server.

**Live:** https://qv4rk.github.io/solar-experience-live/

The original export kept the 3D cosmos, orbit math, eclipse catalog, letters, and chart code, but did not include the app shell. This repo adds a lightweight HUD and drops the TanStack Start / Nitro / Better Auth / PGLite stack.

## Run locally

```bash
npm ci
npm run dev
```

Then open http://localhost:8080/solar-experience-live/ (`vite.base` is set to `/solar-experience-live/` to match GitHub Pages).

```bash
npm run build
npm run preview
```

Preview is at http://localhost:4173/solar-experience-live/.
