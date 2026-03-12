# Trello Clone

A Trello-like kanban board built with Next.js 15, Prisma, and SQLite.

## Tech Stack

- **Framework**: Next.js 15 (App Router, Server Components)
- **Styling**: Tailwind CSS v4
- **Database**: SQLite via Prisma ORM
- **Language**: TypeScript

## Project Structure

```
src/
  app/           # Next.js App Router pages and API routes
    api/         # REST API routes (use Route Handlers)
    page.tsx     # Homepage (board list)
  components/    # React components
  lib/
    prisma.ts    # Prisma client singleton
  generated/
    prisma/      # Generated Prisma client
prisma/
  schema.prisma  # Database schema
  dev.db         # SQLite database file
```

## Database Models

- **Board** — has many Columns
- **Column** — belongs to Board, has many Cards, has position for ordering
- **Card** — belongs to Column, has many Labels, has position for ordering
- **Label** — many-to-many with Cards, has name and color

## Commands

- `npm run dev` — Start dev server
- `npx prisma migrate dev` — Run migrations after schema changes
- `npx prisma studio` — Open database GUI
- `npm run build` — Build for production
- `npm run lint` — Run ESLint

## Conventions

- Use Next.js App Router (not Pages Router)
- Use Server Components by default, add "use client" only when needed
- API routes go in `src/app/api/` using Route Handlers
- Import Prisma client from `@/lib/prisma`
- Use Tailwind CSS for all styling (no CSS modules)
- Keep components in `src/components/`
- After making changes, always run `npm run build` to verify
