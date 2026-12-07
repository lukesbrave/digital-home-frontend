# Starter 3.0.2 — companion to the backend's Money page

Pair backend and frontend `v3.0.2`. Verify both GitHub releases are published
before selecting them; a preparation branch is not a release. The immutable
3.0.0 and 3.0.1 releases remain available.

Backend 3.0.2 adds a Money page at `/crm/money` in the member's backend: what the
Home sells, recent orders, invoices and client projects. See the backend's
`RELEASE-3.0.2.md` and `MONEY.md`.

This frontend release changes no website code. VERSION, RELEASE-PAIR.json and
the guides move to 3.0.2 so the pair stays matched: the fresh-install helper
refuses a backend and frontend whose versions or release manifests differ. No
new SQL migration, dependency, schema type or route. The 19 paired migration
files and checksums are those of 3.0.1.

Existing Homes are not automatically changed. A frontend already at 3.0.0 or
3.0.1 has nothing to merge beyond these version files and guides; record
frontend VERSION 3.0.2 once the paired backend upgrade is verified and approved.

Validation: CRM capture tests, TypeScript, the production build and the backend's
paired fresh-install checks against this checkout. No hosted installation or
deployed Worker was run for this release.
