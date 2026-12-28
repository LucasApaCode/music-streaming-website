# 🎵 Music Streaming App (Spotify Clone)

Personal project: a music streaming platform similar to Spotify, with authentication,
song upload and a built-in player. Built with **Next.js 15 (App Router)**, **React 19**,
**TypeScript**, **Tailwind CSS** and **Supabase** (auth, PostgreSQL and storage).

## 🖼️ Preview

![Preview](docs/screenshot1.png)

## ✨ Features

- 🔑 User signup, login and logout (Supabase Auth)
- 🎶 Song playback with play/pause, next/previous, volume, progress bar and repeat
- 📤 Upload songs (audio + cover) with protected route
- 🗂️ Queue, all songs and the user's own songs
- 📱 Responsive dark UI with sidebar navigation

## 🛠️ Technologies

- **Frontend:** Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS
- **Backend:** Supabase (Auth, PostgreSQL, Storage)
- **State/data:** React Query (`@tanstack/react-query`) + Supabase JS client
- **Icons:** react-icons

## ⚙️ Environment variables

Create `.env.local` in the project root:

```bash
NEXT_PUBLIC_SUPABASE_URL=your-supabase-project-url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-supabase-anon-key
```

The `songs` table used by the app has the shape:
`id`, `title`, `artist`, `cover_image_url`, `audio_url`, `user_id`, `created_at`.

## 🚀 Run locally

```bash
git clone https://github.com/LucasApaCode/music-streaming-website.git
cd music-streaming-website
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## 🌐 Demo

The previous Vercel deployment is no longer online — there is no public demo at the moment.
