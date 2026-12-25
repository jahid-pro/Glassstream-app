# GlassStream

Native Android (Kotlin + Jetpack Compose) streaming hub with a custom **Liquid Glass** design system, **Media3 ExoPlayer** engine, **TMDb v3** discovery, and a self-contained **Remote Provider Backend API** (`backend/server.js`).

## Architecture
- **Liquid Glass Engine (`ui/glass/`)**: Directional tilt- and scroll-reactive specular rim borders, layered translucent fills, inner specular sheen, dynamic `Palette` artwork-tinted drifting background orbs, spring press-scale (`0.97f`), haptic feedback, and `Reduce Transparency` / `Reduce Motion` accessibility modes.
- **Media3 ExoPlayer (`player/PlayerController.kt`)**: Supports `.m3u8` (HLS), `.mpd` (DASH), and `.mp4` streams plus local offline downloads. Injects custom `stream.headers` / `behaviorHints.proxyHeaders.request` (`Referer`, `Origin`, `User-Agent`, `Cookie`) via `OkHttpDataSource.Factory`, loads external `VTT`/`SRT` subtitles, supports live source/quality switching without losing playback position, auto-fallback on server failure, gestures (double-tap seek, brightness/volume swipe), and speed/aspect controls.
- **Remote Provider Backend (`backend/server.js`)**: Node.js + Express API enforcing `REMOTE_API_AUTH`, running `.js` provider modules inside a `vm` sandbox with `crypto-js` and `fetch` patching, and exposing `/health`, `/api/providers`, and `/api/streams`.

## Configuration
1. Add `TMDB_API_KEY` and `REMOTE_API_AUTH` in the **AI Studio Secrets panel** (or configure them in **Profile -> Settings -> Remote Provider API** inside the app).
2. Deploy `backend/` (`npm install && npm start`) and drop your `.js` provider modules into `backend/providers/`.
