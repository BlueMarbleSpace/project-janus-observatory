# Project Janus Observatory

An interactive, evidence-backed web atlas and alien-observer simulator built around [Blue Marble Space Institute of Science's](https://bmsis.org/) **Project Janus** — ten self-consistent scenarios for Earth's future technosphere over the next millennium, and what an observer around another star could and could not detect of each.

## Scientific Framing

- **Possibilities, not predictions:** The ten Project Janus scenarios (`S1`–`S10`) are self-consistent possibilities across a structured morphological space, not forecasts, rankings, or probability distributions.
- **Non-detection is not proof of absence:** When an observing strategy does not detect a technosignature in a given scenario, the interface reports it as not detected or not evaluated for that method — never as evidence of no technology.
- **Source-backed values only:** Every published metric, atmospheric fingerprint, and observability cell traces back to canonical data generated from the Project Janus literature with explicit source locators (`data/sources/manifest.json` and `data/canonical/`).
- **Clear provenance boundaries:** Reported values, deterministic derivations, independent model reimplementations, interpretive 3D artwork, and optional model-generated research responses are strictly separated.

## Experience & Modes

| Route                                                | Mode                          | Description                                                                                                                        |
| ---------------------------------------------------- | ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `/`                                                  | **Story**                     | Scroll-driven visual essay introducing the ten scenarios, faceted Blender-authored worlds, and the remote-observer perspective.    |
| `/observatory`                                       | **Observatory**               | Deterministic alien-observer simulator comparing published detectability across observing strategies and instruments.              |
| `/atlas`, `/atlas/s1`–`/atlas/s10`                   | **Atlas**                     | Scenario explorer with URL-backed multi-way comparisons, timelines, methods, and SHA-256 verified JSON/CSV downloads.              |
| `/research/resilience`                               | **Collapse-Recovery Rebuild** | Independent reimplementation of the Project Janus collapse-and-recovery model validated against published aggregates.              |
| `/research`                                          | **Research Companion**        | Optional, server-only citation-backed Q&A over the Janus corpus (disabled by default; never generates canonical scientific facts). |
| `/methods`, `/sources`, `/accessibility`, `/privacy` | **Reference**                 | Methodology, full source and asset rights ledger, keyboard/reduced-motion/no-WebGL accessibility notes, and privacy policy.        |

The core experience works without AI providers and without WebGL (providing semantic HTML tables, disclosures, keyboard navigation, and reduced-motion states).

## Source Literature

1. Haqq-Misra, J., Profitiliotis, G., & Kopparapu, R. (2025). _Projections of Earth's Technosphere: Scenario Modeling, Worldbuilding, and Overview of Remotely Detectable Technosignatures._ Technological Forecasting and Social Change. [DOI: 10.1016/j.techfore.2025.124194](https://doi.org/10.1016/j.techfore.2025.124194) · [arXiv:2409.00067v3](https://arxiv.org/abs/2409.00067v3) (CC BY 4.0)
2. Haqq-Misra, J., Profitiliotis, G., & Vidal, C. (2025). _Projections of Earth's Technosphere: Luminosity and Mass as Limits to Growth._ Acta Astronautica. [DOI: 10.1016/j.actaastro.2025.01.048](https://doi.org/10.1016/j.actaastro.2025.01.048) · [arXiv:2410.23420v4](https://arxiv.org/abs/2410.23420v4) (CC BY 4.0)
3. Haqq-Misra, J., Kopparapu, R. K., & Profitiliotis, G. (2025). _Projections of Earth's Technosphere: Strategies for Observing Technosignatures on Terrestrial Exoplanets._ The Astrophysical Journal Letters. [DOI: 10.3847/2041-8213/ae23c6](https://doi.org/10.3847/2041-8213/ae23c6) · [arXiv:2511.20329v2](https://arxiv.org/abs/2511.20329v2) (CC BY 4.0)
4. Haqq-Misra, J., & Profitiliotis, G. (2026). _Projections of Earth's Technosphere: Governance and Freedom in Space._ Space Education and Strategic Applications. [DOI: 10.18278/sesa.5.4.12](https://doi.org/10.18278/sesa.5.4.12) (CC BY-ND 4.0)
5. Blanco, C., Haqq-Misra, J., & Profitiliotis, G. (2026). _Projections of Earth's Technosphere: Civilization Collapse-Recovery Dynamics and Detectability._ [arXiv:2604.13774v1](https://arxiv.org/abs/2604.13774v1) (CC BY 4.0)
6. Haqq-Misra, J., Profitiliotis, G., & Kopparapu, R. (2025). _Project Janus Scenario Pipeline Documents (S01–S10)._ [Zenodo: 10.5281/zenodo.11174443](https://zenodo.org/records/11174443) (cited and linked; not redistributed)

## Repository Structure

| Path                          | Purpose                                                                                                                                                                                                                                                                                                                                         |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `apps/web/`                   | Next.js 16 App Router application (React 19, TypeScript, React Three Fiber / Three.js, D3, GSAP, Playwright E2E suite).                                                                                                                                                                                                                         |
| `packages/domain/`            | Shared Zod schemas, canonical types, and deterministic scientific/observatory domain utilities.                                                                                                                                                                                                                                                 |
| `packages/agent/`             | Bounded, allowlisted retrieval and tool contracts for the optional Research Companion.                                                                                                                                                                                                                                                          |
| `pipeline/`                   | Reproducible Python (`uv`, Pydantic, Polars) ingestion and canonical artifact generator.                                                                                                                                                                                                                                                        |
| `data/`                       | Source lock (`sources/manifest.json`), reviewed canonical tables (`canonical/`), deterministic outputs (`generated/`), and asset rights ledger (`assets/ledger.json`).                                                                                                                                                                          |
| `assets/blender/`             | Editable Blender source scenes (`.blend`) for the 11 faceted worlds and 59 web `.glb` exports (see [`assets/blender/README.md`](assets/blender/README.md)).                                                                                                                                                                                     |
| `experiments/resilience-lab/` | Independent Python reimplementation and 20,000-run seeded validation suite for the collapse-recovery model (see [`experiments/resilience-lab/README.md`](experiments/resilience-lab/README.md)).                                                                                                                                                |
| `experiments/concordia/`      | Optional isolated policy-council comparison scaffold (see [`experiments/concordia/README.md`](experiments/concordia/README.md)).                                                                                                                                                                                                                |
| `docs/`                       | Deployment runbook ([`OPERATIONS_RUNBOOK.md`](docs/OPERATIONS_RUNBOOK.md)), source reproducibility ([`SOURCE_REPRODUCIBILITY.md`](docs/SOURCE_REPRODUCIBILITY.md)), hybrid retrieval ([`HYBRID_RETRIEVAL.md`](docs/HYBRID_RETRIEVAL.md)), and 3D world art direction ([`BLENDER_WORLD_ART_DIRECTION.md`](docs/BLENDER_WORLD_ART_DIRECTION.md)). |

## Local Development

### Prerequisites

- **Node.js** `>=24 <27` (see `.nvmrc`)
- **pnpm** `10.10.0` (managed via Corepack)
- **Python** `3.12+` and **`uv`** (for data pipeline and resilience-lab checks)

### Quick Start

```bash
pnpm install --frozen-lockfile
pnpm dev
```

Open `http://localhost:3000`. No API keys, database, or external services are required for local development or the core public release.

### Verification

```bash
# Sync Python environments (once)
uv sync --project pipeline --extra dev --locked
uv sync --project experiments/resilience-lab --extra dev --locked

# Full workspace verification (formatting, lint, typecheck, tests, Python & resilience gates,
# source/data/asset/link validators, production build, and bundle budgets)
pnpm check

# End-to-end Playwright and accessibility checks
pnpm test:e2e
```

For strict end-to-end source-PDF verification and deterministic regeneration, see [`docs/SOURCE_REPRODUCIBILITY.md`](docs/SOURCE_REPRODUCIBILITY.md).

## Deployment

### AWS Amplify Hosting (Recommended)

This repository includes [`amplify.yml`](amplify.yml) preconfigured for AWS Amplify Hosting:

1. In the **AWS Amplify Console**, connect `BlueMarbleSpace/project-janus-observatory` on branch `main`.
2. Select **My app is a monorepo** and set the app root directory to **`apps/web`**.
3. Configure environment variables in Amplify (see `.env.example` and [`docs/OPERATIONS_RUNBOOK.md`](docs/OPERATIONS_RUNBOOK.md)):
   - `JANUS_PUBLIC_BASE_URL` — final HTTPS origin (e.g. `https://janus.bluemarblespace.org`, no trailing slash)
   - `JANUS_RESEARCH_PREVIEW_ENABLED=false`
   - `JANUS_AGENT_LIVE_ENABLED=false`
   - `JANUS_ENABLE_HTTPS_UPGRADE=true` (enable once HTTPS is active on the final custom domain)
4. Attach your custom domain in Amplify Hosting and add the generated DNS records in your registrar.

### Cloudflare Workers (Optional)

The web application also supports deployment to Cloudflare Workers via `@opennextjs/cloudflare` (`apps/web/wrangler.jsonc`):

```bash
JANUS_PUBLIC_BASE_URL=https://your-domain.example pnpm deploy:cloudflare
```

See [`docs/OPERATIONS_RUNBOOK.md`](docs/OPERATIONS_RUNBOOK.md) for preflight checks, security headers, health verification (`/api/health`), and rollback procedures.

## Rights & Credits

- **Scientific Research:** Built on the published Project Janus papers by Jacob Haqq-Misra, George Profitiliotis, Ravi Kopparapu, Clément Vidal, and Celia Blanco at the Blue Marble Space Institute of Science and partner institutions.
- **Design & Engineering:** Designed and built by [Dardo](https://dardo.studio/).
- **3D Artwork & Media Provenance:** Original faceted worlds and orbital structures created in Blender and Three.js; admitted third-party textures and font licenses are tracked with checksums and attribution in [`data/assets/ledger.json`](data/assets/ledger.json). Link-only records (including the Zenodo pipeline PDFs and all-rights-reserved artifacts) are cited without bundling.
