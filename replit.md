# Sarih Almuaddat Alhadithah Website

## Overview

Full-stack Arabic-first (RTL) company website for Sarih Almuaddat Alhadithah (صريح المعدات الحديثة), a mobile crane rental & heavy equipment leasing company in Saudi Arabia. Built as a pnpm workspace monorepo.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **Frontend**: React + Vite (artifacts/sarih-website)
- **API framework**: Express 5 (artifacts/api-server)
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)
- **UI**: Tailwind CSS, Radix UI, shadcn/ui components, framer-motion

## Features

- Arabic-first RTL layout with EN/AR language toggle
- Hero section with smart crane capacity search
- Animated stats counters (25+ years, 500+ projects, 100% safety)
- Services grid (4 service types)
- Crane fleet section with modal popups and WhatsApp integration
- Projects horizontal slider with modals
- Auto-scrolling partners carousel
- Floating AI chatbot with quick actions
- Dark navy + orange brand colors
- Admin CMS dashboard at /admin (password: sarih2025)

## Admin Dashboard

Access: `/admin`
Password: `sarih2025`
Features: CRUD for Cranes, Projects, Partners

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally
- `pnpm --filter @workspace/sarih-website run dev` — run frontend locally

## API Endpoints

- GET/POST `/api/cranes` — Crane fleet management
- GET/PUT/DELETE `/api/cranes/:id` — Single crane
- GET/POST `/api/projects` — Projects management
- GET/PUT/DELETE `/api/projects/:id` — Single project
- GET/POST `/api/partners` — Partners management
- PUT/DELETE `/api/partners/:id` — Single partner

## DB Tables

- `cranes` — crane fleet (name, capacity, height, reach, images, category)
- `projects` — completed projects (name, description, location, images, year)
- `partners` — business partners (name, logo, website)

## Brand

- Colors: Dark navy #1a2744, Orange #f97316, White, Steel gray
- Fonts: Tajawal (Arabic), Inter (English)
- WhatsApp: https://wa.me/966507873200
- Phone: 0507873200
