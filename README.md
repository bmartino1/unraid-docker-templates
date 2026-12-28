<h1 align="center" id="heading">bmartino1 Unraid Repository</h1>

[![Platform: Unraid](https://img.shields.io/badge/Platform-Unraid-F15A2C?logo=unraid&logoColor=white)](https://unraid.net/) [![Docker Hub Repository](https://img.shields.io/badge/Docker%20Hub-bmmbmm01-2496ED?logo=docker&logoColor=white)](https://hub.docker.com/u/bmmbmm01)

Templates for Docker containers to use with Unraid.

These templates allow Docker containers to be added to Unraid through the Community Applications (CA) interface in a more GUI-friendly way, making deployment, management, and updates easier.

The templates in this repository reference Docker images and applications maintained by various upstream developers. While some containers and templates are original work, many reference open-source projects (often MIT-licensed or similarly licensed) created and maintained by others.

These templates primarily provide the configuration needed to integrate those containers into the Unraid Community Applications ecosystem. This repository, therefore, represents a combination of original templates and integrations for existing open-source Docker projects, intended to simplify the deployment of these applications within Unraid.


## Docker Compose examples (separate from CA XML)

The [ComposeTemplates directory](ComposeTemplates) includes **standalone Unraid-oriented Compose references** derived from the existing Community Applications XML definitions. These examples use Unraid `/mnt/user` and `/boot/config` host paths where relevant, and keep environment values **inside each Compose file**; no separate `.env` is required. They are not generated Docker Manager `docker create` commands, and do not include Unraid's automatic runtime labels or host metadata.

| Application | Standalone Compose |
| --- | --- |
| NetProbe | [compose.yaml](ComposeTemplates/netprobe/compose.yaml) |
| SFTP-Fail2ban | [compose.yaml](ComposeTemplates/sftp2/compose.yaml) |
| ClamAV-clamdscan | [compose.yaml](ComposeTemplates/clamdscan/compose.yaml) |
| PlexDBRepair | [compose.yaml](ComposeTemplates/plexrepair/compose.yaml) |
| RetroAssembly | [compose.yaml](ComposeTemplates/retroassembly/compose.yaml) |
| SMB User Web Portal | [compose.yaml](ComposeTemplates/sambaweb/compose.yaml) |
| Immich PostgreSQL 18 (legacy) | [compose.yaml](ComposeTemplates/immich-postgress/compose.yaml) |
| Immich v4 production stack | [docker-compose.yml](Guides/Compose/Immich/docker-compose.yml) |
| Immich PostgreSQL migration | [docker-compose.migration.yml](Guides/Compose/Immich/docker-compose.migration.yml) · [guide](Guides/Compose/Immich/PostgreSQL-Migration.md) |
| Immich Valkey | [compose.yaml](ComposeTemplates/immich-valkey/compose.yaml) |

**Safety:** existing CA XML templates remain unchanged; the new Immich migration and PG19 templates are separate. The full Immich v4 stack in Guides/Compose/Immich uses a separate [.env example](Guides/Compose/Immich/.env) and direct host bind mounts; it is not a standalone ComposeTemplates example. Do not install a standalone CA database alongside the full stack unless intentionally configuring an external database. Compose examples intentionally leave password fields empty where required; supply your own secrets before launching. The PostgreSQL example mirrors the XML's host network and current PostgreSQL 18 image and requires careful compatibility/migration checks. One-shot ClamAV/PlexDBRepair containers intentionally use `restart: 'no'`; PlexDBRepair's Docker socket is highly privileged. Refer to each upstream project for full operational requirements.

# Unraid Templates

## ✅ Active Maintained
- [Netprobe](#Netprobe)
- [SFTP-Fail2ban](#SFTP)
- [Unraid Samba Passwords](#smb-user-web-portal)

---

## ⚠️ Keep in CA (Limited Support)
- [ClamAV-clamdscan](#clamav-clamdscan)
- [Immich PostgreSQL 18 (legacy)](#postgress_immich)
- [Immich PostgreSQL 19](#immich_postgresql_19)
- [Immich PostgreSQL Migration (14–18 → 19)](#immich_postgresql_migration)
- [Valkey Redis Immich](#Redis_Valkey)
- [PlexDBRepair](#PlexDBRepair)
- [RetroAssembly](#retroassembly)

---
---

## ✅ Active Maintained

# Netprobe

<img src="https://github.com/bmartino1/unraid-docker-templates/blob/main/images/netprobe.png?raw=true" width="64" height="64">

**Netprobe**

Docker image providing Netprobe functionality in a single Python-based container.

**Application Name:** Netprobe  
**Application Site:** https://github.com/plaintextpackets/netprobe_lite

**Images Repository:** https://github.com/bmartino1/NetProbe_Python  
**Docker Repository:** https://hub.docker.com/r/bmmbmm01/netprobe  
**Unraid Support Forum:** https://forums.unraid.net/topic/195469-support-netprobe  

**[`^back to top^`](#unraid-templates)**

---

# SFTP

<img src="https://raw.githubusercontent.com/bmartino1/unraid-docker-templates/refs/heads/main/images/SFTP.png" width="64" height="64">

**SFTP and Fail2ban Server**

Note — Known as **sftp2**, an update to the Docker fork to move away from the base image and apply required fixes.  
Setting the Docker variable `debug_testing=true` will create debug folders in the `/config` volume for crossover testing.

This template adds additional Docker variables and capabilities. It is a full overhaul of SFTP, rebuilt on **Debian-slim** due to Ubuntu and OpenSSH issues in the original SFTP Fail2ban Docker image. Alpine was considered, but it is not compatible with other required applications.

Docker image for SFTP running OpenSSH server and hardened against attacks with Fail2ban.

- **Simple by Default:** One-click install, and SFTP is running. View the config folder for advanced configuration.
- **Easy Log Location:** Easily see errors and check status in the Docker log or the appdata log folder.

**Application Name:** SFTP (OpenSSH)  
**Application Site:** https://www.openssh.com/  
**Linux Man Pages:** https://manpages.ubuntu.com/manpages/noble/man5/sshd_config.5.html  

**Application Name:** Fail2Ban  
**Application Site:** https://github.com/fail2ban/fail2ban  
**Linux Man Pages:** https://manpages.ubuntu.com/manpages/noble/man1/fail2ban.1.html  

**Images Repository:** https://github.com/bmartino1/sftp2  
**Docker Repository:** https://hub.docker.com/r/bmmbmm01/sftp2  
**Unraid Support Forum:** https://forums.unraid.net/topic/189050-support-sftp-fail2ban  

**[`^back to top^`](#unraid-templates)**

# SMB User Web Portal

<img src="https://raw.githubusercontent.com/bmartino1/unraid-docker-templates/refs/heads/main/images/samba.png" width="64" height="64">  

**Images Repository:** https://github.com/bmartino1/smb-password-portal  
**Docker Repository:** https://hub.docker.com/r/bmmbmm01/unraid-smb-password-portal  
**Unraid Support Forum:** https://forums.unraid.net/topic/198949-support-samba-web-portal/    
*Feature request* for non-admin web access to change Samba password on Unraid.  

**[`^back to top^`](#unraid-templates)**

---
---

## ⚠️ Keep in CA (Limited Support)

---

# ClamAV-clamdscan

<img src="https://raw.githubusercontent.com/bmartino1/unraid-docker-templates/refs/heads/main/images/clamav.png" width="64" height="64">

**ClamAV using Clamd**

Scan and access your files directly from your disk. Use Clamdscan over Clamscan to enable multi-core support.  
**This reduced a 48-hour scan of 6 TB or more to a 6-hour scan.**

**Application Name:** ClamAV  
**Application Site:** https://www.clamav.net/

**Application Repository:** https://github.com/Cisco-Talos/clamav  
**Images Repository:** https://github.com/bmartino1/clamav-alpine  
**Docker Repository:** https://hub.docker.com/r/bmmbmm01/clamav-alpine  
**Additional Support Documentation:** https://docs.clamav.net/  
**Unraid Support Forum:** https://forums.unraid.net/topic/80868-support-clamav/

**[`^back to top^`](#unraid-templates)**

---

# Postgress_Immich

<img src="https://raw.githubusercontent.com/bmartino1/unraid-docker-templates/refs/heads/main/images/postgresql-immich-logo.png" width="64" height="64">

**Immich_PostgreSQL (PostgreSQL 18)**

Existing PostgreSQL 18 / VectorChord template, retained unchanged for current users under limited support. Do not replace its image with a new major version without a verified backup and migration. See the Immich guides at https://bmartino1.weebly.com/guides.html.

**Application Name:** Immich_PostgreSQL (PostgreSQL 18)  
**Application Site:** https://www.postgresql.org/support/  
**Images Repository:** https://github.com/immich-app/base-images/pkgs/container/postgres  
**Docker Repository:** `ghcr.io/immich-app/postgres:18-vectorchord1.1.1-pgvector0.8.5`  
**Upstream Project:** https://github.com/immich-app/base-images  
**Unraid Support Forum:** https://forums.unraid.net/topic/146106-immich-docker-self-hosted-google-photos-setup  
**CA Template:** [immich-postgress.xml](templates/immich-postgress.xml)  
**Additional Support Documentation:** [PostgreSQL migration and recovery](Guides/Compose/Immich/PostgreSQL-Migration.md) · [Immich v4 Compose guide](Guides/Compose/Immich/ImmichReadme.md)  

**[`^back to top^`](#unraid-templates)**

---

# Immich_PostgreSQL_19

<img src="https://raw.githubusercontent.com/bmartino1/unraid-docker-templates/refs/heads/main/images/postgresql-immich-logo.png" width="64" height="64">

**Immich_PostgreSQL_19**

PostgreSQL 19 with VectorChord 1.5.0 for new standalone Immich databases or verified migrated clusters. PostgreSQL 19 is optional for Immich v4. These files are informational deployment examples from personal testing, not a commitment to ongoing maintenance, compatibility testing or individual support. Adapt them to your own installation and consult upstream documentation. The local test was PG18 → PG19 with Immich v4.0.1 on December 26, 2026; other environments are not verified here. Public walkthroughs: [Guides](https://bmartino1.weebly.com/guides.html). Choose the correct local pool, data directory, network and credentials. This is not an in-place major-version migrator. Limited support: upstream maintains the image.

**Application Name:** Immich_PostgreSQL_19  
**Application Site:** https://www.postgresql.org/support/  
**Images Repository:** https://github.com/immich-app/base-images/pkgs/container/postgres  
**Docker Repository:** `ghcr.io/immich-app/postgres:19-vectorchord1.5.0`  
**Upstream Project:** https://github.com/immich-app/base-images  
**Unraid Support Forum:** https://forums.unraid.net/topic/146106-immich-docker-self-hosted-google-photos-setup  
**CA Template:** [immich-postgress-19.xml](templates/immich-postgress-19.xml)  
**Additional Support Documentation:** [PostgreSQL migration and recovery](Guides/Compose/Immich/PostgreSQL-Migration.md) · [Immich v4 Compose guide](Guides/Compose/Immich/ImmichReadme.md)  

**[`^back to top^`](#unraid-templates)**

---

# Immich_PostgreSQL_Migration

<img src="https://raw.githubusercontent.com/bmartino1/unraid-docker-templates/refs/heads/main/images/postgresql-immich-logo.png" width="64" height="64">

**Immich_PostgreSQL_Migration**

Temporary, offline migration utility using the official Immich upgrade image. Supports PostgreSQL 14, 15, 16, 17 and 18 to 19. Stop Immich and the old database, disable automatic updates and autostart, and verify independent backups before use. After migration switch to the normal PG19 image and preserve the migrated storage. Not for new installations. Informational example: only PG18 to PG19 was locally tested; other source majors are supported upstream. Before migrating, verify the original bootstrap role (OID 10), not merely an application account or later-created superuser. See the migration guide for the reported FUSE and install-user errors.

**Application Name:** Immich_PostgreSQL_Migration  
**Application Site:** https://www.postgresql.org/support/  
**Images Repository:** https://github.com/immich-app/base-images/pkgs/container/postgres  
**Docker Repository:** `ghcr.io/immich-app/postgres:19-vectorchord1.5.0-upgrade`  
**Upstream Project:** https://github.com/immich-app/base-images  
**Unraid Support Forum:** https://forums.unraid.net/topic/146106-immich-docker-self-hosted-google-photos-setup  
**CA Template:** [immich-postgress-migration.xml](templates/immich-postgress-migration.xml)  
**Additional Support Documentation:** [PostgreSQL migration and recovery](Guides/Compose/Immich/PostgreSQL-Migration.md) · [Immich v4 Compose guide](Guides/Compose/Immich/ImmichReadme.md)  

**[`^back to top^`](#unraid-templates)**

---

# Redis_Valkey

<img src="https://raw.githubusercontent.com/A75G/docker-templates/master/templates/icons/redis.png" width="64" height="64">

**Valkey_Immich**

* see Immich guides https://bmartino1.weebly.com/guides.html

Docker image for Immich running Valkey, a Redis-compatible alternative. Includes additional Docker variables for an easier one-click install.

**Application Name:** Valkey  
**Application Site:** https://valkey.io/

**Docker Repository:** https://hub.docker.com/r/valkey/valkey  
**Unraid Valkey Support Forum:** https://forums.unraid.net/topic/186953-support-valkey/  
**Unraid Immich Support Forum:** https://forums.unraid.net/topic/146106-immich-docker-self-hosted-google-photos-setup  

**[`^back to top^`](#unraid-templates)**

---

# PlexDBRepair

<img src="https://raw.githubusercontent.com/linuxserver/docker-templates/master/linuxserver.io/img/plex-logo.png" width="64" height="64">

**PlexDBRepair**

Docker image providing [ChuckPa](https://github.com/ChuckPa) Plex DBRepair script to Unraid. https://github.com/ChuckPa/DBRepair

**Application Name:**  DB-Plex-Repair   
**Images Repository:** https://github.com/bmartino1/plex-dbrepair-docker     
**Docker Repository:** https://hub.docker.com/r/bmmbmm01/plex-dbrepair     
**Unraid Support Forum:** https://forums.unraid.net/topic/196453-support-plex-db-repair-docker   

**[`^back to top^`](#unraid-templates)**

---

# Docker_Requests
https://forums.unraid.net/topic/32276-docker-requests  
To add to CA only... data per forum post...

**[`^back to top^`](#unraid-templates)**

---

# retroassembly  

<img src="https://github.com/arianrhodsandlot/retroassembly/raw/main/public/assets/logo/logo-512x512.png" width="64" height="64">  

**Application Site:** https://retroassembly.com/    
**Images Repository:** https://github.com/arianrhodsandlot/retroassembly#option-2-self-host-with-docker  

**[`^back to top^`](#unraid-templates)**


---
---


