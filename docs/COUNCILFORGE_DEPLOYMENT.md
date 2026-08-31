# CouncilForge production deployment

SnagTime runs as two containers (`web` and `worker`) beside CouncilForge. It uses
CouncilForge's PostgreSQL 18 engine without sharing CouncilForge application
tables: every SnagTime object lives in the isolated `snagtime` schema. The
containers join the existing `councilforge-public` network for PostgreSQL and
`traefik-public` for HTTPS ingress.

## Authentication boundary

SnagTime is an independent application with its own login, registration,
password reset, verification, and workspace authority. The CouncilForge Admin
Dashboard is not an authentication portal or launcher for SnagTime.
`SNAGTIME_COUNCILFORGE_ONLY` and `NEXT_PUBLIC_COUNCILFORGE_SSO_ONLY` must remain
`false` in production.

CouncilForge provides only the PostgreSQL engine and Docker network. Sharing
that engine does not grant either application access to the other's tables:
SnagTime runtime roles receive privileges only within the `snagtime` schema.

## Production layout

- Repository: `/Volumes/BackupPlus/VideoLab/repos/snagtime-v1-deploy`
- Server application: `/opt/snagtime/app`
- Server secrets: `/opt/snagtime/secrets`
- Compose project: `snagtime-production`
- Public URL: `https://snagtime.aiautomationauthority.com`
- External networks: `councilforge-public`, `traefik-public`
- Database/schema: `councilforge` / `snagtime`

Database URLs use verified TLS with the mounted CouncilForge CA, an explicit
`snagtime` search path, bounded connection pools, and connect/pool/statement
timeouts. The runtime containers are read-only, drop Linux capabilities, and
have explicit CPU and memory limits. Only the app and worker login roles are
enabled; migration and monitoring logins remain disabled unless an operator
temporarily provisions them.

The isolated migration must grant schema `USAGE` to
`tempocove_rls_verifier` and `tempocove_migration`. Without verifier access,
security-definer RLS functions cannot resolve SnagTime tables.

## Deploy and validate

Build with an immutable `BUILD_ID`, transfer the resulting application tree to
`/opt/snagtime/app`, and start only the SnagTime services:

```sh
cd /opt/snagtime/app
BUILD_ID=<immutable-id> docker compose -p snagtime-production \
  -f compose.production.yml up -d --no-build --force-recreate web worker
```

Before replacing containers, verify the CouncilForge database backup and stage
the isolated schema. After deployment, require all of these checks:

```sh
curl -fsS https://snagtime.aiautomationauthority.com/api/health/live
curl -fsS https://snagtime.aiautomationauthority.com/api/health/ready
docker inspect -f '{{.State.Status}} {{if .State.Health}}{{.State.Health.Status}}{{end}}' \
  snagtime-production-web-1 snagtime-production-worker-1
docker logs --tail 100 snagtime-production-web-1
docker logs --tail 100 snagtime-production-worker-1
```

Also confirm that an unauthenticated request renders the SnagTime login and
registration UI, local account routes are enabled, no SnagTime page links or
redirects to the CouncilForge Admin Dashboard, tenant isolation remains active,
and the CouncilForge PostgreSQL and API containers remain running.

## Backup and rollback

The verified pre-conversion backup is stored at:

- Server: `/opt/snagtime/backups/20260831T120327Z`
- External copy: `/Volumes/BackupPlus/VideoLab/backups/snagtime-councilforge/20260831T120327Z`

Both copies include SHA-256 checksums, globals, container/network inspection,
and a `pg_restore --list`-verified full dump. Do not restore over the live
database merely to remove SnagTime. The normal rollback is:

1. Stop the `snagtime-production` web and worker containers.
2. Redeploy the last known-good SnagTime image if the database is compatible.
3. If the schema itself must be reversed, take a fresh incident backup first,
   then restore the verified pre-conversion dump using PostgreSQL 18 tooling.
4. Confirm CouncilForge API/database health before reopening traffic.

Dropping only the `snagtime` schema is destructive and is not part of routine
rollback. It requires a fresh backup and an explicit operator decision.

## Secret rotation

Write replacement values directly to the matching files under
`/opt/snagtime/secrets`, preserve directory/file ownership and modes, update the
Admin Dashboard Worker secret when rotating SSO, and recreate both containers.
Rotate the PostgreSQL login passwords and their URL files together. Validate a
new signed login before invalidating the previous SSO secret.

## Current provider mode

This deployment intentionally uses the internal calendar, disabled outbound
email, and stub payments. Google Calendar, SMTP delivery, and Stripe payments
are not active until the production provider credentials and operational flows
are separately enabled and tested.
