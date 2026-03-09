# DevBridge — AI Development Platform

## What This Project Is
DevBridge is a platform where a user's desktop app and mobile app 
act as a command center for AI-powered software development running 
on their laptop. Users can configure, monitor, and deploy software 
from anywhere using Claude Code CLI as the AI engine.

## Project Structure
This is a pnpm monorepo with 4 parts:
- packages/bridge — Socket.io bridge server (Node.js + TypeScript)
- packages/agent — Laptop daemon that runs Claude Code CLI
- packages/shared — Shared TypeScript types used by all packages
- apps/desktop — Electron + React desktop app
- apps/mobile — React Native + Expo mobile app

## Tech Stack
- Language: TypeScript everywhere
- Package manager: pnpm
- Desktop: Electron + React + Vite + Tailwind CSS
- Mobile: React Native + Expo
- Backend: Node.js + Socket.io
- Database: Supabase (PostgreSQL)
- Realtime: Supabase Realtime + Socket.io
- Redis: Upstash Redis (for Socket.io adapter)
- AI: Claude Code CLI (anthropic)
- Search: Serper.dev API
- Deploy: Netlify
- State management: Zustand

## Environment Variables
All environment variables are in the root .env file.
Never hardcode API keys. Always use process.env.VARIABLE_NAME.
The main variables are:
- ANTHROPIC_API_KEY
- SUPABASE_URL
- SUPABASE_ANON_KEY
- SUPABASE_SERVICE_ROLE_KEY
- UPSTASH_REDIS_URL
- BRIDGE_JWT_SECRET
- SERPER_API_KEY
- NETLIFY_ACCESS_TOKEN
- NETLIFY_SITE_ID
- PORT (default 4000)

## Coding Rules — Follow These Always

### General
- Always use TypeScript. Never use plain JavaScript.
- Always use async/await. Never use .then() chains.
- Always handle errors with try/catch. Never ignore errors.
- Always add console.log for important events so we can debug easily.
- Use meaningful variable names. Never use x, y, temp, data as names.
- Add a comment above every function explaining what it does.

### File Naming
- Components: PascalCase (ProjectCard.tsx)
- Utilities: camelCase (formatDate.ts)
- Constants: UPPER_SNAKE_CASE
- All TypeScript files use .ts extension
- All React files use .tsx extension

### Security Rules — Critical
- Never expose SUPABASE_SERVICE_ROLE_KEY in frontend code
- Only SUPABASE_ANON_KEY is safe for frontend
- In Electron: always set contextIsolation: true and nodeIntegration: false
- Never pass user input directly to shell commands without sanitization
- Always validate JWT tokens on the bridge server before processing any message

### Database Rules
- Always use Supabase client from the shared supabase.ts file
- Never write raw SQL in application code — use Supabase query builder
- Always check if user owns a resource before returning it (RLS handles this but double-check)

### Socket.io Rules
- Every message must have a type field
- Every message from mobile/desktop must include userId and projectId
- Always emit an error event back to client if something fails
- Never emit sensitive data (API keys, tokens) over the socket

### Error Messages
- Always return human-readable error messages to the user
- Never return raw stack traces to the frontend
- Log the full error on the server for debugging

## Build Order
We are building in this exact order:
1. packages/shared — TypeScript types first
2. packages/bridge — Socket.io server
3. packages/agent — Laptop daemon
4. apps/desktop — Electron app
5. apps/mobile — React Native app (last)

## Current Phase
Phase 0 — Foundation
We are building the shared types and bridge server first.

## What NOT To Do
- Do not install unnecessary packages
- Do not create files outside the monorepo structure
- Do not use localStorage in Electron (use electron-store instead)
- Do not use any as a TypeScript type — always define proper interfaces
- Do not skip error handling to save time
- Do not use var — always use const or let
