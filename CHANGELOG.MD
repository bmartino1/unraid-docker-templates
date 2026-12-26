# Change Log

All major changes to this project will be documented here.

## 2026-12-26
- Updated Immich Compose guide to v4, PostgreSQL 19 / VectorChord 1.5.0 and Valkey 9; added server cache and dependency health checks.
- Added temporary Compose and CA migration examples for PostgreSQL 14–18 → 19; documented local pool paths, backup, verification, rollback and intermediate logical migration options.
- Added separate PG19 production CA template; preserved the legacy PG18 and standalone Valkey templates to avoid automatic major upgrades.
- Simplified both Immich Compose examples to .env-controlled direct host binds; removed top-level named volumes and retained a separate PostgreSQL parent mount to avoid an unused anonymous volume. SSD defaults use verified direct pool paths for PostgreSQL.
- Reviewed new CA XMLs against the Unraid starter template and parser field reference: retained existing icon and support forum, added Read Me First, search terms and standard metadata, and explicit parent storage paths. Kept passwords masked, migration isolated and PGDATA managed by Immich.
- Added individual PostgreSQL 18, PostgreSQL 19 and migration entries to the repository README under Limited Support; linked the production and migration Compose files and upstream documentation.

## 2026-11-29
- Updated Samba template to a GHCR Docker image for GitHub Workflows automations for CVE updates to Python and samba.


## 2026-11-01
- Minor Updates to repo all around... no xml edits were made added compose files...

## 2026-10-28
- Fix Netprobe Project and docker env due to overhaul changes.

## 2026-08-17
- Fix SFTP Project and docker registry broken in CA

## 2026-08-13
- Re-added and fix ClamAV using clamdscan

## 2026-06-30
- https://ca.unraid.net/submit/help/builders
   - added repo claim and other files for CA profile
   - Updated to follow the starter recommended builder layout for future projects, plugins and dockers.

Per Unraid, suggested repository layout

```
my-ca-repo/
  README.md
  LICENSE
  .gitignore
  icon.svg
  ca_profile.xml
  templates/example-app.xml
  plugins/example-plugin.xml
```

## 2026-05-19
- SMB Docker made a template work for distribution for non-admin password change.
  - Template add support page added
  - samba web portal per feature request for non-admins to change Samba password.

## 2026-05-04 — Lifecycle Transition

### Changed
- Repository moved to a reduced Active Repository support model
- Templates recategorized as:
  - Actively Supported (root of repo)
  - Frozen Kiling-Support folder (no support) XMLs removed from REPO
  - Deprecated (end-of-life)

### Removed CA templates
- Immich template support
- Maintenance of abandoned upstream projects

### Notes
- Templates are intentionally removed from CA
- Existing users may continue using them at their own risk...

## 2026.04.07
- **Netprobe**
  - GitHub issues fixed and feature requests added

## 2026.12.01
- **Attempt to re-add and fix the unifi temaptle with non privileged per testing**
  - Add new templates to decompose old for code prosperity
  - https://github.com/lemker/unifi-os-server/issues/59#issuecomment-4087959272   

## 2026.12.01
- **Atempt to readd deprecated due to ID10t xml maintainer errors**
  - Add new templates

## 2026.11.01
- **Unifi Server OS**
  - Add new template

## 2026.10.03
- **Guides**
  - Template added for Turnkey Guide for Weebly site.
    - https://bmartino1.weebly.com/guides.html   

## 2026.13.01
- **Plexrepair**
  - Template Variables added docker images fixed.

## 2026.12.01
- **Plexrepair**
  - Complete Docker rewrite

## 2026.11.01
- **Plexrepair**
  - Added a new plex dbrepair template

