# Upgrading

Upgrading this stack means getting the current project files, applying
`schema/init.sql` to the database, and moving the application images to a new
tag. The API migrates only the tables it owns.

## Image tags

One variable, `REPORTMATE_TAG`, sets the tag on both `ghcr.io/reportmate/web`
and `ghcr.io/reportmate/reportmate-api`. It defaults to `latest`. The two images
are published by different repos with different tag schemes, so the only tag
both images carry is `latest`:

| Image | Published by | Tags |
|---|---|---|
| `ghcr.io/reportmate/reportmate-api` | [reportmate-api](https://github.com/reportmate/reportmate-api) CI on every push to `main` and on `v*` tags | `latest` and `main` (default branch), `sha-<full commit>`, and on a `v1.2.3` tag both `1.2.3` and `1.2` |
| `ghcr.io/reportmate/web` | [reportmate-app-web](https://github.com/reportmate/reportmate-app-web) on a `v*` or `YYYY.MM.DD.HHMM` git tag, or a manual run | the git tag as written (for example `2026.09.16.1139`) and `latest` |

`latest` moves at different times on each image: the API's moves with every
merge to `main`, the dashboard's only when a release tag is pushed. A plain
`docker compose pull` can therefore move you to versions you did not choose.

To pin, replace `${REPORTMATE_TAG:-latest}` on each `image:` line in
`docker-compose.yml` with a tag that exists for that image, for example
`ghcr.io/reportmate/reportmate-api:sha-<full commit>` and
`ghcr.io/reportmate/web:2026.09.16.1139`. Pick a dashboard release and an API
build from the same period; the two share the `API_INTERNAL_SECRET` contract
and the API's `/api/v1/` routes.

The tags that exist are listed on each repo's Packages page.

## The upgrade

1. Take a database dump. See [[Backup and Restore]] — the API migrates the
   schema forward on startup and there is no downgrade path. The `maintenance`
   service is on by default and permanently deletes events older than
   `EVENT_RETENTION_DAYS` (default 30), so this dump is also your copy of them.
2. Get the current project files:

```
git pull
```

3. Apply the base schema to the running database, before pulling images:

```
docker compose exec -T postgres psql -v ON_ERROR_STOP=1 -U reportmate -d reportmate < schema/init.sql
```

4. Change the image tags (`REPORTMATE_TAG` in `.env`, or the pinned tags in
   `docker-compose.yml`) to the new versions.
5. Pull the new images:

```
docker compose pull
```

6. Recreate the containers:

```
docker compose up -d
```

Compose recreates the containers whose image or definition changed. Expect a
short outage while they restart.

7. Confirm the API is healthy before you consider it done:

```
curl http://localhost:8000/api/v1/health
```

## What happens to the schema

The schema has two owners. `schema/init.sql` creates `devices`, `events` and the
module tables. Postgres runs it on its own only when the data directory is
empty, so on an existing database you run it again by hand, as in step 3. Every
statement in it is idempotent: it adds what is missing and leaves your data
alone. The API creates and migrates its own tables when it starts.

Skipping step 3 matters. A database created from an earlier version of the file
has no `devices.platform` column and no `peripherals` table, and current API
images answer every check-in with a server error until it is applied.

The API container may take longer than usual to answer on the first start after
an upgrade. Watch it rather than assuming a hang:

```
docker compose logs -f api
```

## Rolling back

Set the image tags back to the previous versions and repeat `pull` and `up -d`.
This works only if the newer version applied no migration the older code cannot
read. If the release notes mention a schema change, roll back by restoring the
dump you took in step 1 instead.

## Upgrading Postgres itself

The `postgres` service is pinned to `postgres:16-alpine` in the Compose file,
not driven by a variable. Moving to a new Postgres major version is not an
in-place edit of that line — the existing `postgres_data` volume belongs to the
old major. Dump, remove the volume, change the image, and restore. The
`maintenance` service uses the same image for its client tools, so change its
`image:` line too.

## Upgrading an appliance

An appliance built by Packer runs the same project from `/opt/reportmate`, but
under `reportmate.service`, which holds `docker compose up` in the foreground.
Take a dump first, then copy the new `docker-compose.yml`, `scripts/` and
`schema/init.sql` into the same places under `/opt/reportmate`. Apply the schema
there:

```
cd /opt/reportmate
sudo docker compose exec -T postgres psql -v ON_ERROR_STOP=1 -U reportmate -d reportmate < schema/init.sql
```

Edit `/opt/reportmate/.env` if you are changing tags, pull the images, then
restart the unit rather than running `up -d` beside it:

```
sudo docker compose pull
sudo systemctl restart reportmate.service
```

Alternatively, build a fresh image from a checkout whose image tags point at
the new versions and restore your dump into it. See [[Appliance Image]].
