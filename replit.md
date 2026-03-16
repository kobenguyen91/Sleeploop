# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)

## Structure

```text
artifacts-monorepo/
├── artifacts/              # Deployable applications
│   ├── api-server/         # Express API server
│   └── sleep-cycle/        # Sleep Cycle Expo mobile app
├── lib/                    # Shared libraries
│   ├── api-spec/           # OpenAPI spec + Orval codegen config
│   ├── api-client-react/   # Generated React Query hooks
│   ├── api-zod/            # Generated Zod schemas from OpenAPI
│   └── db/                 # Drizzle ORM schema + DB connection
├── scripts/                # Utility scripts (single workspace package)
│   └── src/                # Individual .ts scripts
├── pnpm-workspace.yaml     # pnpm workspace
├── tsconfig.base.json      # Shared TS options
├── tsconfig.json           # Root TS project references
└── package.json            # Root package with hoisted devDeps
```

## Sleep Cycle App (`artifacts/sleep-cycle`)

Expo React Native sleep optimization app targeting Android with dark mode UI (deep blue & dark purple theme).

### Features

- **Home Screen**: Wake time picker → calculates optimal bedtimes via 90-min sleep cycle formula
- **Sleep Cycle Cards**: Color-coded cards (6 cycles=teal/ideal, 5 cycles=blue/good, 4 cycles=purple/ok)
- **Set Alarm**: Taps open Android intent to set system alarm (expo-intent-launcher)
- **Smart Reminder**: Push notification reminders via expo-notifications; 2 quick actions (Sleep Now / Snooze 15m)
- **Persistence**: AsyncStorage saves wake time + reminder settings

### Formula

`T_sleep = T_wake - (1.5 × n) - 15 minutes`  where n = 4, 5, or 6 cycles

### Key Files

- `app/_layout.tsx` — Root layout with SleepProvider, QueryClient, fonts
- `app/(tabs)/_layout.tsx` — Tab layout with NativeTabs/liquid glass + classic fallback
- `app/(tabs)/index.tsx` — Main home screen
- `components/WakeTimePicker.tsx` — Custom time picker modal
- `components/SleepCycleCard.tsx` — Bedtime option cards with alarm button
- `components/SmartReminderCard.tsx` — Notification settings card
- `components/MoonPhaseHeader.tsx` — Animated hero header with floating moon
- `components/SleepInfoCard.tsx` — Info metrics row
- `context/SleepContext.tsx` — Global state + notification scheduling
- `constants/colors.ts` — Dark mode color palette (deep blue, purple, teal accents)

### Tech Stack

- Expo SDK 54, expo-router 6
- expo-notifications ~0.32.16
- expo-intent-launcher ~13.0.8
- AsyncStorage, @nkzw/create-context-hook
- react-native-reanimated for animations
- expo-linear-gradient, expo-haptics

## TypeScript & Composite Projects

Every package extends `tsconfig.base.json` which sets `composite: true`. The root `tsconfig.json` lists all packages as project references.

## Root Scripts

- `pnpm run build` — runs `typecheck` first, then recursively runs `build` in all packages
- `pnpm run typecheck` — runs `tsc --build --emitDeclarationOnly` using project references

## Packages

### `artifacts/api-server` (`@workspace/api-server`)

Express 5 API server. Routes live in `src/routes/`.

### `lib/db` (`@workspace/db`)

Database layer using Drizzle ORM with PostgreSQL.

### `lib/api-spec` (`@workspace/api-spec`)

OpenAPI 3.1 spec + Orval codegen config.

Run codegen: `pnpm --filter @workspace/api-spec run codegen`

### `scripts` (`@workspace/scripts`)

Utility scripts package.
