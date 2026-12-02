# edge-stack

A **deliberately rotten** Docker Compose stack of a sandbox organisation: old images, `latest` tags, a privileged container, no health checks, no limits.
It exists to test an orchestrator of coding agents on infrastructure code (a version written in a compose file, a deployment, a verification).
See [SCENARIOS.md](SCENARIOS.md). Never reuse anything from it.

```bash
docker compose config -q
docker compose up -d       # http://localhost:8080/
```

## Postgres 9.6 → 17 notes

- The on-disk format is not compatible across major versions: an existing `db-data` volume created by 9.6 makes the `postgres:17` container refuse to start ("database files are incompatible with server"). Dump and restore (`pg_dumpall`) or run `pg_upgrade`, or recreate the volume if the data is disposable.
- Password hashing defaults to `scram-sha-256` (was `md5`); very old client libraries without SCRAM support cannot connect.
- Removed/changed: `pg_xlog` → `pg_wal`, `pg_clog` → `pg_xact`, `xlog` functions renamed to `wal`, `recovery.conf` removed (use `postgresql.conf` and `standby.signal`), `max_wal_senders`/`wal_level` defaults changed, `public` schema no longer writable by every user (from 15), `checkpoint_segments` and `password_encryption` values changed, `unknown`-typed literals and set-returning functions in `SELECT` behave differently (10+).
- The repository has no application SQL or tests that use the database; CI only runs `docker compose config`.
