# Immich PostgreSQL migration on Unraid (14–18 → 19)

Updated December 27, 2026. These files are informational deployment examples from personal testing, not a commitment to ongoing maintenance, compatibility testing or individual support. Adapt them to your own installation and consult upstream documentation. The local test was PG18 → PG19 with Immich v4.0.1 on December 26, 2026; other environments are not verified here.

Immich v4 was released December 17, 2026. Existing v3 installations can still work with v4 mobile clients. PostgreSQL 19 is recommended, not required for v4; an application upgrade and a database major-version migration are separate decisions. Immich does not backport patches to earlier releases and recommends the latest stable version. Check upstream release notes and security advisories; do not treat v3 compatibility as an ongoing security-support guarantee. See [v4 migration](https://immich.app/blog/v4-migration) and [versioning policy](https://docs.immich.app/install/upgrading/).

[Public Guides index](https://bmartino1.weebly.com/guides.html) · [Immich Compose walkthrough](https://bmartino1.weebly.com/immich-on-unraid-docker-compose-guide.html) · [Immich CA walkthrough](https://bmartino1.weebly.com/immich-on-unraid-ca-docker.html). These walkthroughs are examples, not universal migration instructions.

> [!CAUTION]
> A PostgreSQL major-version upgrade changes database files. Stop all writers and automatic updates; make a verified database backup and a separate media backup first. Never run two PostgreSQL containers against the same directory. Never delete the old data or use `docker compose down -v` to upgrade.

## Choose the correct route

| Existing PostgreSQL | Target | Method |
|---|---|---|
| 14, 15, 16, 17 or 18 | 19 | Official Immich 19 migration image |
| 19 | 19 | Production image, no major migration |
| 14 → 16 or 16 → 18 | Intermediate only | Logical backup and restore into a new empty directory, with compatible extensions |
| Older than 14 / custom or shared database | Depends on setup | Upstream PostgreSQL and Immich backup/restore instructions; do not use this template blindly |

The [published GHCR tags](https://github.com/immich-app/base-images/pkgs/container/postgres/versions) list `19-vectorchord1.5.0-upgrade` and its identical `19-vectorchord1.5.0-pgvector0.8.7-upgrade` alias. The current build matrix has no other major-version upgrade target. Regular PostgreSQL 15–19 images are not migration images. Upstream's [build matrix](https://github.com/immich-app/base-images/blob/main/postgres/versions.yaml) lists 14–18 as upgrade sources for 19. Intermediate `16-upgrade` / `18-upgrade` tags are not verified; there is no need to step through these versions to reach 19. The tested local example on December 26 was PostgreSQL 18 → 19 with Immich v4.0.1. Other listed source versions are upstream-supported, not independently tested here.

The application and database major versions are different. Review [Immich application upgrades](https://docs.immich.app/install/upgrading/), [v3 migration](https://immich.app/blog/v3-migration), and [v4 migration](https://immich.app/blog/v4-migration) before proceeding. Older pgvecto.rs installs must first follow the [VectorChord transition](https://docs.immich.app/administration/postgres-standalone/#migrating-to-vectorchord) on a compatible Immich release. Do not manually drop extensions or indexes to bypass errors. v4 requires VectorChord 0.4 or later; PostgreSQL 19 itself is recommended rather than mandatory for v4. Upstream plans to deprecate PostgreSQL below 18 in v5 and remove support in a later major release. See the [v4 migration guide](https://immich.app/blog/v4-migration).

## 1. Inventory and back up

Use your actual container name, database user and database name (examples: immich_postgres, postgres, immich). Record your current app and DB image tags/digests, network, port, credentials, container paths, and all data mounts. Disable Watchtower, Unraid auto-update and container autostart for the affected stack until verified.

```bash
docker inspect immich_postgres --format '{{.Config.Image}}'
docker inspect immich_postgres --format '{{range .Mounts}}{{println .Source "->" .Destination}}{{end}}'
docker exec immich_postgres psql -U postgres -d immich -c 'SHOW server_version;' -c 'SHOW data_directory;' -c 'SELECT extname, extversion FROM pg_extension ORDER BY 1;'
```

### Identify the original PostgreSQL installation role before stopping the old database

Run a read-only query on the original working cluster. Substitute a known working database login, database name and container name; do not assume `postgres` exists.

```bash
docker exec -it immich_postgres psql -U postgres -d immich \
  -c 'SELECT oid, rolname, rolsuper FROM pg_roles WHERE oid = 10;'
```

The current name of OID 10 is the bootstrap role required by `pg_upgrade`. Ownership of the Immich database or even `SUPERUSER` on a later-created role does not meet this check. Verify the bootstrap login, its privileges and the applicable authentication credentials before migration. If the role was renamed, use its current name. Do not change role OIDs or grant permissions as a workaround. For a custom/shared database or inaccessible bootstrap role, consult upstream or use a verified logical backup/restore path.

See PostgreSQL [check_is_install_user](https://github.com/postgres/postgres/blob/master/src/bin/pg_upgrade/check.c) and [bootstrap role catalog](https://github.com/postgres/postgres/blob/master/src/include/catalog/pg_authid.dat). The Immich [major-upgrade script](https://github.com/immich-app/base-images/blob/main/postgres/major-upgrade.sh) derives `PGUSER` from `POSTGRES_USER`. It may remove vector extensions from the old database before the install-user check fails. A failed migration is not evidence that the source is untouched.

Stop Immich and any other database clients, leaving the old database running for a logical dump. Use the verified bootstrap/administrative role for the following dump example (replace `postgres` if needed). Use the [official backup instructions](https://docs.immich.app/administration/backup-and-restore/) and preserve your library, config and Redis data as well. Example for a dedicated DB:

```bash
umask 077
set -o pipefail
docker exec immich_postgres pg_dumpall -U postgres --clean --if-exists | gzip > immich-pre-pg19.sql.gz
gzip -t immich-pre-pg19.sql.gz
```

Only proceed if the dump command exited successfully; verify restore in a separate test instance where possible. Store backups away from the source disk. Stop PostgreSQL cleanly before a filesystem backup/snapshot. Do not copy a live PostgreSQL data directory. Keep an independent pre-upgrade backup because the migrator can modify the old cluster while transferring it.

## 2. Check Unraid storage and PGDATA

Use local SSD/pool storage for PostgreSQL; e.g. `/mnt/cache/appdata/...` if your pool is actually named cache. `/mnt/user` may expose the FUSE user-share filesystem, which the current Immich image can reject. Do not bypass with IGNORE_DATABASE_FSTYPE. Confirm the actual pool location and filesystem using `findmnt -T /your/path` and `stat -f -c %T /your/path`. If moving a stopped cluster from a user share, first check every disk/pool for split files, then copy to a new verified local path preserving ownership/modes and confirm the old image can read it. Do not copy between overlapping aliases of the same files.

For the legacy mount used by this repository:

| Setting | Value |
|---|---|
| Existing host directory | The directory containing the actual old PG_VERSION |
| Container bind target | /var/lib/postgresql/data |
| PGDATA | Remove old override; image selects /var/lib/postgresql/data/19 |
| PGDATAOLD (migration only) | /var/lib/postgresql/data if PG_VERSION is directly there |
| New cluster | /var/lib/postgresql/data/19 |
| Archive | /var/lib/postgresql/data/OLD_MAJOR.bak |

For a source in a nested directory, set PGDATAOLD to that actual **container** path, not a host path. If your PG18 deployment uses the newer parent mount `/var/lib/postgresql` and `18/docker`, keep that mount, use the matching source path and let the image choose `19/docker`. Do not add a separate nested mount that splits the old/new cluster across volumes. The migrator requires both clusters on the same mount. See [entrypoint](https://github.com/immich-app/base-images/blob/main/postgres/immich-docker-entrypoint.sh) and [migration script](https://github.com/immich-app/base-images/blob/main/postgres/major-upgrade.sh).

The new Compose examples use direct service-level bind mounts controlled by `.env`. They do not define Docker named volumes. This avoids named-volume driver-option reuse and unnecessary volume creation across Compose down/up operations. All defaults assume SSD storage. The `DB_PARENT_LOCATION` bind explicitly covers the upstream PostgreSQL parent volume; `DB_DATA_LOCATION` remains the actual database directory and is mounted at `/var/lib/postgresql/data` for legacy compatibility. Keep both host paths distinct and use verified direct local pool storage.

If migrating from the old named-volume examples, first identify the existing volume and its actual backing device before stopping or removing containers:

```bash
docker volume inspect immich_postgres-data --format '{{json .Options}}'
docker inspect immich_postgres --format '{{range .Mounts}}{{println .Name .Source "->" .Destination}}{{end}}'
```

For the other services, also inspect their mounts and named-volume device options. After stopping writers and taking backups, set the `.env` paths to the verified directories containing the original files. Do not use the Docker internal `_data` mountpoint as the host path for a local-driver bind volume; use its verified `device` path or the verified direct pool equivalent. If a volume is not bind-backed, copy its data to a new verified host directory with the container stopped, preserving permissions and ownership. Pre-create and verify the intended directories and PG_VERSION; short bind syntax may otherwise create an empty directory. Use the same `.env` for both migration and production. Do not use `down -v`, `docker volume prune`, or delete old volumes to switch mounts. Unused volume metadata may remain after the transition; inspect each volume and keep it until you have verified the new deployment and backups. Never start two database containers against the same data. Existing media mounted at `/usr/src/app/upload` must follow the application-version media-path migration before switching to `/data`; do not move originals or assume database paths automatically match. See [media location documentation](https://docs.immich.app/guides/custom-locations/).

### Reported FUSE and install-user errors (December 27, 2026)

Thanks to [rutherford's report](https://forums.unraid.net/topic/146106-immich-docker-self-hosted-google-photos-setup/page/9/#comment-1645019) and the [follow-up discussion](https://forums.unraid.net/topic/146106-immich-docker-self-hosted-google-photos-setup/page/10/#findComment-1645030). An existing Compose deployment used `/mnt/user/appdata/postgres-immich-compose`; changing it to `/mnt/cache/appdata/postgres-immich-compose` addressed the `PGDATA is on 'fuseblk'` failure. Changing the database service's migration user from the application account `immichuser` to `postgres` addressed the reported `database user is not the install user` failure. These are reported fixes for that installation, not independent tests or universal values.

Verify the actual backing pool and cluster before changing the environment (example paths only):

```bash
findmnt -T /mnt/cache/appdata/postgres-immich-compose
stat -f -c %T /mnt/cache/appdata/postgres-immich-compose
find /mnt/cache/appdata/postgres-immich-compose -maxdepth 4 -name PG_VERSION -print -exec cat {} \\\;
```

Do not bypass the filesystem check with `IGNORE_DATABASE_FSTYPE=true`. A wrong or missing path can cause Docker short bind syntax to create an empty directory. Verify both database and parent mounts, the old cluster and `PGDATAOLD` before launch. Existing users should keep their real directory names and not copy fresh-install paths blindly. `.env` interpolation is not the cause; exported shell variables can override `.env` values. Run `docker compose -f docker-compose.migration.yml config --quiet` from the stack directory and inspect resolved database mounts locally with `docker compose -f docker-compose.migration.yml config database` (contains secrets: never post unredacted output).

## 3A. Compose migration (preferred for Compose users)

Existing customized stacks: edit your existing Compose database service rather than replacing the file blindly. Preserve name, network, credentials and storage; remove an obsolete PGDATA override, set verified PGDATAOLD, and set the image below. The [full migration example](docker-compose.migration.yml) and [.env example](.env) are for the legacy bind layout described above. If they match your inventory, you can use them after adjusting every path. The original production example and migration example use the same project name; do not create two separate stacks.

```yaml
image: ghcr.io/immich-app/postgres:19-vectorchord1.5.0-upgrade
```

For a standard deployment where the application login is the bootstrap role, the supplied migration file uses the existing DB username and password as before.

For a customized deployment with separate accounts, keep `DB_USERNAME` and `DB_PASSWORD` in `.env` unchanged for Immich. In your **local migration Compose file only**, replace the database service's existing `POSTGRES_USER` and `POSTGRES_PASSWORD` entries (leave the other environment entries and mounts intact):

```yaml
POSTGRES_USER: ${PG_MIGRATION_USERNAME:?Set the verified bootstrap role}
POSTGRES_PASSWORD: ${PG_MIGRATION_PASSWORD:?Set the bootstrap role password}
```

These two names are local Compose interpolation variables, not official Immich settings. In the same Bash session used to run Compose, supply the verified bootstrap login and its existing password without adding administrator secrets to the shared `.env`:

```bash
read -r -p 'Bootstrap role (OID 10): ' PG_MIGRATION_USERNAME
read -r -s -p 'Bootstrap password: ' PG_MIGRATION_PASSWORD; printf '\n'
export PG_MIGRATION_USERNAME PG_MIGRATION_PASSWORD
```

Use this CLI example only after confirming the role and authentication requirements. The Compose Manager UI may not inherit these shell variables. Do not start the application with migration credentials. Docker administrators can inspect container environment values; protect them and do not share resolved config. The migrated roles/passwords are preserved; changing container variables does not change existing role passwords. After migration, return to the verified production settings, test the original application login and database health check, and unset the temporary shell variables. This override is an illustrative, source-reviewed example, not runtime-tested here.

Start only the database initially, after bringing down the old stack (without -v):

```bash
docker compose -f docker-compose.migration.yml config --quiet
docker compose -f docker-compose.migration.yml pull database
docker compose -f docker-compose.migration.yml up -d --no-deps database
docker compose -f docker-compose.migration.yml logs -f database
```

If you edited your original file in place, omit the -f argument. Do not interrupt the transfer or allow an automatic restart loop to hide an error. If migration fails, stop the failed container and review its full logs; do not delete the old cluster or rerun blindly.

## 3B. Unraid Community Applications / standalone database

Use the existing PostgreSQL container's Edit screen to record its configuration. The new migration template is `Immich_PostgreSQL_Migration` ([XML](../../../templates/immich-postgress-migration.xml)). It is a temporary tool, not a fresh install or second permanent database.

1. Stop Immich and the original PostgreSQL container, disable autostart for both, and complete the backups above.
2. Either edit the original database container to the upgrade tag, or install the migration template with the original database **stopped**. Choose the exact existing local pool directory and the correct PGDATAOLD path. The template defaults to network none and deliberately requires the source directory to be provided. It is for the legacy /data layout; use the manual instructions above for parent/nested layouts. Set `POSTGRES_USER` to the verified bootstrap role (OID 10) and `POSTGRES_PASSWORD` to its existing password; keep the database name. The application login may differ and must not be replaced just for migration. Remove the old PGDATA variable. The new CA templates include a separate advanced PostgreSQL parent storage path to prevent an unused anonymous Docker volume. Replace cache with the actual local pool name and keep this directory separate from the database storage path. For manual edits of the original template, add the same explicit parent mapping if needed; do not change the source /data mount.
3. Start the migration container only. Read its log from the Unraid Docker tab and check PostgreSQL via docker exec (use the actual container name).
4. After verification, stop the temporary container, remove only that container (not the appdata), and edit the original database container to use `ghcr.io/immich-app/postgres:19-vectorchord1.5.0`, without PGDATAOLD or the old PGDATA override. Keep its original networking and ports and the same migrated data mount; retain the separate parent mapping as well if configured. Alternatively use the [PG19 production CA template](../../../templates/immich-postgress-19.xml), but explicitly match the migrated path, name, credentials and network. It defaults to a separate fresh-install directory to protect older deployments. Never start both.
5. Start the production DB, verify its version and data directory, then start compatible Immich. If using host networking or a published port, restrict access to trusted networks; do not expose PostgreSQL to the internet.

## 4. Verify completion and finalize

Look for a successful major-upgrade completion message (old major varies), followed by PostgreSQL readiness. A warning about the upgrade-only image is expected. During migration the old database is archived, but an archive is not a substitute for the independent backup.

```bash
docker exec immich_postgres psql -U postgres -d immich -c 'SELECT version();' -c 'SHOW data_directory;' -c 'SELECT extname, extversion FROM pg_extension ORDER BY 1;'
```

For Compose, stop the temporary stack without removing volumes, switch to the normal tag (or the [production Compose](docker-compose.yml) with the same paths), remove PGDATAOLD, validate and recreate:

```bash
docker compose -f docker-compose.migration.yml down
docker compose config --quiet
docker compose pull
docker compose up -d
docker compose ps
```

Only use the last three commands after saving the correct production file and .env. On the server check that vector indexes are rebuilt, schema migrations complete, and photos, albums, users, video playback, new uploads and smart search work. Check that backups work and all containers are healthy. Keep the old cluster and independent backups until confident. Do not change the existing DB password simply by editing .env: POSTGRES_PASSWORD is initialization-only.

## 5. Rollback / troubleshooting

Stop all writers before any recovery. The safest rollback is restoring the complete pre-upgrade snapshot/backup and the matching old Immich version, DB image, credentials and mounts. Preserve the current state separately before recovery; changes after backup can be lost. The migration image logs layout-specific archive recovery instructions, but that archive may have had vector extensions removed during upgrade. Do not treat switching the image alone as rollback or delete /19 without a verified backup. If the install-user check fails, stop and assess the old cluster against the pre-upgrade backup; the migration may already have removed vector extensions. Do not blindly retry or start Immich against a partially modified database. For FUSE, permissions, missing extension or multiple cluster errors, inspect actual paths, ownership and logs and follow upstream support guidance. Do not run recursive chmod/chown on all appdata or disable filesystem safety checks.

## 6. Intermediate 14 → 16 or 16 → 18 (advanced)

There is no verified official intermediate upgrade image in the current matrix. If a third-party dependency requires an intermediate major, keep the source intact and use a logical backup, a new empty target directory, a target image with the appropriate VectorChord/pgvector (and pgvecto.rs if needed for the backup) and matching Immich version. Review extension availability in the [official packages](https://github.com/immich-app/base-images/pkgs/container/postgres). Restore using the Immich backup/restore guide, verify the data and test app access before switching. PostgreSQL 18 and later upstream images changed default PGDATA and volume layout; follow the target image's instructions. Do not reuse the old cluster files with a different major. The direct 19 migrator is preferred for supported sources.

## References

- [Immich v4 migration](https://immich.app/blog/v4-migration)
- [Official image packages](https://github.com/immich-app/base-images/pkgs/container/postgres)
- [PostgreSQL upgrading](https://www.postgresql.org/docs/current/upgrading.html)
- [Immich backup and restore](https://docs.immich.app/administration/backup-and-restore/)
- [Immich Unraid guide](https://docs.immich.app/install/unraid/)
- [Unraid support thread](https://forums.unraid.net/topic/146106-immich-docker-self-hosted-google-photos-setup)
