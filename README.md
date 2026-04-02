# CashGrants — Verified Giving Platform

> Trust you can see. Giving you can prove.

## Monorepo Structure

```
cashgrants/
├── apps/
│   ├── web/          # Next.js — Web App + API Routes (mobile-first)
│   └── mobile/       # Bare React Native — iOS & Android
├── packages/
│   └── shared/       # Shared types, constants, utilities
├── database/
│   └── schema.sql    # Full PostgreSQL schema
└── package.json      # Yarn workspaces root
```

## Getting Started

### Prerequisites
- Node.js 18+
- Yarn 1.22+
- PostgreSQL 15+

### Install dependencies
```bash
yarn install
```

### Run the web app
```bash
yarn web
```

### Run the mobile app
```bash
yarn mobile
```

## Environment Variables
See `.env.example` in each app folder. Copy to `.env.local` and fill in your values.

## Tech Stack
| Layer | Technology |
|-------|-----------|
| Web + API | Next.js 14 (App Router) |
| Mobile | Bare React Native 0.73 |
| Database | PostgreSQL + pgvector |
| Payments (NGN) | Paystack |
| Payments (Diaspora) | Flutterwave |
| ID Verification | Smile Identity / Prembly |
| File Storage | Cloudinary |
| Notifications | Termii (SMS) + Firebase (Push) + SendGrid (Email) |
| Auth | JWT + OAuth2 |

## Docs
- See `/docs` folder for architecture diagrams and API reference (coming soon).
- See `/database/schema.sql` for the full database schema.
