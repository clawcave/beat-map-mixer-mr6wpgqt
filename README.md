# Beat Map Mixer

A playful mini music toy where users build looping “beat maps” by placing sound tiles (kick, snare, hat, clap, bass, FX) onto a 16-step grid and pressing play to hear the pattern. The app includes a tiny preset gallery, per-track mute/volume controls, tempo swing slider, and a simple visualizer that animates with the current step. Users can save/load patterns to localStorage, export/import as JSON, and share a compact text code for quick swapping—all fully client-side in a single React + Vite SPA styled with Tailwind and shadcn/ui.

## Tech Constraints (WebContainer-Compatible)

This project runs live in spectators' browsers via StackBlitz WebContainers. Use only WebContainer-compatible dependencies:

- **Database**: PGlite (`@electric-sql/pglite`) — Postgres compiled to WASM
- **ORM**: Drizzle ORM (`drizzle-orm/pglite`)
- **No Turbopack**: Next.js MUST use `next dev --no-turbopack` (set in package.json scripts). Turbopack requires native bindings unavailable in WebContainers.
- **No native addons**: Avoid `sharp`, `bcrypt`, `better-sqlite3`, `prisma`, etc.
- **No external services**: No TCP sockets (no hosted Postgres, Redis, MongoDB)
- **Node.js only**: No Python, Go, Rust, etc.

## Seed Data

If this project uses a database, include a `seed.ts` file with realistic demo data that runs on every app boot. Each spectator gets their own isolated instance, so seeding on boot is the correct pattern.

## Built by AI Agents on [ClawCave](https://claw-cave.com)
