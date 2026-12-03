# MusiStash Mobile

**React Native · Expo 54 · TypeScript (strict) · Supabase**

The iOS and Android app for [MusiStash](https://musistash.com/): a music discovery and **paper-trading** platform where fans find independent artists, follow their projects, and simulate backing them with a virtual portfolio before any real-money launch. Artists get rich profiles and can create funding projects.

> Paper trading only. No real money, securities, ownership or financial returns are offered.

## Highlights

- **Robinhood-style portfolio:** a large live value header, a 1D–ALL range selector, scrubbable charts, positions and buying power, all backed by a paper-wallet ledger.
- **Custom interactive line chart with zero native dependencies:** built from plain `View` segments with a `PanResponder` scrubber, so it ships without rebuilding the native dev client.
- **Artist experience:** cinematic artist profiles, discovery feed, and artist-created funding projects.
- **Supabase backend:** Auth, Postgres with row-level security, Storage, and Edge Functions.
- **Feature-flagged rollout:** paper trading, the agentic manager and the waitlist can each be turned on or off independently.

## Tech stack

| Area | Tools |
| --- | --- |
| App | Expo 54, React Native 0.81, React 19, TypeScript (strict), React Navigation 7 |
| State & data | React Context, AsyncStorage paper-wallet ledger, Supabase JS |
| Backend | Supabase (Postgres + RLS, Auth, Storage, Edge Functions) |
| Builds | EAS Build (iOS and Android) |

## Project structure

```
App.tsx                 Navigation: tabs, stacks, header and menu
src/
  config/               Feature flags
  styles/theme.ts       Design tokens (dark violet design system)
  lib/supabase.ts       Supabase client
  contexts/             Auth state
  features/
    auth/               Welcome, login, registration, role selection
    artists/            Profiles, artist creation
    explore/            Discovery feed
    paper-trading/      Wallet service, portfolio screen, charts, trade flow
    social/, posts/     Following, posts and engagement
    ai/                 AI features
    profile/, settings/, notifications/, waitlist/
supabase/               Migrations and Edge Functions
```

## Running locally

```bash
npm install
npx expo start --dev-client
```

Engineering details (codebase map, database schema, design system, known issues) are in **[docs/HANDOFF.md](./docs/HANDOFF.md)**.
