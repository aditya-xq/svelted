# Svelted

An opinionated starter template for SvelteKit projects — the fastest and most efficient way to build personal webapps with coding agents.

## What's inside

| Tool | Purpose |
| --- | --- |
| [SvelteKit 2](https://svelte.dev/docs/kit) | Full-stack framework |
| [Svelte 5](https://svelte.dev/docs/svelte) | UI with runes |
| [Vite 8](https://vite.dev/) | Dev server & bundler |
| [TypeScript](https://www.typescriptlang.org/) | Type safety |
| [Biome](https://biomejs.dev/) | Formatting & linting (tabs, double quotes) |
| [Vitest](https://vitest.dev/) | Unit testing |
| [Playwright](https://playwright.dev/) | End-to-end testing |
| [pnpm](https://pnpm.io/) | Package manager |

## Prerequisites

- Node.js >= 22 (enforced via `engines` in `package.json`)
- pnpm 11 (pinned via `packageManager`; Corepack installs it automatically)

## Getting started

```sh
# install dependencies
pnpm install

# start the dev server
pnpm dev

# or open the app in a new browser tab
pnpm dev -- --open
```

## Scripts

```sh
pnpm build        # production build
pnpm preview      # preview the production build
pnpm check        # type-check with svelte-check
pnpm check:watch  # type-check in watch mode
pnpm lint         # lint & format-check with Biome
pnpm format       # auto-format with Biome
pnpm test         # run unit tests once (vitest)
pnpm test:watch   # run unit tests in watch mode
pnpm test:e2e     # run Playwright e2e tests
```

## Code style

Formatting and linting are handled entirely by Biome (`biome.json`): tab indentation, double quotes, recommended lint rules, and automatic import organization.

## TypeScript

Type-checking runs on the native TypeScript compiler (tsgo) via svelte-check. This requires two devDependencies:

- `typescript@~6` — used by the editor and tooling
- `@typescript/native` (aliased to TypeScript 7) — the native binary `pnpm check` drives with `--tsgo`

Keep both entries; removing either breaks `pnpm check`.

## Testing

- Unit tests: colocate `*.test.ts` / `*.spec.ts` files (Vitest picks them up automatically)
- E2E tests: add specs to `tests/` — Playwright builds and serves the app (`pnpm build && pnpm preview` on port 4173) before running

## CI

The GitHub Actions workflow (`.github/workflows/playwright.yml`) runs two jobs on every push/PR to `main`: a fast quality gate (lint, type-check, unit tests, build) and a Playwright e2e job that uploads the HTML report as an artifact.

## Deployment

Uses `@sveltejs/adapter-auto` by default. Install an [adapter](https://svelte.dev/docs/kit/adapters) matching your target environment when deploying.

## License

[MIT](LICENSE)
