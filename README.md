# Streaming Platform Frontend

Frontend repository for the multitenant SaaS video streaming platform.

## Goal

Build a web frontend that can:

- list available videos
- view video metadata
- play video using browser-native streaming and seek behavior
- integrate with backend APIs from the `Streaming Platform` backend repo

## Recommended Tech Stack (Go-First Option)

### Option A (Recommended): React + TypeScript + Vite

Why this is a strong first choice:

- Fast local development with Vite
- Mature ecosystem for video UI/player controls
- Type safety with TypeScript
- Easy API integration with fetch/axios
- Smooth scaling into larger app modules (auth, admin, analytics)

Suggested libraries:

- `react`, `react-dom`
- `typescript`
- `vite`
- `react-router-dom` (routing)
- `zustand` or React Context (state management)
- `tailwindcss` (optional styling)

Video playback approach:

- Use native `<video>` element first (simplest path)
- Backend `GET /api/videos/{id}/stream` with Range support is enough for seek/play

### Option B: Next.js (App Router)

Use when you need:

- SEO/server rendering
- integrated API routes
- full-stack deployment model

Tradeoff:

- More framework complexity than needed for first MVP.

### Option C: Plain HTML/CSS/JS

Use when you need:

- absolute minimum setup and quick prototype

Tradeoff:

- Harder to scale maintainably as features grow.

## Recommendation for Your Phase-1 MVP

Start with **React + TypeScript + Vite** and native `<video>` playback.

This gives the best speed/maintainability balance for two developers.

## Suggested Initial Frontend Scope

1. Home page with video list (`GET /api/videos`)
2. Video detail page (`GET /api/videos/{id}`)
3. Player page with `<video src=\".../stream\">`
4. Simple error/loading states
5. Environment config for backend base URL

## Repository Roadmap (Frontend)

1. Bootstrap Vite + React + TS
2. Add API service layer
3. Add pages: list/detail/player
4. Wire routes
5. Add basic UI polish
6. Add admin upload screen (later)
7. Add auth/tenant-aware UI (phase-2)
