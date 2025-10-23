# PasteHub - Next.js + Firebase (Starter)

This is a starter scaffold for PasteHub — a Pastebin-like site with:
- Email/password + Google Sign-In (Firebase Auth)
- Firestore persistence for pastes and user profiles
- Raw paste view and download
- Private / public pastes
- Paste expiration metadata (you must implement scheduled deletion separately)
- Syntax highlighting (client-side with highlight.js)
- Theme toggle (light/dark)

**Important:** This is a frontend + Firebase starter. You must create a Firebase project,
enable Email/Google sign-in, and set the environment variables in `.env.local`.

See `.env.local.example` for required variables.

To run locally:
1. `npm install`
2. Fill `.env.local`
3. `npm run dev`

Deploy to Vercel by pushing to GitHub and setting the same environment variables in Vercel.
