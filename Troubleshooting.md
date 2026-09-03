# Troubleshooting

Failure modes you can trace to something in this repo. Start by looking at the
containers:

```
docker compose ps
```

Then the logs for one service:

```
docker compose logs -f api
```

## Compose refuses to start: "set DB_PASSWORD in .env"

```
error while interpolating services.postgres.environment.POSTGRES_PASSWORD: required variable DB_PASSWORD is missing a value: set DB_PASSWORD in .env
```

Four variables use Compose's `:?` syntax and have no default: `DB_PASSWORD`,
`API_INTERNAL_SECRET`, `REPORTMATE_PASSPHRASE`, `NEXTAUTH_SECRET`. The message
names whichever one is empty. You are either missing `.env` entirely (`cp
.env.example .env`) or running `docker compose` from a directory other than the
one holding `.env`.

## `api` restarts in a loop with a Postgres authentication failure

The password in `DATABASE_URL` is built from `DB_PASSWORD`, but
`POSTGRES_PASSWORD` only takes effect when Postgres initialises an empty data
directory. Changing `DB_PASSWORD` in `.env` after the first start leaves the
volume holding the old password, and the API can no longer connect.

Either put the original password back in `.env`, or change it inside Postgres:

```
docker compose exec postgres psql -U reportmate -d reportmate -c "ALTER ROLE reportmate WITH PASSWORD 'new-password';"
```

Then set the same value in `.env` and `docker compose up -d`. Wiping the volume
also works and destroys all data.

## Dashboard loads but every panel is empty

The page is server-rendered fine, so `web` reaches `api` at `http://api:8000`
internally. What has failed is the browser's own call to the API. Two causes:

- `PUBLIC_API_URL` still points at `http://localhost:8000` while you are
  browsing from another machine. The browser resolves `localhost` as itself.
- `PUBLIC_URL` does not match the origin you are actually browsing, so the API
  rejects the request on CORS. `PUBLIC_URL` is what becomes `CORS_ORIGINS`.

Set both to the real public origins and recreate the containers. See
[[TLS and Reverse Proxy]].

Note the build-time caveat in [[Configuration]]: `NEXT_PUBLIC_*` values are
partly compiled into the browser bundle when the image is built, so a stale API
URL can survive an `.env` change. Serving the API at the origin the image
expects, via a proxy, is more reliable than chasing the variable.

## Tables missing, or `relation "devices" does not exist`

`schema/init.sql` is mounted into `/docker-entrypoint-initdb.d` and Postgres
runs that directory **only when the data directory is empty**. If a volume was
created before the schema file existed, or the bind mount path was wrong at
first start, the database came up empty and stayed that way.

Confirm what is in there:

```
docker compose exec postgres psql -U reportmate -d reportmate -c "\dt"
```

If the tables are genuinely absent and there is no data to lose,
`docker compose down -v` followed by `docker compose up -d` re-runs the init
script. If there is data, apply the file by hand instead:

```
docker compose exec -T postgres psql -U reportmate -d reportmate < schema/init.sql
```

Its tables, indexes, and columns all use `IF NOT EXISTS`, so re-running is safe
for those. The `CREATE TRIGGER` statements near the end do not — Postgres has
no `IF NOT EXISTS` for triggers — so on a database that already has them you
will see `trigger "update_devices_updated_at" for relation "devices" already
exists` and the script stops there. Drop the existing triggers first, or run
the file in pieces.

## Agents get 401 / 403 posting to the API

The passphrase the agent sends must be one of the values in
`REPORTMATE_PASSPHRASE`. The API accepts a comma-separated list there, so
during rotation keep the old value in the list until every endpoint has the new
one.

Check what the running container actually has, rather than what you think you
put in `.env`:

```
docker compose exec api printenv REPORTMATE_PASSPHRASE
```

## Dashboard errors on its own API calls

`API_INTERNAL_SECRET` must be byte-identical on `api` and `web`. The Compose
file wires both from one `.env` value, so a mismatch means one of the
containers is stale — it was created before you last edited `.env`. Recreate
both:

```
docker compose up -d --force-recreate api web
```

## Settings page is read-only, sign-in never appears

That is demo mode. `.env.example` ships `DEMO_MODE=true`, which reaches the
dashboard as `NEXT_PUBLIC_DEMO_MODE` and bypasses authentication. Set
`DEMO_MODE=false` and supply the Entra ID variables — setting it to `false`
without an identity provider configured leaves you with no way to sign in. See
[[Configuration]].

## `api` never starts, `postgres` sits at "starting"

`api` uses `condition: service_healthy`, so it waits for `pg_isready`. If
Postgres never turns healthy, read its log:

```
docker compose logs postgres
```

A common cause is an error inside `schema/init.sql` on a first start — Postgres
aborts initialisation and the container will not become healthy. The failing
statement appears in that log.

## Packer build fails

`packer/setup.sh` runs with `set -euo pipefail`, so the first failing command
ends the build and the failing line is in the output. The usual causes are no
network from the build VM when adding the Docker apt repository, or no KVM on
the build host (the `qemu` source sets `accelerator = "kvm"`).

CI runs `shellcheck --severity=error packer/setup.sh`, `packer validate`, and
`docker compose config --quiet`, so syntax problems in a pull request are
caught before this point.

## Appliance came up with unknown secrets

`first-boot.sh` generated them because no `.env` was present. Read them off the
booted machine:

```
sudo cat /opt/reportmate/.env
```

The three application secrets will be the same string; see
[[Appliance Image]].
