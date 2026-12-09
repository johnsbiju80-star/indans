# INDIANS FAV

Dark purple video-library and admin dashboard starter.

## Pages
- `index.html` — public video library
- `videos.html` — browse videos
- `login.html` — sign-in UI placeholder
- `admin/index.html` — dashboard overview
- `admin/analytics.html` — analytics
- `admin/videos.html` — video management
- `admin/downloads.html` — direct media URL queue UI
- `admin/users.html` — user management UI
- `admin/settings.html` — website settings UI

## Run locally
Serve the project root with any static server, or deploy as a Vercel static project.

## Important
This is a frontend starter with illustrative sample data. Login, owner authorization, analytics, database persistence, Blob uploads, and download jobs are not connected yet. Do not treat the sample metrics or user rows as real data. Implement server-side authentication and authorization before enabling admin actions. Download only direct media files you own or have permission to save; do not bypass DRM or access controls.

## Environment variables

See `.env.example` for the required variable names.

- `BLOB_READ_WRITE_TOKEN`: existing Vercel Blob token; keep its real value in Vercel.
- `RESEND_API_KEY`: configure a valid Resend API key in Vercel.
- `SESSION_SECRET`: configure a newly generated secret in Vercel; rotate any secret previously exposed.
- `DATABASE_URL`: optional placeholder for the database integration; the existing project did not have a database URL configured.

For local development, copy `.env.example` to `.env.local` and fill in values privately. `.env.local` is ignored by Git. Never commit real credentials.
