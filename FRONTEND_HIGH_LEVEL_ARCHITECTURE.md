# Frontend High-Level Architecture (Bare Minimum)

This frontend is intentionally minimal for the multitenant SaaS streaming platform MVP.

## Stack

- React + TypeScript + Vite
- React Router for page navigation
- Native browser `<video>` element for playback
- Simple `fetch` based API client

## Block Diagram

```text
+-----------------------------+
| Browser (React App)         |
| - Routes                    |
| - Pages                     |
| - Components                |
+-------------+---------------+
              |
              v
+-----------------------------+
| API Layer (fetch wrappers)  |
| - getVideos()               |
| - getVideoById()            |
| - getStreamUrl(videoId)     |
+-------------+---------------+
              |
              v
+-----------------------------+
| Backend APIs                |
| GET /api/videos             |
| GET /api/videos/{id}        |
| GET /api/videos/{id}/stream |
+-----------------------------+
```

## App Structure

```text
src/
  app/
    router.tsx
  pages/
    VideoListPage.tsx
    VideoDetailPage.tsx
    VideoPlayerPage.tsx
  components/
    VideoCard.tsx
    VideoPlayer.tsx
  api/
    client.ts
    videoApi.ts
  types/
    video.ts
```

## MVP User Flow

1. User opens app and sees list page (`GET /api/videos`)
2. User selects a video and sees metadata (`GET /api/videos/{id}`)
3. User clicks play and browser streams from:
   - `GET /api/videos/{id}/stream`
4. Browser sends Range requests automatically when user seeks

## Non-goals for this phase

- No auth UI yet
- No admin upload UI yet
- No advanced state management
- No SSR/SEO requirements

## Why this works

- Minimal files and moving parts
- Native video playback already supports seek via backend Range support
- Easy to extend later for tenant/auth/admin requirements
