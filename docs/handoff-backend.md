# 888 API: bringing it back

Overview first: [../HANDOFF.md](../HANDOFF.md). Normal deployment details:
[cloud-run-cd.md](cloud-run-cd.md).

All commands use project `intania-888`, region `asia-southeast1`. Pull the
latest `main` first.

## 1. Cloud SQL (shared with Group War)

Create a new instance on the existing network. Last year's settings are in
`gs://intania-888-archive-2026/recorded-config/cloudsql-instance.yaml`.
The CA and SSL flags matter: `setup-games-cloud.py` refuses any other CA mode.

```sh
gcloud sql instances create intania888-postgres-sg \
  --project=intania-888 --region=asia-southeast1 \
  --database-version=POSTGRES_17 --edition=enterprise --tier=db-custom-1-3840 \
  --network=projects/intania-888/global/networks/intania888-network \
  --no-assign-ip --storage-type=SSD --storage-size=20 --storage-auto-increase \
  --server-ca-mode=GOOGLE_MANAGED_INTERNAL_CA --ssl-mode=ENCRYPTED_ONLY \
  --backup-start-time=20:00 --enable-point-in-time-recovery \
  --deletion-protection
gcloud sql users set-password postgres --instance=intania888-postgres-sg \
  --project=intania-888 --prompt-for-password
gcloud sql databases create intania888_db --instance=intania888-postgres-sg --project=intania-888
gcloud sql instances describe intania888-postgres-sg --project=intania-888 \
  --format='value(ipAddresses[0].ipAddress)'     # the new private IP
```

Keep the `postgres` password in a password manager; Cloud SQL Studio and the
Group War bootstrap need it.

## 2. Database roles

There is no bootstrap script for 888; these are last year's exact grants
(taken from the archived dump). Create the roles in SQL, not with
`gcloud sql users create`, so they are not members of `cloudsqlsuperuser`.

In **Cloud SQL Studio**, database `intania888_db`, signed in as `postgres`:

```sql
CREATE ROLE intania888_migrator LOGIN;
CREATE ROLE intania888_app LOGIN;
GRANT CONNECT ON DATABASE intania888_db TO intania888_migrator, intania888_app;
REVOKE CREATE ON SCHEMA public FROM PUBLIC;
GRANT ALL ON SCHEMA public TO intania888_migrator;
GRANT USAGE ON SCHEMA public TO intania888_app;
```

Set both passwords (save them for step 4):

```sh
for u in intania888_migrator intania888_app; do
  gcloud sql users set-password $u --instance=intania888-postgres-sg \
    --project=intania-888 --prompt-for-password
done
```

Then sign in to Cloud SQL Studio **as `intania888_migrator`** and run, so tables
the migrations create are usable by the API:

```sql
ALTER DEFAULT PRIVILEGES IN SCHEMA public
  GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO intania888_app;
ALTER DEFAULT PRIVILEGES IN SCHEMA public
  GRANT SELECT, USAGE ON SEQUENCES TO intania888_app;
```

## 3. Redis (shared with Group War)

```sh
gcloud redis instances create intania888-redis-sg \
  --project=intania-888 --region=asia-southeast1 \
  --tier=basic --size=1 --redis-version=redis_7_2 \
  --network=projects/intania-888/global/networks/intania888-network \
  --connect-mode=private-service-access \
  --enable-auth --transit-encryption-mode=server-authentication
gcloud redis instances describe intania888-redis-sg --region=asia-southeast1 \
  --project=intania-888 --format='value(host,port)'
```

The AUTH string: `gcloud redis instances get-auth-string intania888-redis-sg --region=asia-southeast1 --project=intania-888`.
The server CA: `gcloud redis instances describe ... --format='value(serverCaCerts[0].cert)'`.

## 4. Secrets

Add a new version to each secret, piping the value in so it never lands in
shell history or chat:

