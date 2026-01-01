# ONEALS FiiT Portal (Vercel-ready)

## Install
npm install

## Run locally
npm run dev

## Build
npm run build

## Deploy to Vercel

### Option A (recommended)
1. Upload this folder to a new GitHub repo
2. In Vercel: Add New → Project → Import repo
3. Framework: Vite (auto-detected)
4. Build: npm run build
5. Output: dist

### Option B (no GitHub)
1. Install Vercel CLI: npm i -g vercel
2. From this folder: vercel
3. Follow prompts

## Demo logins
Admin: admin@onealsfiit.com / admin
Client: client@onealsfiit.com / client

## Notes
This prototype uses localStorage for speed. For production, connect Supabase (Auth + DB + Storage) so:
- accounts are real
- receipts are stored
- admin approvals persist
