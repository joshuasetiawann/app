<div align="center">

# 💞 KisahKita

**A shared space for two people, even when they are miles apart.**

![React 19](https://img.shields.io/badge/React-19-149ECA?style=flat&logo=react&logoColor=white)
![TypeScript 6](https://img.shields.io/badge/TypeScript-6-3178C6?style=flat&logo=typescript&logoColor=white)
![Capacitor 8](https://img.shields.io/badge/Capacitor-8-119EFF?style=flat&logo=capacitor&logoColor=white)
![Supabase Backend](https://img.shields.io/badge/Supabase-Backend-208B5C?style=flat&logo=supabase&logoColor=white)

</div>

---

KisahKita helps long-distance couples keep everyday moments in one place: conversations, photos, food journals, memories, plans, and countdowns to the next visit. Each partner has an account and joins the same private couple space through an invitation code.

[Getting started](#getting-started) · [Cloud setup](#cloud-setup) · [Mobile builds](#mobile-builds) · [Detailed setup in Indonesian](README.id.md)

![KisahKita shared home in local demo mode](docs/screenshots/overview.png)

*Local demo captured on December 6, 2026. The people, activity, and dates shown belong to the sample workspace.*

## Features

| Everyday connection | Plans and memories |
| --- | --- |
| Chat and Send a Picture | Shared schedules and reunion countdowns |
| Photo gallery and albums | Memories, story chapters, and locked letters |
| Food journal with photos and ratings | Saved places, maps, and trips |
| Mood, status, and time zones | Shared files through optional Google Drive |

The app includes responsive layouts, light and dark themes, reduced-motion support, and Capacitor projects for Android and iOS. Camera, location, and notification features request device permissions when used.

## Getting started

Requires **Node.js 22.12+** and npm.

```bash
git clone https://github.com/joshuasetiawann/app.git
cd app
npm ci
npm run dev
```

Open **http://localhost:5173** and choose **Preview demo space**. No backend configuration is required for the local demo.

Local mode stores data on one device. Use Supabase for separate partner accounts and shared data across devices. Normal accounts start with an empty workspace; sample memories and photos belong to the demo.

## Cloud setup

1. Copy [.env.example](.env.example) to `.env.local`.
2. Set `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY` (`VITE_SUPABASE_ANON_KEY` is accepted for older projects).
3. Apply [supabase/schema.sql](supabase/schema.sql), then these migrations in order:
   - [Realtime synchronization](supabase/migrations/20260824_realtime_sync.sql)
   - [Media library](supabase/migrations/20260824_media_library.sql)
   - [Cloud preferences](supabase/migrations/20260824_full_cloud.sql)
4. Configure Auth site and redirect URLs for your deployment, `/auth?mode=reset`, and `kisahkita://auth**` for native apps.
5. Restart the development server.

Existing databases may also need the [Google Drive migration](supabase/migrations/20260824_google_drive.sql). Follow the [complete database setup](README.id.md#mengaktifkan-supabase) before connecting an existing project.

Supabase provides authentication, database storage, private media buckets, and Realtime updates. Client builds use a publishable key; administrative secrets belong only in server-side tooling.

### Optional Google Drive

Enable the Google Drive API and configure an OAuth web client with the `drive.file` scope. Set `VITE_GOOGLE_DRIVE_CLIENT_ID`. Native builds need their platform OAuth configuration; iOS also uses `VITE_GOOGLE_DRIVE_IOS_CLIENT_ID`.

Google access is used for shared files. App sign-in uses email and password. See the [Drive setup guide](README.id.md#mengaktifkan-google-drive) for origins, native certificates, and URL schemes.

## Mobile builds

| Platform | Requirements and commands |
| --- | --- |
| Android | JDK 21, Android SDK/API 36, Android Studio; run `npm run android:apk` |
| iOS | macOS, Xcode 26+, Apple signing configuration; run `npm run ios:sync`, then `npm run ios:open` |

Android debug output: `artifacts/KisahKita-1.0.0-debug.apk`. Release distribution requires the platform's signing and store setup. See the [native build guide](README.id.md#android-apk-dan-proyek-ios).

## Development

| Command | Purpose |
| --- | --- |
| `npm run build` | Type-check and build |
| `npm run lint` | Static checks |
| `npm run preview` | Preview the built web app |
| `npm run qa:visual` | Browser checks against a running local app |
| `npm run qa:drive` | Google Drive integration checks with mocked APIs |

`src/pages/` contains the screens; `src/services/` handles authentication, data, synchronization, and Drive; `supabase/` contains schema and migrations; `android/` and `ios/` contain native projects.

## Scope and limitations

- Local demo data does not synchronize between devices.
- Background push delivery needs additional provider/service-worker setup; in-app notifications and native local notifications are separate features.
- Device permissions, OAuth, email delivery, and database policies must be configured for your deployment.
- Cloud QA and administrative reset scripts affect the configured backend. Their prerequisites and destructive effects are documented in [README.id.md](README.id.md).

This README describes the source layout published in this repository.
