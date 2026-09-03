# Upgrading

Upgrading this stack means moving both application images to a new tag. The
schema follows automatically; the API self-applies migrations on startup.

## Pin a tag first

`REPORTMATE_TAG` defaults to `latest`, which means an unrelated `docker compose
pull` can move you to a version you did not choose. Pin it in `.env`:

```
REPORTMATE_TAG=2026.06.0
```

The one tag drives both `ghcr.io/reportmate/web` and
`ghcr.io/reportmate/reportmate-api`, so the dashboard and API always move
together. Do not try to split them by hand-editing one image line — the two
share the `API_INTERNAL_SECRET` contract and are released as a pair.

Available tags are listed on the packages pages of
[reportmate-api](https://github.com/reportmate/reportmate-api) and
[reportmate-app-web](https://github.com/reportmate/reportmate-app-web).

## The upgrade

1. Take a database dump. See [[Backup and Restore]] — the API migrates the
   schema forward on startup and there is no downgrade path.
2. Edit `REPORTMATE_TAG` in `.env` to the new tag.
3. Pull the new images:

```
docker compose pull
```

4. Recreate the containers:

```
docker compose up -d
```

Compose recreates `api` and `web` because their image changed, and leaves
`postgres` alone. Expect a short outage while both restart.

5. Confirm the API is healthy before you consider it done:

```
curl http://localhost:8000/api/v1/health
```

## What happens to the schema

`schema/init.sql` runs only on an empty data directory, so it plays no part in
an upgrade. The API image carries its own migrations and applies them when it
starts, and it re-ensures indexes and the settings table idempotently. An
existing database therefore self-updates the first time the new API container
comes up.

This also means the API container may take longer than usual to answer on the
first start after an upgrade. Watch it rather than assuming a hang:

```
docker compose logs -f api
```

## Rolling back

Set `REPORTMATE_TAG` back to the previous tag and repeat `pull` and `up -d`.
This works only if the newer version applied no migration the older code cannot
read. If the release notes mention a schema change, roll back by restoring the
dump you took in step 1 instead.

## Upgrading Postgres itself

The `postgres` service is pinned to `postgres:16-alpine` in the Compose file,
not driven by a variable. Moving to a new Postgres major version is not an
in-place edit of that line — the existing `postgres_data` volume belongs to the
old major. Dump, remove the volume, change the image, and restore.

## Upgrading an appliance

An appliance built by Packer runs the same project from `/opt/reportmate`, but
under `reportmate.service`, which holds `docker compose up` in the foreground.
Edit `/opt/reportmate/.env`, pull the images, then restart the unit rather than
running `up -d` beside it:

```
sudo systemctl restart reportmate.service
```

Alternatively, build a fresh image with `-var reportmate_tag=<new>` and restore
your dump into it. See [[Appliance Image]].
