# Vibescape Desk — Desktop App (Windows / Mac / Linux)

Your web app is now also a native desktop app via **Tauri**. Same code, same live
Supabase backend, but it installs like real software with the Vibescape eagle icon.

## What you get
- A tiny installer (~8–12 MB) — Windows `.msi`/`.exe`, Mac `.dmg`, Linux `.AppImage`/`.deb`
- App icon in the taskbar/dock, its own window, no browser bar
- Runs the same live desk — data still lives in your Supabase project

## One-time setup on your machine
You need two free tools installed:

1. **Node.js 18+** — https://nodejs.org (you likely have this already)
2. **Rust** — https://rustup.rs (paste the one command it gives you; ~2 min)
   - On **Windows** also install "Microsoft C++ Build Tools" (Rust's installer links it)
   - On **Mac** run `xcode-select --install` if prompted

## Build the app (3 commands)
Open a terminal in this project folder:

```bash
npm install
npm run desktop        # opens the app live to test it (dev mode)
npm run desktop:build  # produces the real installer
```

When `desktop:build` finishes, it prints the path to your installer. Find it under:
```
src-tauri/target/release/bundle/
  ├─ msi/  or  nsis/     → Windows installer
  ├─ dmg/                → Mac installer
  └─ appimage/ or deb/   → Linux installer
```

Double-click that installer → Vibescape Desk installs like any app.

## Sharing with the team
- Each teammate can either keep using the web URL **or** install the desktop app — both
  hit the same backend, so a task added on desktop appears on someone else's web instantly.
- **Important:** you can only build a Windows installer on Windows, a Mac `.dmg` on a Mac,
  etc. To hand out all three, build on each OS, or use GitHub Actions to build all at once
  (ask Claude to set up the workflow file — it's free for this).

## Notes
- The desktop app auto-loads your live Supabase config baked into the build, so no `.env`
  needed by teammates — they just install and log in.
- Future superpower (desktop-only): real active-app / window focus tracking, native
  notifications for due tasks, and launch-on-startup. Tauri exposes the OS APIs for these
  when you're ready — that's the Phase 2 focus upgrade from the original spec.
