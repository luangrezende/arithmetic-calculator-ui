# Arithmetic Calculator UI

[![CI](https://github.com/luangrezende/arithmetic-calculator-ui/actions/workflows/ci-cd.yml/badge.svg)](https://github.com/luangrezende/arithmetic-calculator-ui/actions/workflows/ci-cd.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

React + TypeScript web client where signed-in users run arithmetic expressions against a credit balance and review their operation history.

Part of the Arithmetic Calculator system: **UI** (this repo) · [User API](https://github.com/luangrezende/arithmetic-calculator-user-api) (sign-up, JWT login, account balance) · [Operation API](https://github.com/luangrezende/arithmetic-calculator-operation-api) (the calculations).

![Sign-in page of the Arithmetic Calculator UI running locally](docs/images/sign-in.png)

## What it does

- Sign up, sign in and sign out; access tokens are renewed through the refresh endpoint when a request fails with 401 (`src/services/axios/axios-interceptor.ts`).
- Runs an operation: pick an operation type, type an expression (for example `2 + 3 * 4`) or generate a random string.
- Shows the account balance and lets the user add credit.
- Lists past operations with search and pagination, and deletes them.
- Dashboard with charts, light/dark theme toggle and a responsive layout.

Routes: `/sign-in`, `/sign-up`, `/forgot-password`, `/session-expired`, `/404` are public; `/` (dashboard) and `/operation` require a session.

## Quick start

Requires Node.js 20 (see `.nvmrc`) and a running deployment of the two APIs behind one API Gateway base URL.

```bash
git clone https://github.com/luangrezende/arithmetic-calculator-ui.git
cd arithmetic-calculator-ui
npm ci
echo "VITE_API_BASE_URL=https://<your-api-gateway>/<stage>" > .env.local
npm run dev
```

Open `http://localhost:3040`. Without `VITE_API_BASE_URL` the client calls `http://localhost:3000`.

## Configuration

| Variable | Used for |
|---|---|
| `VITE_API_BASE_URL` | Base URL for both APIs (`src/config/api-config.ts`). Defaults to `http://localhost:3000`. |

The client calls these paths on that base URL:

| Path | API |
|---|---|
| `/api/auth/login`, `/api/auth/logout`, `/api/auth/refresh`, `/api/auth/register` | User API |
| `/api/user/profile`, `/api/user/account/balance` | User API |
| `/api/operation/types`, `/api/operation/records`, `/api/operation/dashboard` | Operation API |

Requests carry the access token as `Authorization: Bearer <token>`.

## Project structure

```
src/
├── components/   shared UI (inputs, buttons, charts, navigation)
├── config/       API base URL and endpoint constants
├── context/      auth, balance, notifications and theme state
├── features/     add-credit and auth (sign-in, sign-up, forgot-password)
├── layouts/      auth and dashboard layouts
├── pages/        home (dashboard), operation, session-expired, not-found
├── routes/       router and private-route handling
├── sections/     operation and overview views
└── services/     axios client and API calls
```

Built with Vite, React 18, MUI and Tailwind CSS.

## What it does not do

- There are no automated tests: `npm test` only prints "No tests specified" and exits 0.
- Password reset is not implemented: the forgot-password form only shows a success toast and redirects to sign-in (`forgot-password-view.tsx`); it calls no API.

## Development

```bash
npm run lint         # ESLint
npm run type-check   # tsc --noEmit
npm run fm:check     # Prettier check (fm:fix applies it)
npm run build        # tsc + vite build into dist/
npm run preview      # serve the build on port 3040
```

CI (`.github/workflows/ci-cd.yml`) runs lint, type check and build on every push and pull request to `main`. A manual `workflow_dispatch` run also syncs `dist/` to S3, invalidates CloudFront and publishes a GitHub release.

## License

MIT, see [LICENSE](LICENSE). The UI is based on the Minimal UI template, whose MIT license is kept in [LICENSE.md](LICENSE.md).
