# Praga Barbearia — website preview

Static Next.js monorepo, built for a non-indexed independent presentation proposal.

Preview: https://freela-mgmt.github.io/praga-barbearia/

Documentation: https://freela-mgmt.github.io/praga-barbearia/docs/

## Build

Use Node22 and pnpm10.32.1. Run `pnpm install --frozen-lockfile`, `pnpm changelog`, `pnpm build`, then `node scripts/assemble-pages.mjs`. The Pages workflow publishes web and docs only. No Firebase deployment.

## Scope

T0: official business content, three service feature cards, eleven provider-qualified prices, current team information, real work videos, founder story, map and direct contact. Booking opens the existing official BUK service; no appointment data is collected here. No backend, checkout or authentication.

## Architecture

CMS/config ports, JSON adapters, Zod validation and ContentFactory configured by shift keys. `infra.cms.provider=json`; `infra.config.provider=json` or `env`. Theme tokens and UI components are separate packages. Locale pt-PT; project docs en-US. All copy lives in CMS JSON.

## Design and evidence

Porem homepage engineering controls structure, responsive layout and motion. UI/UX Pro Max controls palette and Inter typography. Original reference media is never published. Praga media provenance is described in design-assets/media-manifest.json; raw research, comparison captures and recordings stay local and are excluded from Git. Instagram original-photo coverage remains8/10; nine real videos collected, five selected for this preview. WhatsApp catalogue access was blocked and no import is claimed.

## Verification

Build/export, direct browser visual/functional/media checks, reference comparison and Lighthouse before/after. Automated tests, lint, Storybook and coverage are disabled by default. Preview robots remain noindex. Production domain and final backend release, if needed, are separate work.
