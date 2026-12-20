# Kawsar Design (`kawsar.zenvq.com`)

## 1. Identity & Stack
- **Purpose:** Pixel-accurate replica of `https://kawsar.design/` deployed on `https://kawsar.zenvq.com/`.
- **Stack:** Next.js 14 App Router (`app/`), React 18, Tailwind CSS, `puppeteer-core` and custom integrity guard (`scripts/guard.mjs`).
- **Deploy Target:** Cloudflare Pages (`kawsar`, `kawsar.zenvq.com`, Git `main` auto-deploy enabled).
- **GitHub:** `PusonDev/kawsar-design`.

## 2. Architecture & Directory Map
- `app/` — `layout.tsx` (canonical, OG, `Person` JSON-LD) and `page.tsx`.
- `public/` — `_headers` (SWR `s-maxage=86400`), `robots.txt` (AI crawlers allowed), `sitemap.xml`, `assets/kawsar-exact-noise.png`.
- `scripts/` — `guard.mjs` (prebuild verifier), `run-next.cjs`, `gate1-extraction.mjs`, `save-summary.mjs`.
- `_ref/` & `_audit/` — Reference files (`elements-summary.txt`, `framer-noise-source.txt` — script-referenced Tier 1).
- **Tier 1 Pointers:** [AGENTS.md](./AGENTS.md) | [LOCKED_DESIGN_SPEC.md](./LOCKED_DESIGN_SPEC.md)

## 3. Data, State & Contracts
- **Locked Pixel Specs (`AGENTS.md`):** Total desktop height `2304px` at `1440px`; Hero sheet `742px` (`#F6F5F4`); Marquee white sheet `742px`; Services `616px`; Contact `666px`; scoped `z-0` noise (no global `z-[25]`/`z-50` overlay); exact casing (`whatsApp`, `instagram`).
- **Locked Asset:** `public/assets/kawsar-exact-noise.png` verified via SHA-256 in `scripts/guard.mjs`.
- **Single Footer Rule:** Exactly one `<footer>` and one `© 2026 All rights reserved.` node.

## 4. Environment & Commands
- **Env Var Names Only:** `CLOUDFLARE_API_TOKEN` (for `wrangler pages deploy`).
- **Commands:**
  - `npm run dev` — Local dev (`node scripts/run-next.cjs dev`)
  - `npm run guard` — Prebuild integrity gate
  - `npm run build` — Runs `prebuild` guard then build (`out/`)
  - `npm run ship` — Build + `npx wrangler pages deploy out --project-name=kawsar --branch=main --commit-dirty=true`

## 5. Architectural Invariants & Gotchas
- **Deploy Rule:** Never stop at localhost — verify live `https://kawsar.zenvq.com` returns `200 OK` after edits.
- **No Drift:** Zero unapproved theme/layout edits; zero Oxford commas (updated `guard.mjs` `REQUIRED_STRINGS` to match); return link to `https://zenvq.com`.

## 6. Active Work & Rolling Log
- **Current Focus:** Maintain `100%` live audit score (`70ms` latency, `100%` Security/SEO/Speed) and `100/100` `slop_linter` pass.
- **2026-12-20:** Bootstrapped `CONTEXT.md`.
- **2026-12-19:** `2de5379` updated `guard.mjs` + SWR `_headers` + deployed live (`100% PASS`); `3f2bc93` removed `Seamless` and 1 Oxford comma; `fd98e6d` added canonical, JSON-LD, sitemap and AI `robots.txt`.