```sh
gcloud secrets versions add SECRET_NAME --data-file=- --project=intania-888
gcloud secrets versions list SECRET_NAME --project=intania-888   # note the new number
```

| Secret | New value |
| --- | --- |
| `intania888-db-app-password` | password set for `intania888_app` |
| `intania888-db-migrator-password` | password set for `intania888_migrator` |
| `intania888-redis-auth` | new Redis AUTH string |
| `intania888-redis-ca` | new Redis server CA |

Update the pinned `name:N` versions in `scripts/deploy-production.sh` to the new
numbers. `intania888-redis-auth` and `intania888-redis-ca` are shared with
Group War; update its `scripts/deploy-games-cloud.sh` too. The JWT, Google
OAuth, Games client and auth-registry secrets still work as they are.

## 5. Config

- `config/api.production.yaml`: `DB_HOST`, `CACHE_HOST` (and `CACHE_PORT` if not 6378)
- `config/database-jobs.production.yaml`: `DB_HOST`
- Review `--max` in `scripts/deploy-production.sh` (6 in the script; 10 was used live).

## 6. Deploy and seed

```sh
gh workflow enable deploy.yml -R esc-chula/intania-888-backend
```

Merge the config changes to `main` (or run **Deploy to Cloud Run** manually).
The workflow runs the migrations from empty, deploys the API and sets
`--ingress=all` itself; public access (`allUsers` invoker) is still bound.

The seed job `intania888-seed` runs `/bin/seed` as `intania888-migrator` on
`intania888-network` (private ranges only); `jobs update` keeps those settings.
It is **not** updated by the deploy. It still has
last year's image, `DB_HOST` and secret version, so update it first, using the
image the migration job now runs:

```sh
image=$(gcloud run jobs describe intania888-migrate --project=intania-888 \
  --region=asia-southeast1 --format='value(spec.template.spec.template.spec.containers[0].image)')
gcloud run jobs update intania888-seed --project=intania-888 --region=asia-southeast1 \
  --image="$image" --env-vars-file=config/database-jobs.production.yaml \
  --set-secrets=DB_PASS=intania888-db-migrator-password:N
gcloud run jobs execute intania888-seed --project=intania-888 --region=asia-southeast1 --wait
```

## 7. Domain

Cloud Run only maps a domain for a Google account that has verified it. If
`gcloud beta run domain-mappings create` refuses, verify `intania.org` in
[Search Console](https://search.google.com/search-console) with a TXT record in
Cloudflare (or ask an existing owner to add you).

```sh
gcloud beta run domain-mappings create --service=intania888-api \
  --domain=888-api.intania.org --region=asia-southeast1 --project=intania-888
```

In Cloudflare add CNAME `888-api` → `ghs.googlehosted.com` (DNS only). The
certificate takes roughly 15–60 minutes. Check
`https://888-api.intania.org/readyz` returns `{"status":"ready"}`.

The Group War backend calls the 888 API's run.app URL
(`INTANIA_INTERNAL_API_URL`); it stays the same as long as the service is not
deleted.

## 8. Before the event

- **Seed data:** groups, colours, sports and locations come from
  `cmd/seed/main.go` and are last year's. Review and change them before seeding.
- **First admin:** roles are set by hand. Only `@student.chula.ac.th`
  accounts can sign in before anything is allowlisted, so the first admin must
  use a student account. After they have signed in once, in Cloud SQL Studio
  as `intania888_migrator`:
  `UPDATE users SET role_id = 'ADMIN' WHERE email = '...@student.chula.ac.th';`
- **Allowlist:** for non-student accounts, an admin adds entries through the
  API, `POST /api/v1/auth/policies` (see `docs/README.md`). The seed's
  `--policy-file` option also needs Redis and the full API config, which the
  seed job does not have, so use the API.
- **Group War teams:** groups and colours are also hard-coded in Group War
  (see its `HANDOFF.md`); keep both in step.
