# Immich v4 on Unraid — Docker Compose Setup

How to install [Immich](https://immich.app/) v4 on Unraid via the Docker Compose plugin. Updated December 27, 2026.

These files are informational deployment examples from personal testing, not a commitment to ongoing maintenance, compatibility testing or individual support. Adapt them to your own installation and consult upstream documentation. The local test was PG18 → PG19 with Immich v4.0.1 on December 26, 2026; other environments are not verified here.

Immich v4 was released December 17, 2026. Existing v3 installations can still work with v4 mobile clients. PostgreSQL 19 is recommended, not required for v4; an application upgrade and a database major-version migration are separate decisions. Immich does not backport patches to earlier releases and recommends the latest stable version. Check upstream release notes and security advisories; do not treat v3 compatibility as an ongoing security-support guarantee. See [v4 migration](https://immich.app/blog/v4-migration) and [versioning policy](https://docs.immich.app/install/upgrading/).

[Public Guides index](https://bmartino1.weebly.com/guides.html) · [Immich Compose walkthrough](https://bmartino1.weebly.com/immich-on-unraid-docker-compose-guide.html) · [Immich CA walkthrough](https://bmartino1.weebly.com/immich-on-unraid-ca-docker.html). These walkthroughs are examples, not universal migration instructions.

> [!IMPORTANT]
> Existing installations must read [PostgreSQL-Migration.md](PostgreSQL-Migration.md) before changing images or mounts. The production example is for fresh installations or a verified PG19 migration. Do not deploy it over an older database. For migration use [docker-compose.migration.yml](docker-compose.migration.yml) after checking your exact existing paths and credentials.

- **Web version of this guide**: [bmartino1.weebly.com/immich-on-unraid-docker-compose-guide](https://bmartino1.weebly.com/immich-on-unraid-docker-compose-guide.html)
- **Unraid Forum Support**: [Immich Docker — Self-Hosted Google Photos Setup](https://forums.unraid.net/topic/146106-immich-docker-self-hosted-google-photos-setup)
- **YouTube walkthrough**: [Immich Docker Compose Setup on Unraid](https://www.youtube.com/watch?v=VP-uzo9tB14)

---

## 1) Prerequisites

- **Compose.Manager** plugin installed via Community Apps.
- **Official docs and configuration tools**:
  - [Immich Docker Compose Builder](https://immich.app/docker-compose-builder) — select v4 and your preferred hardware settings; compare with the Unraid direct-bind example below rather than overwriting an existing deployment.
  - [Environment variable documentation](https://docs.immich.app/install/environment-variables/)
  - [v4 migration / breaking changes](https://immich.app/blog/v4-migration)
  - [Backup and restore](https://docs.immich.app/administration/backup-and-restore/)
  - [PostgreSQL image tags](https://github.com/immich-app/base-images/pkgs/container/postgres/versions)
  - [Immich Unraid Install](https://docs.immich.app/install/unraid)
  - [Immich Docker Compose](https://immich.app/docs/install/docker-compose/)
  - [docker-compose.yml (latest release)](https://github.com/immich-app/immich/releases/latest/download/docker-compose.yml)
  - [example.env (official)](https://github.com/immich-app/immich/blob/main/docker/example.env)

---

## 2) Prepare Unraid folders

Create these ahead of time for stack + data paths:

```bash
# Fresh installation example ONLY. Choose your actual pool name and paths first.
mkdir -p /mnt/user/appdata/immich/{photos,config,server-cache,database/redis}
mkdir -p /mnt/cache/appdata/immich/database/{postgres,postgres-parent}
```

All storage defaults assume an SSD pool. Configure the `appdata` user share to remain on your SSD pool (no mover to array); `cache` is an example pool name, not a requirement. Each service uses direct host directory bindings controlled by `.env`, just like the official Immich media and database examples. No top-level named volumes or `driver_opts` are used. The non-database paths retain the familiar `/mnt/user/appdata/immich` layout; PostgreSQL uses direct local pool paths because FUSE user shares may be rejected. The separate PostgreSQL parent bind prevents Docker from creating an unused anonymous volume while preserving the legacy `/data` mount. Immich selects and manages its own version-specific database directory; do not set PGDATA to the old cluster root. Existing installations must verify the actual backing directories, including old named-volume devices, before changing mounts. Pre-create the directories and confirm the correct PG_VERSION; short bind syntax can otherwise create a missing directory. Never substitute a fresh empty directory for existing data.

---

## 3) Add stack in Unraid UI

1. Unraid (Web UI) → **Docker** → **Compose.Manager** → **Add New Stack**
2. **New Stack**, name: `immich`
3. **Click Advanced** → Set your stack path: `/mnt/user/appdata/immich`

![Compose Manager — new stack creation](https://bmartino1.weebly.com/files/theme/UnraidComposeStack.png)

---

## 4) Edit Compose file

1. ⚙️ → *Edit Stack* → **Compose File**

![Edit Stack](https://bmartino1.weebly.com/files/theme/EditStack.webp)
![Edit Stack button](https://bmartino1.weebly.com/files/theme/EditStackButton.webp)
![Compose file editor](https://bmartino1.weebly.com/files/theme/composefile.webp)

2. Paste the `docker-compose.yml` below. Set host storage paths in `.env` and leave the service-level container mount targets unchanged. There is no final top-level `volumes:` section. If upgrading from the old named-volume examples, inventory the actual devices and verify the source data before switching to direct binds; see the migration guide.

**Source file**: [docker-compose.yml on GitHub](https://raw.githubusercontent.com/bmartino1/unraid-docker-templates/refs/heads/main/Guides/Compose/Immich/docker-compose.yml)

```yaml
# Immich v4 production example for Unraid. Fresh installs or verified migrated databases only.
# Existing installs: read PostgreSQL-Migration.md before replacing any mounts or images.
# Review upstream release compose: https://github.com/immich-app/immich/releases/latest/download/docker-compose.yml

name: immich

# STORAGE: edit the host directory variables in .env, not the mount targets.
# Direct bind mounts keep persistent data outside Docker's named-volume store.

services:
  immich-server:
    container_name: immich_server
    image: ghcr.io/immich-app/immich-server:${IMMICH_VERSION:-v4}
    # extends:
    #   file: hwaccel.transcoding.yml
    #   service: cpu
    volumes:
      # Change media storage via UPLOAD_LOCATION in .env.
      - ${UPLOAD_LOCATION:?Set UPLOAD_LOCATION in .env}:/data
      # Change server cache via SERVER_CACHE_LOCATION in .env.
      - ${SERVER_CACHE_LOCATION:?Set SERVER_CACHE_LOCATION in .env}:/cache
      - /etc/localtime:/etc/localtime:ro
    env_file:
      - .env
    ports:
      - '2283:2283'
    depends_on:
      redis:
        condition: service_healthy
      database:
        condition: service_healthy
    restart: always
    healthcheck:
      disable: false
    networks:
      immich-net:
        ipv4_address: 172.19.0.10
    logging:
      driver: local
      options:
        max-size: '10m'
        max-file: '3'
    labels:
      com.centurylinklabs.watchtower.enable: 'false'
      net.unraid.docker.icon: 'https://raw.githubusercontent.com/imagegenius/templates/main/unraid/img/immich.png'
      net.unraid.docker.webui: http://[IP]:[PORT:2283]
      folder.view: immich
      net.unraid.docker.managed: 'composeman'

  immich-machine-learning:
    container_name: immich_machine_learning
    image: ghcr.io/immich-app/immich-machine-learning:${IMMICH_VERSION:-v4}
    volumes:
      # Change ML cache via ML_CACHE_LOCATION in .env.
      - ${ML_CACHE_LOCATION:?Set ML_CACHE_LOCATION in .env}:/cache
    env_file:
      - .env
    restart: always
    healthcheck:
      disable: false
    networks:
      immich-net:
        ipv4_address: 172.19.0.11
    logging:
      driver: local
      options:
        max-size: '10m'
        max-file: '3'
    labels:
      com.centurylinklabs.watchtower.enable: 'false'
      net.unraid.docker.icon: 'https://raw.githubusercontent.com/imagegenius/templates/main/unraid/img/immich.png'
      folder.view: immich
      net.unraid.docker.managed: 'composeman'

  redis:
    container_name: immich_redis
    image: docker.io/valkey/valkey:9@sha256:1789cb9924bde095461d6d1f4543deefa5929aaff7808a86f4b8f0f275a60b91
    volumes:
      # Change Valkey data via REDIS_DATA_LOCATION in .env.
      - ${REDIS_DATA_LOCATION:?Set REDIS_DATA_LOCATION in .env}:/data
    healthcheck:
      test: ["CMD-SHELL", "redis-cli ping | grep -q PONG || exit 1"]
    restart: always
    networks:
      immich-net:
        ipv4_address: 172.19.0.12
    logging:
      driver: local
      options:
        max-size: '10m'
        max-file: '3'
    labels:
      com.centurylinklabs.watchtower.enable: 'false'
      net.unraid.docker.icon: 'https://raw.githubusercontent.com/A75G/docker-templates/master/templates/icons/redis.png'
      folder.view: immich
      net.unraid.docker.managed: 'composeman'

  database:
    container_name: immich_postgres
    image: ghcr.io/immich-app/postgres:19-vectorchord1.5.0
    shm_size: 128m
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD:?Set the existing or new database password}
      POSTGRES_USER: ${DB_USERNAME}
      POSTGRES_DB: ${DB_DATABASE_NAME}
      POSTGRES_INITDB_ARGS: '--data-checksums'
      DB_STORAGE_TYPE: ${DB_STORAGE_TYPE:-SSD}
      # Do not force PGDATA to the old cluster root.
    volumes:
      # PostgreSQL parent mount avoids an anonymous volume from the image.
      - ${DB_PARENT_LOCATION:?Set DB_PARENT_LOCATION in .env}:/var/lib/postgresql
      # Preserve the legacy database directory. Immich selects versioned PGDATA.
      # Change host storage via DB_DATA_LOCATION in .env, not the target below.
      - ${DB_DATA_LOCATION:?Set DB_DATA_LOCATION in .env}:/var/lib/postgresql/data
    restart: always
    healthcheck:
      disable: false
    networks:
      immich-net:
        ipv4_address: 172.19.0.13
    logging:
      driver: local
      options:
        max-size: '10m'
        max-file: '3'
    labels:
      com.centurylinklabs.watchtower.enable: 'false'
      net.unraid.docker.icon: 'https://raw.githubusercontent.com/A75G/docker-templates/master/templates/icons/postgres.png'
      folder.view: immich
      net.unraid.docker.managed: 'composeman'

networks:
  immich-net:
    driver: bridge
    ipam:
      config:
        - subnet: 172.19.0.0/16
          gateway: 172.19.0.1
```

3. **Save Changes**

![Save changes](https://bmartino1.weebly.com/files/theme/immichsavechanges.webp)

4. **UI Labels pop-up**: Click OK to save.

> Data from compose auto-populates only on first import; later edits won't update UI labels.

![UI labels dialog](https://bmartino1.weebly.com/files/theme/uilablescomposefile.webp)

---

## 5) Edit the .env file

1. ⚙️ → *Edit Stack* → **Env File**

![Env file editor](https://bmartino1.weebly.com/files/theme/envcomposefile.webp)

2. Paste the example below, then update storage paths, timezone and credentials. Replace `Change_Me_Password` for a fresh install; for an existing database retain the real password. Do not publish your filled-in .env. `IMMICH_VERSION=v4` stays within the v4 major release. Verify the subnet does not overlap any existing Docker or LAN network.

**Source file**: [.env on GitHub](https://raw.githubusercontent.com/bmartino1/unraid-docker-templates/refs/heads/main/Guides/Compose/Immich/.env)

```env
# Immich v4 — Unraid example. Replace placeholders locally; never commit your secrets.
# https://docs.immich.app/install/environment-variables/
TZ=America/Chicago
IMMICH_VERSION=v4

# --- Persistent storage: SSD defaults ---
# All paths are used directly by the service-level bind mounts in both Compose files.
# No top-level Docker named volumes or local-driver bind volumes are required.
# /mnt/user is the familiar Unraid share path; configure that share to stay on SSD.
# PostgreSQL MUST use a verified direct local filesystem path (not FUSE/SMB/NFS).
# cache is an example SSD pool name; change it to the actual pool on your server.
# Existing installs: inspect old mounts and named-volume devices before changing any path.
UPLOAD_LOCATION=/mnt/user/appdata/immich/photos
DB_DATA_LOCATION=/mnt/cache/appdata/immich/database/postgres
# PostgreSQL 18+ parent mount prevents an unused anonymous parent volume.
# Keep separate from DB_DATA_LOCATION for this legacy-compatible layout.
DB_PARENT_LOCATION=/mnt/cache/appdata/immich/database/postgres-parent
REDIS_DATA_LOCATION=/mnt/user/appdata/immich/database/redis
ML_CACHE_LOCATION=/mnt/user/appdata/immich/config
SERVER_CACHE_LOCATION=/mnt/user/appdata/immich/server-cache

DB_HOSTNAME=database
DB_PORT=5432
# For a standard fresh install, the application and bootstrap role are the same.
# Existing installs: retain the application login; the migrator may need a different
# bootstrap role (OID 10). See PostgreSQL-Migration.md before changing credentials.
# Do not put separate administrator credentials in this shared application env file.
DB_USERNAME=postgres
DB_DATABASE_NAME=immich
DB_PASSWORD=Change_Me_Password
# Database storage tuning: SSD (default) or HDD; does not move data.
DB_STORAGE_TYPE=SSD

REDIS_HOSTNAME=redis
REDIS_PORT=6379
REDIS_DBINDEX=0
# No Redis authentication in this private Compose network.
# Do not uncomment REDIS_PASSWORD unless Valkey is configured to require it.

# Migration only: source cluster for the legacy /data mount layout.
# For other layouts read PostgreSQL-Migration.md before starting.
PGDATAOLD=/var/lib/postgresql/data
```

3. **Save Changes**

![Save env changes](https://bmartino1.weebly.com/files/theme/immichsavechangesenv.webp)

---

## 6) Start the Immich stack

1. Click **Compose Up**.

![Compose Up](https://bmartino1.weebly.com/files/theme/compuseupdone.webp)

> On first run (image pulls), stay on this page until containers are created and running, then click **Done**.

2. Open Immich from the Docker tab via the WebUI option.

![Immich stack in Docker view](https://bmartino1.weebly.com/files/theme/immichstackwebui.webp)

3. Finish: [Post-install steps](https://immich.app/docs/install/post-install/)

---

## Optional: Hardware Acceleration

CPU is the default; no extra file is required for CPU-only use. For hardware acceleration, download the extra compose files from the same Immich release into your stack folder, select the correct service and matching ML image suffix. Confirm the GPU/driver compatibility first. The commands below use the tested v4.0.1 release tag; substitute your actual matching release.

```bash
cd /mnt/user/appdata/immich && ls   # verify docker-compose.yml is present
wget https://raw.githubusercontent.com/immich-app/immich/v4.0.1/docker/hwaccel.ml.yml
wget https://raw.githubusercontent.com/immich-app/immich/v4.0.1/docker/hwaccel.transcoding.yml
```

- [ML hardware acceleration docs](https://docs.immich.app/features/ml-hardware-acceleration)
- [Server hardware transcoding docs](https://immich.app/docs/features/hardware-transcoding/)
- [Remote ML quick start](https://docs.immich.app/guides/remote-machine-learning/)

This may require adding additional device mappings and environment variables to pass the hardware into the needed containers.

## PostgreSQL upgrades and standalone Community Apps

See [PostgreSQL migration guide](PostgreSQL-Migration.md) for direct 14–18 → 19 upgrades, intermediate backup/restore, rollback, and Unraid CA templates. Use the normal PG19 image for fresh installs. Do not install the standalone database alongside this Compose stack unless intentionally configuring a separate database.

The Compose example keeps the Unraid labels, network and existing application layout, updates Valkey to 9, adds the server cache and waits for database and Valkey health. Hardware options and resource limits should be adjusted for your own server. The official [Compose Builder](https://immich.app/docker-compose-builder) is an alternative. The Compose examples implement the full stack; the CA migration template is for a standalone database, not an extra service to add to this stack. The production CA template is a standalone PG19 option.
