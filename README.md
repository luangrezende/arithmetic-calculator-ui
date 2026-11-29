# Arithmetic Calculator UI

![Build Status](https://img.shields.io/github/actions/workflow/status/luangrezende/arithmetic-calculator-ui/ci-cd.yml?branch=main&style=flat-square&logo=github)
![Version](https://img.shields.io/github/v/release/luangrezende/arithmetic-calculator-ui?style=flat-square&logo=github)
![React](https://img.shields.io/badge/React-18.3-61DAFB?style=flat-square&logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?style=flat-square&logo=typescript)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-38B2AC?style=flat-square&logo=tailwind-css)
![Vite](https://img.shields.io/badge/Vite-6.0-646CFF?style=flat-square&logo=vite)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

A modern, responsive web application for performing arithmetic calculations with user authentication, credit management, and operation history. Built with React, TypeScript, and Tailwind CSS.

Part of the Arithmetic Calculator system: **UI** (React, this repo) · [User API](https://github.com/luangrezende/arithmetic-calculator-user-api) (sign-up, JWT login, accounts) · [Operation API](https://github.com/luangrezende/arithmetic-calculator-operation-api) (the calculations).

## Features

- **User Authentication**: Secure login, registration, and session management
- **Operations Management**: Perform arithmetic operations and generate random strings
- **Credit System**: Manage account balance and operation costs
- **Operation History**: View, search, and delete past operations
- **Responsive Design**: Fully responsive UI with mobile-first approach
- **Dark Mode**: Toggle between light and dark themes with the theme toggle in the header
- **Real-time Updates**: Live balance updates and operation results

## Architecture

Single-page application built with Vite, React 18 and MUI + Tailwind CSS. Source layout (see [Project Structure](#project-structure) for details):

```
src/
├── components/   - Reusable UI components
├── config/       - API base URL and endpoint constants
├── context/      - Auth, balance, notifications and theme contexts
├── contexts/     - Toast context
├── features/     - Feature modules (add-credit, auth)
├── hooks/        - Custom React hooks
├── layouts/      - Auth, dashboard and simple layouts
├── models/       - TypeScript models
├── pages/        - Route-level pages
├── routes/       - Router sections and helpers
├── sections/     - Page sections and views
├── services/     - API (axios) services
├── theme/        - Theme configuration
└── utils/        - Utility functions and helpers
```

## Prerequisites

- [Node.js](https://nodejs.org/) v20, as pinned in `.nvmrc` (`package.json` requires >=18; CI uses 20)
- [npm](https://www.npmjs.com/) or [yarn](https://yarnpkg.com/)
- Modern web browser with ES6+ support

## Getting Started

### Local Development

1. **Clone the repository**
   ```bash
   git clone https://github.com/luangrezende/arithmetic-calculator-ui.git
   cd arithmetic-calculator-ui
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Set up environment variables**
   ```bash
   # Create .env.local file in the root directory
   cp .env.example .env.local
   
   # Edit .env.local with your API configuration
   # For development environment:
   VITE_API_BASE_URL=https://your-api-gateway.execute-api.us-east-1.amazonaws.com/dev
   # For production environment:
   # VITE_API_BASE_URL=https://your-api-gateway.execute-api.us-east-1.amazonaws.com/prod
   ```

4. **Start the development server**
   ```bash
   npm run dev
   # or
   yarn dev
   ```

The application will be available at `http://localhost:3040`.

### Production Build

1. **Build the application**
   ```bash
   npm run build
   # or
   yarn build
   ```

2. **Preview the production build**
   ```bash
   npm run preview
   # or
   yarn preview
   ```

## Project Structure

```
arithmetic-calculator-ui/
├── public/             - Static assets
├── src/
│   ├── components/     - Reusable UI components (modern-button, modern-input, theme-toggle, ...)
│   ├── config/         - api-config.ts (base URL and endpoints)
│   ├── context/        - auth, balance, notifications and theme contexts
│   ├── contexts/       - toast context
│   ├── features/
│   │   ├── add-credit/ - Add-credit components
│   │   └── auth/       - Sign-in, sign-up and forgot-password
│   ├── hooks/          - Custom hooks
│   ├── layouts/        - auth, dashboard and simple layouts
│   ├── models/         - bank-account, dashboard, operation-record, user
│   ├── pages/          - home (dashboard), operation, not-found, session-expired
│   ├── routes/         - Route sections and helpers
│   ├── sections/       - error, operation and overview views
│   ├── services/
│   │   ├── api/        - auth-service.ts, balance-service.ts, operation-service.ts
│   │   └── axios/      - axios-interceptor.ts
│   ├── theme/          - Theme configuration
│   └── utils/          - Utilities
├── .env.example        - Environment variables template
├── .eslintrc.cjs       - ESLint configuration
├── .nvmrc              - Node version (20)
├── index.html          - Main HTML file
├── package.json        - Project dependencies
├── tsconfig.json       - TypeScript configuration
├── tailwind.config.js  - Tailwind CSS configuration
├── vercel.json         - SPA rewrite rules
├── vite.config.ts      - Vite configuration
├── LICENSE             - MIT license of this project
└── LICENSE.md          - MIT license of the Minimal UI template
```

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint
- `npm run lint:fix` - Run ESLint with autofix
- `npm run type-check` - Run TypeScript type checking
- `npm run fm:check` / `npm run fm:fix` - Check / apply Prettier formatting
- `npm run dev:host` - Start development server exposed on the network

## Key Features

### Authentication System
- JWT-based authentication with refresh tokens
- Secure session management
- Automatic token renewal
- Protected routes and API calls

### Operation Management
- Support for arithmetic operations (addition, subtraction, multiplication, division, square root)
- Random string generation
- Real-time cost calculation
- Operation history with pagination

### Credit Management
- Account balance tracking
- Operation cost deduction
- Credit addition functionality
- Real-time balance updates

### UI/UX Features
- Responsive design for all screen sizes
- Dark/light theme toggle (`src/components/theme-toggle`)
- Loading states and error handling
- Toast notifications
- Keyboard navigation support
- Accessibility compliant

## API Integration

The application integrates with the Arithmetic Calculator APIs (user and operation), defined in `src/config/api-config.ts`:

- **Base URL**: Configured via the `VITE_API_BASE_URL` environment variable (defaults to `http://localhost:3000`)
- **Authentication**: Bearer token in Authorization header
- **Endpoints**:
  - `/api/auth/login`, `/api/auth/logout`, `/api/auth/refresh`, `/api/auth/register` - Authentication
  - `/api/user/profile` - User profile
  - `/api/user/account/balance` - Account balance
  - `/api/operation/types`, `/api/operation/records`, `/api/operation/dashboard` - Operations

## Testing

There are no automated tests yet. `npm test` is a placeholder that prints "No tests specified" and exits successfully. CI runs lint, type check and build.

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## Code Style

This project uses:
- ESLint for code linting
- Prettier for code formatting
- TypeScript for type safety
- Tailwind CSS for styling

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

The UI is based on the Minimal UI template, which is also MIT licensed and kept in [LICENSE.md](LICENSE.md) (Copyright (c) 2021 Minimal UI). Both license files must be preserved.

## Acknowledgements

- [React](https://reactjs.org/)
- [TypeScript](https://www.typescriptlang.org/)
- [Tailwind CSS](https://tailwindcss.com/)
- [Vite](https://vitejs.dev/)
