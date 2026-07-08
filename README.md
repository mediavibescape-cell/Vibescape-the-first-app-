# Vibescape Desk

Task tracking + client communications for the Vibescape Media team.
React (Vite) frontend · Supabase backend (Postgres, auth, realtime) · fully on free tiers.

## Go live in ~15 minutes (all free)

### 1. Create the Supabase backend (~5 min)
1. Go to https://supabase.com → Start your project → sign up (free)
2. **New project** → name it `vibescape-desk`, set a strong database password, pick the region closest to you (e.g. ap-south / Mumbai) → Create
3. When it's ready, open **SQL Editor** (left sidebar) → **New query** → paste the entire contents of `supabase/schema.sql` → **Run**. You should see "Success".
4. Go to **Authentication → Sign In / Up → Email** and turn **OFF** "Confirm email" (so teammates can sign in immediately). You can re-enable it later.
5. Go to **Settings → API** and copy two values: **Project URL** and the **anon public** key.

### 2. Run it locally (~3 min)
Requires Node.js 18+ (https://nodejs.org).

```bash
cd vibescape-desk
npm install
cp .env.example .env     # then open .env and paste your URL + anon key
npm run dev
```

Open the printed localhost URL, create your account, set your name — you're in.

### 3. Deploy it live (~5 min)
**Option A — Vercel (recommended):**
1. Push this folder to a GitHub repo (or run `npx vercel` in the folder and follow prompts)
2. On https://vercel.com (free) → Import the repo
3. In project settings → **Environment Variables**, add `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` with your values → Deploy
4. You get a live URL like `vibescape-desk.vercel.app` — share it with the team

**Option B — Netlify:** same idea: https://netlify.com → Add new site → import repo → set the same two environment variables → deploy. (Build command `npm run build`, publish directory `dist`.)

### 4. Lock the door (important, 1 min)
Anyone who creates an account currently joins your workspace. Once your whole team has signed up, go to Supabase → **Authentication → Sign In / Up** and disable new sign-ups (or restrict to invited users). Otherwise a stranger with the URL could register and see team data.

## Notes
- The **anon key is safe to expose** in the frontend — row-level security in the database blocks anyone who isn't logged in.
- **Realtime sync** is on: when one member moves a task, everyone's board updates within a second.
- **Free tier limits** (Supabase): 500 MB database, 50k monthly active users, realtime included — far beyond a small team's needs. Vercel/Netlify free tiers likewise.
- **Focus session points**: 1 pt / 5 min, task completions 5–20 pts by priority, +5 on-time bonus. Logic lives in `computeScores` in `src/App.jsx`.
- **Next phases** (see `teamdesk-spec.md`): client portal with per-client row-level security, messaging, email notifications, and the Tauri desktop wrapper with automatic focus/app tracking.

## Project layout
```
supabase/schema.sql   → full database schema + security policies (paste into SQL Editor)
src/App.jsx           → the entire app (views + Supabase data layer)
src/supabase.js       → client setup (reads .env)
.env.example          → template for your keys
```
