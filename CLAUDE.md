# Block Explorer UI

## Project Overview

Web-based GUI for exploring Hive blockchain data. Features include:
- Block and transaction browsing
- Account search and witness information
- Balance history and market data
- Witness schedules and governance proposals
- Blockchain operations and communities explorer

**Repository**: GitLab ID 415
**Main Branch**: `develop`
**Production Branch**: `master`

## Tech Stack

- **Framework**: Next.js 16 (built with `--webpack`), React 19, TypeScript 5.9 (strict mode)
- **Styling**: Tailwind CSS 4 (CSS-first config in `styles/theme.css`), Shadcn UI (Radix UI primitives)
- **Data Fetching**: React Query (TanStack Query) 5
- **Blockchain**: @hiveio/wax 1.28.10-rc1 (Hive release line), @hiveio/healthchecker-component
- **Versions**: ccc's pnpm catalogs (`catalog:<name>` in `package.json`; `pnpm-workspace.yaml` links `npm-common-config/pnpm-config/pnpm-workspace.yaml`). Bump a catalogued package in ccc, not here
- **Charts**: ECharts 5.6.0, Recharts 2.9.2
- **Testing**: Playwright 1.64.1 (Chromium, Firefox, WebKit)
- **Runtime**: Node.js 24 (exact version from hive/common-ci-configuration's `NODE_VERSION`)

## Directory Structure

```
pages/              # Next.js page routing
components/         # React components
  ui/               # Shadcn UI base components
  home/             # Home page components
  account/          # Account-related components
  block/            # Block detail components
  Witnesses/        # Witness management
hooks/              # Custom React hooks
  api/              # API data fetching hooks
  common/           # Utility hooks (pagination, etc.)
contexts/           # React Context providers (Theme, Settings, HeadBlock)
services/           # API services (FetchingService, Hive RPC)
utils/              # Utility functions
types/              # TypeScript type definitions
i18n/               # Internationalization (11 languages)
styles/             # CSS variables for themes
tests/playwright/   # E2E test specs
scripts/            # Build and deployment scripts
docker/             # Docker configuration
```

## Working in an AIDEV workflow
When AIDEV runs you on an issue, no one is there to answer questions. GitLab CI doesn't run for AIDEV branches; the checks below are the verification.

- **Check your change:** run `aidev test run --slot quick` once, after your last edit. It runs `eslint .`, `tsc --noEmit` and the Jest unit tests. `--slot full` adds `next build`.
- **Iterate:** `.aidev/run-checks.sh dev unit` (or `lint` / `typecheck` / `build`) runs one step.
- **Package manager:** pnpm 10.33 (`pnpm-lock.yaml`), not npm.
- **Dependencies:** a change to `pnpm-lock.yaml` or `.npmrc` needs a new test image, built on ccc's `node-test-tools:develop`. Run `.aidev/runtime/build.sh --push` and put the printed reference in `.aidev/project.yaml` `environment.image` in the same commit (see `.aidev/README.md`).
- **The Playwright e2e tests** hit the live API and are not part of the AIDEV slots yet. Don't rely on them to verify a change.

## Development Commands

```bash
# Install (versions come from the npm-common-config submodule's catalogs)
git submodule update --init
pnpm install

# Development
npm run dev                    # Start dev server (localhost:5000)

# Build
npm run build                  # Production build
npm run build:standalone       # Standalone build for Docker

# Lint
npm run lint                   # Run ESLint

# E2E Tests
npm run pw:test:local          # All browsers
npm run pw:test:local:chromium # Chromium only
npm run pw:test:local:firefox  # Firefox only
npm run pw:test:local:webkit   # WebKit only
```

**Docker:**
```bash
scripts/build_instance.sh --node-version=<version> "$(pwd)"
scripts/run_instance.sh --image=<img> --api-endpoint=<api> --port=5000

# Or with Docker Compose
cd docker && docker compose up --detach
```

## Key Files

| File | Purpose |
|------|---------|
| `Config.ts` | API endpoints, pagination sizes, precision settings, refresh intervals |
| `next.config.js` | Next.js config (standalone output, image domains, base path) |
| `styles/theme.css` | Tailwind CSS 4 config (`@theme`) and theme color variables |
| `tsconfig.json` | TypeScript config (strict mode, path aliases `@/*`) |
| `playwright.config.ts` | E2E test configuration |
| `.gitlab-ci.yml` | CI/CD pipeline definition |
| `services/FetchingService.ts` | API wrapper using Wax library |
| `services/Hive.ts` | Hive node RPC calls |

## Coding Conventions

**Components**: Functional components with `React.FC<Props>`, PascalCase filenames
```typescript
interface ComponentProps {
  prop1: string;
  prop2?: number;
}

const MyComponent: React.FC<ComponentProps> = ({ prop1, prop2 }) => {
  return <div>Content</div>;
};

export default MyComponent;
```

**Hooks**: Custom API hooks use React Query with `useQuery`:
- `queryKey` arrays for cache management
- `placeholderData: keepPreviousData` for smooth pagination
- `enabled` for conditional fetching

**Naming**:
- Components: PascalCase
- Hooks: `use` prefix (useBalanceHistory, usePagination)
- Context: PascalCase + "Context" suffix

**Styling**:
- Tailwind CSS utility classes (primary)
- CSS variables for theme colors (`--color-*`)
- Dark mode via `dark:` prefix

**Path Aliases**: `@/*` maps to project root

## CI/CD Notes

**GitLab CI Pipeline Stages:**
1. **build** - Docker images (root `/` and subdirectory `/explorer` variants)
2. **test** - ESLint + Playwright E2E (3 browsers × 5 shards = 15 parallel jobs)
3. **test-report-aggregate** - Merge Playwright reports
4. **deploy** - Manual staging/test deployments
5. **cleanup** - Stop deployed instances

**Runner Tags:**
- `public-runner-docker`: build/lint/test jobs
- `hs-bexplorer`: deployment jobs

**Cache Key**: `block-explorer-ui-cache-1` (caches `.npm/`, `.next/`)

**Protected Tags**: `v*`, `0*`, `1*` push to registry-upload.hive.blog

## Environment Variables

**Build-time:**
```
NEXT_PUBLIC_COMMIT_HASH=<git-short-sha>
NEXT_PUBLIC_BASE_PATH=<subdirectory-path>
```

**Runtime:**
```
PORT=5000
REACT_APP_API_ADDRESS=https://api.hive.blog
REACT_APP_HIVE_BLOG_API_ADDRESS=https://api.hive.blog
```

**Theme Customization**: 26 color variables (REACT_APP_COLOR_*) for light/dark themes

## API Integration

- REST API via `FetchingService.ts` using Wax library
- Hive Node RPC via `services/Hive.ts`
- Default node providers: api.hive.blog, anyx.io, ausbit.dev, etc.
- Error handling through React Query

## Testing

Playwright E2E tests in `/tests/playwright/e2e/`:
- 3 browsers: Chromium, Firefox, WebKit
- 5 shards for parallel CI execution
- Traces retained on failure with screenshots
