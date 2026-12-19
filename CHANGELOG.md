# Changelog

## [3.1.0]

- Paired companion for backend 3.1.0 (email campaigns and audiences, send
  safety, Instagram collab posts and reel covers, publishing employee access).
  `src/types/database.ts` gains the backend's `crm_audiences` table and
  `social_posts.collaborators` column. No change to the website application
  and no frontend migration. See RELEASE-3.1.0.md.

## [3.0.2]

- Paired companion for backend 3.0.2, which adds the backend's Money page. No
  change to the website application, schema types or migrations. See
  RELEASE-3.0.2.md.

## [3.0.1]

- Setup guides point to the backend's full fresh-install sequence and its
  19-file history check. No application or schema change. See RELEASE-3.0.1.md.

## [3.0.0]

- Paired companion for backend 3.0.0. Website/page events retain their page,
  source and device provenance for the backend's Analytics filters.
- Shared generated schema types cover the starter's current migrations and
  domain helper aliases. Existing Homes generate from their own complete schema.
- Setup/upgrade guides preserve member customisations and distinguish official
  001–899 migrations from new member 900–999 files. No new frontend migration.
- Node 22+, Next.js 16. Existing website design, content and routes remain owned
  by the member; this release does not prescribe a Money screen.

## Previous published baseline

Frontend 2.5.4: authoritative backend service-bound lead capture with the
existing non-Cloudflare HTTP fallback. See the historical section of UPGRADE.md.
