# Intania 888 + Group War: shutdown (Dec 2026) and handoff

This is the overview for the whole system. Component guides:

- 888 API: [docs/handoff-backend.md](docs/handoff-backend.md) (this repo)
- 888 web: `esc-chula/intania-888-frontend` → `HANDOFF.md`
- Group War (Intania Games): `intaniagames2025/intaniagames2025-project` → `HANDOFF.md`

## Summary

Both apps were shut down on 10–11 Dec 2026, after the event, to stop the
database and Redis costs. The next event starts with **empty data**; last
year's data is archived for reference only.

Access to GCP, Cloudflare DNS (`intania.org`), Vercel (TECH ESC team) and the
GitHub repos is handed over with the ESC tech lead role. The shutdown was done
with the `tech@intania.org` Google account; check Search Console (`intania.org`)
and the Google OAuth client with that account first. The OAuth client ID and
secret are in Secret Manager and the redirect URL
(`https://888-api.intania.org/api/v1/auth/callback`) is unchanged, so the
existing client keeps working unless someone deletes it.

## What is running now

| Part | State |
| --- | --- |
| `888.intania.org`, `groupwar.intania.org` | Static "see you next year" page on Vercel, project `tech-esc-68/intania-see-you-next-year`; source in `esc-chula/intania-888-frontend`, branch `see-you-next-year` |
| `888-api.intania.org`, `groupwar-api.intania.org` | No DNS records |
| Cloud Run (`intania888-api`, `intania888-web`, `intaniagames-api`, `intaniagames-web`) | Kept with their settings, **ingress=internal** (not reachable) |
| Cloud Run jobs (`intania888-migrate`, `intania888-seed`, `intaniagames-migrate`) | Kept |
| Cloud SQL `intania888-postgres-sg` | **Deleted** |
| Memorystore Redis `intania888-redis-sg` | **Deleted** |
| Secret Manager, Artifact Registry `intania888`, VPC `intania888-network` + private services range | Kept (old DB/Redis secrets are stale) |
| IAM: GitHub identity pool `intania888-github` (providers `backend-production`, `frontend-production`, `games-production`), deployer and runtime service accounts, `allUsers` invoker on the four services | Kept, unchanged. `scripts/setup-github-cd.sh` (888) and `scripts/setup-games-github-cd.sh` (Group War) are safe to re-run to check or repair them |
| Cloud Run domain mappings | Deleted |
| GitHub deploy workflows (`deploy.yml`) | **Disabled** in all three repos; checks workflows still run |

GCP project: `intania-888`, region `asia-southeast1`. Approximate cost while
shut down: close to $0/month (storage only).

## Archived data

- Bucket `gs://intania-888-archive-2026` (private, Singapore):
  - `intania888_db-2026-12-10.sql.gz`, `intaniagames_db-2026-12-10.sql.gz`
  - `recorded-config/`: the old Cloud SQL, Redis and Cloud Run settings
  - Objects are **deleted automatically ~10 Jun 2028** (548-day lifecycle rule).
- Final Cloud SQL backup `projects/intania-888/backups/a083efaa-8bd6-48bc-b72b-eaa093a3925a`,
  **expires 10 Dec 2027**. It only shows in `gcloud sql backups list`
  (project-wide), not with `--instance=`.

The dumps contain students' names, emails and activity. Handle them under
PDPA: do not copy them elsewhere, and do not seed a new year with them.

## Bringing it back: order

1. Access: comes with the tech lead role (GCP `intania-888`, Cloudflare, Vercel, GitHub).
2. Shared infra: new Cloud SQL instance and Redis (see the backend guide).
3. 888 API: config, secrets, re-enable deploy, migrate, seed, domain, then the
   "Before the event" checks (seed data, allowlist, first admin).
4. 888 web: re-enable deploy (or move to Vercel), domain.
5. Group War: move its repo to `esc-chula` first (planned; needs an owner of
   both GitHub orgs), then its database,
   secrets, deploy, domains. It depends on the 888 API for login and coins, so
   bring it up **after** 888.
6. Remove each domain from the static Vercel project as its service returns.
   Keep the project and its source (`esc-chula/intania-888-frontend`, branch `see-you-next-year`) for the next shutdown;
   the branch README has the deploy and domain steps.

## Gotchas

- Instance caps were raised by hand during the event (888 API 10, Games API 10,
  Games web 20). The deploy scripts set lower values (6, 3, 3; 888 web 5); tune
  them before the event.
- Each deploy sets `--ingress=all`, so redeploying reopens a service; the
  `allUsers` invoker binding was kept.
- Cloud Run domain mappings need the Google account to have verified
  `intania.org` in Search Console. Certificates take about 15–60 minutes, so
  expect a short outage when moving a domain from Vercel back to Cloud Run.
- Find a secret's newest version with `gcloud secrets versions list NAME`;
  the deploy scripts pin exact versions.
- `intania.org` is verified under a different Vercel team. To add a subdomain to
  a TECH ESC project, add it through the project's domain settings (or
  `vercel api /v10/projects/<id>/domains`), then add the `_vercel` TXT record it
  asks for. `vercel domains add` fails with `domain_not_owned`. Add TXT records
  next to the existing `_vercel` entries; never replace them.