## 2026.08.01
- Moved projects to Depriacted projects as they never loaded into CA
  - icloudpd-web
  - hamachi-vpn(created today didn't laod into CA after 4 hours...)
  - ckpool(still can't get to load into CA...)
- **cs-unfi-bouncer**
  - added new CA template per Docker request

## 2026.07.01
- **ALL templates were sent through grammar and spellcheck**
- Deleted old Depriacted Projects for new Year.
- **Rocket.Chat**
  - Added a new required variable for Rocket.Chat SMTP email...

## 2026.05.01
- **Rocket.Chat**
  - Added AIO Docker to fix MongoDB issues for a Rocket.Chat deployment...

## 2025.18.12
- **Docker Requests**
  - Add Docker Request Templates data to template for new users, one-click setup and done. Only to add to CA.
   - icloudpd-web
   - retro asembly

## 2025.08.12
- **Sftp2**
  - Add more data to template for new users, one-click setup and done.

## 2025.11.30
- **Netprobe**
  - Add new template Netprobe

## 2025.09.11
- **Postgres**
  - Add template edit to fix repo and appdata to v18 per Postgres Docker PGDATA change...

## 2025.04.10
- **Valkey**
  - Add template edit to add autoupdate, stay on version of application or autoupdate...
- **Redis**
  - Change image template to Bitnami legacy repo to still have a working template Docker image install

## 2025.20.09
- **Sftp2**
  - Add template edit to add autoupdate, stay on version of application or autoupdate...
  - This is a new addition of the same functionality of the other Docker, just to re-enable the auto-update capabilities.

## 2025.28.06
- **BitcoinCore**
  - Add template edit to add autoupdate, stay on version of application or autoupdate...
- **BitcoinKnots**
  - Add template edit to add autoupdate, stay on version of application or autoupdate...

## 2025.24.06
- **BitcoinCore**
  - Add template edit to add stop time
- **BitcoinKnots**
  - Add template edit to add stop time
- **CKPool**
  - Updated template — not getting added to CA? Unicode or other error

## 2025.23.06
- **BitcoinCore**
  - Add new template and data
- **BitcoinKnots**
  - Add new template and data
- **CKPool**
  - Add new template and data

## 2025.04.06
- **Postgres**
  - Template fix port 5432 in template

## 2025.24.05
- **Redis**
  - Add new template and data

## 2025.23.05
- **Postgres**
  - Add new template and data

## 2025.19.05
- **RocketChat**
  - Add new template and data
- **MongoDB-RocketChat**
  - Minor fixes to additional requirements to complete the Unraid stack

## 2025.18.05
- **MongoDB-RocketChat**
  - Add new template and data

## 2025.12.04
- **SFTP**
  - Updated template, added variable for auto update

## 2025.10.04
- **SFTP**
  - Updated template, added support [Forum](https://forums.unraid.net/topic/189050-support-sftp-fail2ban)

## 2025.09.04
- **SFTP**
  - Add new template and data
  - Template was added — Hello World — to a new Unraid CA, updated from a previous maintainer...

## 2024.23.12
- **Avahi**
  - Add template option I'm running for IPv6 and fixed some template descriptions

## 2024.22.12
- **Avahi**
  - Fix issue with Docker repo and image pull

## 2024.14.12
- **Avahi**
  - Changed to use Debian over Alpine to fix warning for missing packages
  - Updated overview and options in template for mDNS

## 2024.14.12
- **Avahi**
  - Added new template for mDNS

## 2024.09.12
- **ClamAV-clamdscan**
  - Set PUID and PGID target for file access
  - Set privileged false due to template errors via CA

- **rejettohfs3**
  - Added feature request PUID and PGID to template [Forum](https://forums.unraid.net/topic/180463-support-rejetto-hfs-3/#findComment-1495700)

## 2024.06.11
- **ClamAV-clamdscan**
  - Add new template and data

- **rejettohfs3**
  - Set VFS home file in template
  - See discussion: https://github.com/rejetto/hfs/discussions/792
  - Updated Quick Guide for extra data and fixed presentation and spelling mistakes.

## 2024.03.11
- **rejettohfs3**
  - Set network to Unraid default br0
  - Removed duplicate line at top in overview
  - Fixed example cert path and command, set it to templates path shared
  - Updated icon from rejettohfs3.png to rejettohfs.png
  - Updated Quick Guide for presentation and spelling mistakes.

## 2024.02.11
- **rejettohfs3**
  - Add links and data for new application
