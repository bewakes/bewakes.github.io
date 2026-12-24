# Comments

Post comments use [Waline](https://waline.js.org/) — free, open source, anonymous, and no reader login.

## Setup

- **Frontend**: `templates/layout.hbs` loads `@waline/client` v3 from unpkg only on post pages when `waline_server_url` is configured. Reader fields: nickname only, no login, oldest-first sorting, dark mode synced via `html.dark`.
- **Generator**: `rsg` exposes `waline_server_url` through `SiteConfig` (`rsg/src/config.rs`).
- **Config**: `config.yaml` → `waline_server_url: "https://bewakes-comments.vercel.app"`.
- **Backend**: private repo `bewakes/bewakes-comments` (official Waline Vercel example), deployed on Vercel at `https://bewakes-comments.vercel.app`.
- **Database**: Neon Postgres connected via Vercel Storage. Tables come from Waline's `assets/waline.pgsql` (`wl_comment`, `wl_counter`, `wl_users`).

## Vercel environment variables

Database connection (from Neon connection string):

```
PG_HOST=...
PG_DB=...
PG_USER=...
PG_PASSWORD=...
PG_PORT=5432
PG_SSL=true
```

Moderation:

```
COMMENT_AUDIT=true
```

New comments are hidden until approved. Redeploy after changing env vars.

## Admin

- Dashboard: `https://bewakes-comments.vercel.app/ui`
- Register the admin at `https://bewakes-comments.vercel.app/ui/register` — the first registered user becomes admin.
- Approve/delete comments in the dashboard. Only approved comments are shown.

## History

Cusdis hosted went down and the project was deprecated/archived in July 2026. If old Cusdis comments need migrating, import them into Waline's PostgreSQL tables with a small script.
