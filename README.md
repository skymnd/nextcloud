# Nextcloud in a homelab

This repo is my personal configuration for using Nextcloud
on my homelab.
Nextcloud is an open-source platform for file synchronization
and content collaboration, and the
[Nextcloud docs](https://docs.nextcloud.com/) are 
pretty good and can explain a bit more about what that
means.
This Nextcloud instance is currently not internet-facing
and is deployed using the service in the `docker-compose.yml`
file.

## Pre-Installation Configuration

In TrueNAS create a user with the following values:
| Username | UID | GID | Home directory | Shell | Full Name |
|---|---|---|---|---|---|
| www-data | 33 | 33 | /nonexistent | /bin/sh | www-data |

Also create a group with the following values:

| Group | GID |
|---|---|
|www-data |33 |

Ensure the data set is shared via NFS and initially set  `Maproot user` to "root"
and `Maproot group` to "wheel".

## Post-Installation Configuration

After the Nextcloud container has booted and completed its initial
database installation, several system settings need to be applied
manually to clear administrative warnings and configure email. 

Because Nextcloud's configuration is managed internally after the
first boot, these settings are injected directly into the running
container using Nextcloud's `occ` command-line tool.

Ensure you are in the same directory as the `docker-compose.yml`
file, and run the following commands on the Proxmox host.

### 1. System Settings
These commands configure the server identifier, set the default
region for phone number formatting, and schedule heavy background
cron jobs to run during off-hours.

```bash
# Set default phone region to UK (GB) for contacts formatting
docker compose exec --user www-data app php occ config:system:set default_phone_region --value="GB"

# Set a unique Server ID for this Proxmox deployment
docker compose exec --user www-data app php occ config:system:set server_id --value="nextcloud_pve1"

# Set maintenance window to start at 03:00 UTC
docker compose exec --user www-data app php occ config:system:set maintenance_window_start --type=integer --value=3

# Migrate mimetypes to better handle certain filetypes
docker compose exec --user www-data app php occ maintenance:repair --include-expensive

# Disable AppAPI (Not used in this deployment)
docker compose exec --user www-data app php occ app:disable app_api

# Enable metrics scraping from docker IP address range (i.e. for Prometheus)
docker compose exec --user www-data app php occ config:system:set openmetrics_allowed_clients 0 --value="172.18.0.0/16"

# Allow OIDC to connect to local IP address
docker compose exec --user www-data app php occ config:system:set user_oidc httpclient.allowlocal --value=true --type=boolean
```

### 2. TrueNAS Permissions

Return `Maproot User` and `Maproot Group` to their
default values and set `Mapall User` and `Mapall Group`
to "www-data". Restrict the share to the Nextcloud host IP.

### 3. OpenID Connect

In Nextcloud, navigate to apps and install the
**OpenID Connect user backend** app.
Follow 
[the docs](https://integrations.goauthentik.io/chat-communication-collaboration/nextcloud/)
to set up OIDC.

