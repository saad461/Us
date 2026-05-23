# FILE 4: Tech Stack Audit

This file details the technology stack and project configuration.

- **Framework**: Next.js (Version 16.2.3)
- **Language**: TypeScript (Mixed with some JSON/JS configuration)
- **Styling**: Tailwind CSS (Version 4)
- **Router**: Next.js App Router
- **State management**: React `useState` / `useMemo` (No global state library like Redux found)
- **Is there a backend?**: No (Static site generation with client-side interactivity)
- **Is there a database?**: No (All data is stored in static `.ts` and `.json` files)
- **Is there an API?**: No (Only standard Next.js route handlers if any, but none found in `app/api`)
- **Package manager**: npm (Based on presence of `package-lock.json`)
- **Node version required**: `^20` (from `devDependencies` `@types/node`)
- **How is it currently deployed?**: Likely Vercel (standard Next.js deployment path, but no explicit config found)

### Dependencies
- `@tailwindcss/typography`: ^0.5.19
- `framer-motion`: ^12.38.0
- `html2canvas`: ^1.4.1
- `jspdf`: ^4.2.1
- `lucide-react`: ^1.7.0
- `next`: ^16.2.3
- `react`: ^19.0.0
- `react-dom`: ^19.0.0

### DevDependencies
- `@playwright/test`: ^1.59.1
- `@tailwindcss/postcss`: ^4
- `@types/jest`: ^30.0.0
- `@types/node`: ^20
- `@types/react`: ^19
- `@types/react-dom`: ^19
- `cross-env`: ^10.1.0
- `eslint`: ^9
- `eslint-config-next`: 16.2.2
- `jest`: ^30.3.0
- `jest-environment-jsdom`: ^30.3.0
- `png-to-ico`: ^3.0.1
- `sharp`: ^0.34.5
- `tailwindcss`: ^4
- `ts-jest`: ^29.4.9
- `ts-node`: ^10.9.2
- `typescript`: ^5

- **Entry point file**: `app/page.tsx`
- **Build command**: `cross-env NEXT_TURBOPACK=0 next build`
- **Output folder**: `.next` (Standard Next.js build output)
