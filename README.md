# Framebase

**A collaborative video editor for the browser.**

Framebase turns local video and audio into a shared, editable timeline. Build a cut with multiple tracks, preview it in the browser, invite collaborators with an edit link, and export a video or audio file.

[Open Framebase](https://framebase.varunrewadi.com) · [Product requirements](./framebase-prd.md)

## What you can do

- **Build a timeline:** Add video and audio tracks, arrange and move clips, trim or split them, and link related video and audio clips.
- **Preview a cut:** Play the timeline in the editor and work with clips through the Media panel, timeline, and Inspector.
- **Edit together:** Create a project link for collaborators. Anyone with an active link can edit after signing in. Links can be revoked.
- **Export from the browser:** Render video as H.264 MP4 with AAC audio when the timeline contains audio, or export audio-only as 16-bit stereo WAV at 48 kHz. Export checks browser codec support before starting.
- **Work from a local media folder:** Connect a browser workspace, then import media into a project. Chrome or Arc is recommended for folder-based workspace access.

Framebase is still evolving. The editor sidebar sections for Layouts, Audio, Captions, Voice, and Text are placeholders. Audio tracks and audio clips are supported on the timeline.

## Use Framebase

1. Sign in with Google or email and open the Projects page.
2. Create a project and connect a local workspace when prompted.
3. In the Media panel, choose **Import** and select video or audio files.
4. Drag a media item to the timeline, or double-click it to add a clip.
5. Arrange clips on tracks and adjust a selected clip in the Inspector.
6. Open **Share** to create an edit link, or use **Export** to render a file.

### Recognized media extensions

| Type | Extensions |
| --- | --- |
| Video | `.mp4`, `.webm`, `.mov`, `.m4v`, `.mkv` |
| Audio | `.mp3`, `.wav`, `.aac`, `.m4a`, `.ogg`, `.flac` |

The browser must be able to decode the selected file, so codec support can vary by browser.

## Run locally

You need Node.js, npm, and a Supabase project for sign-in and cloud project features.

```bash
git clone https://github.com/varunbuilds/framebase.git
cd framebase
npm install
cp .env.example .env.local
npm run dev
```

Set these browser-side values in `.env.local`:

```dotenv
VITE_SUPABASE_URL=
VITE_SUPABASE_ANON_KEY=
```

`VITE_LIVEBLOCKS_AUTH_URL` is optional. If omitted, Framebase uses `<VITE_SUPABASE_URL>/functions/v1/liveblocks-auth`.

Apply the SQL migrations in [`supabase/migrations`](./supabase/migrations) to your Supabase project. Deploy the `liveblocks-auth` Edge Function from [`supabase/functions/liveblocks-auth`](./supabase/functions/liveblocks-auth) for collaborative rooms. Set `LIVEBLOCKS_SECRET_KEY` as a Supabase Edge Function secret; never expose it as a `VITE_` browser variable. Configure Google OAuth in Supabase if you want Google sign-in.

## Development commands

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Type-check and create a production build |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |
| `npm test` | Run the Vitest suite once |
| `npm run test:watch` | Run Vitest in watch mode |

## Stack

Framebase is built with React, TypeScript, and Vite. Supabase provides authentication and project data, Liveblocks powers shared project rooms, and Zustand holds editor state. Media and export workflows run in the browser.

## Project layout

- `src/features/editor` — timeline document operations and playback
- `src/features/projects` — project documents, saving, and sharing
- `src/features/collab` — shared rooms and collaborator presence
- `src/features/export` — export settings, queue, and rendering
- `src/lib/media` — media import, storage, and transfer helpers
- `supabase/migrations` and `supabase/functions` — database and Edge Function code
