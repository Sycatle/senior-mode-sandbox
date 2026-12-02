# senior-mode-sandbox

<!-- At most 80 lines: what an agent cannot derive from the code. History and decisions go in docs/. -->

## Commands
- Install: `npm install`
- Dev: `npm run dev`
- Lint: `npm run lint`
- Typecheck: `npm run typecheck`
- Test: `npm test` (Vitest)
- Build: `npm run build`

## Code map
- `src/app/`: Next.js App Router (layout, pages, CSS modules)
- `src/lib/`: pure helpers with colocated `*.test.ts` (e.g. `price.ts`)
- `docs/`: architecture, specs, ADRs

## Pitfalls
- Next.js 16: APIs differ from training data; read `node_modules/next/dist/docs/` before writing code (see `AGENTS.md`).
- Prices are integer cents; `formatPrice` in `src/lib/price.ts` is the only place that converts to euros.

