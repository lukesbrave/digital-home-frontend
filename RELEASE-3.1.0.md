# Starter 3.1.0 — companion to the backend's email and social release

Pair backend and frontend `v3.1.0`. Verify both GitHub releases are published
before selecting them; a preparation branch is not a release. The immutable
3.0.x releases remain available.

Backend 3.1.0 adds email campaigns and audiences, fixed-time email steps with a
send guard and preflight, email link tags and reports, Instagram collab posts,
reel covers, video slides in carousels, and social calendar access for scoped
keys. See the backend's `RELEASE-3.1.0.md`.

This frontend release changes one application file: `src/types/database.ts`
gains the `crm_audiences` table and the `social_posts.collaborators` column, so
the two repositories keep describing the same database. No website code, route,
dependency or frontend SQL migration. VERSION, RELEASE-PAIR.json and the guides
move to 3.1.0; the pair now has 21 migration files (11 frontend, 10 backend).

One thing a website owner may notice: links to the site in CRM emails now
arrive with `utm_source=crm&utm_medium=email&utm_campaign=…`, so those visits
are recorded as coming from email.

Existing Homes are not automatically changed. Merge the types file by hand,
keeping the member's own columns and types, and record frontend VERSION 3.1.0
once the paired backend upgrade is verified and approved.

Validation: TypeScript, CRM capture tests, the production build and the
backend's paired fresh-install checks against this checkout. No hosted
installation or deployed Worker was run for this candidate.
