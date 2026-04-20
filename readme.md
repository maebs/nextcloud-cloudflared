# NEXTCLOUD AIO — SELF-HOSTED INSTALLATION

## General

I want to move from Dropbox and self-host, so I chose NextCloud. After trials and errors, I finally got it working, and this should serve as a note (because if something is not documented, it did not happen). My working setup is the following:

**OS**: Ubuntu 24.04.4 LTS

**Host IP**: 192.168.68.3

**Public domain**: nextcloud.*domain.tld* 

**Storage**: 5TB external USB drive, formatted as ext4 (see: https://help.nextcloud.com/t/which-file-system-for-data-harddisk/4172), mounted at /media/5TB_Alpha.  The NextCloud data folder will be under /media/5TB_Alpha/NextCloud.

PLEASE... for the love of everything, and I mean this the nicest way, please read through the whole stuff first and not just blindly copy-paste everything into your machine. I know it is the era of AI and what have you (date of writing: April 2026), but some basic understanding will go a long way.

This file is the only file in this repo. 

## Ports & Firewall

Port 8080 is already occupied by AdGuard Home, so the AIO management interface is remapped to 8585. Port 11000 is used by the AIO Apache container for reverse proxy passthrough — open both:

    sudo ufw allow 8585
    sudo ufw allow 11000
    sudo ufw reload

## Docker Compose

Create a working directory and drop in the compose file:

    mkdir nextcloud-aio && cd nextcloud-aio && nano docker-compose.yml

and paste the following:

    yamlversion: "3.8"
    services:
      nextcloud:
        image: nextcloud/all-in-one:latest
        restart: always
        container_name: nextcloud-aio-mastercontainer
        volumes:
          - nextcloud_aio_mastercontainer:/mnt/docker-aio-config
          - /var/run/docker.sock:/var/run/docker.sock:ro
          - /media/5TB_Alpha/NextCloud:/media/5TB_Alpha/NextCloud:rw
        ports:
          - 85:80
          - 8585:8080
        environment:
          - APACHE_PORT=11000
          - APACHE_IP_BINDING=0.0.0.0
          - SKIP_DOMAIN_VALIDATION=true
          - NEXTCLOUD_DATADIR=/media/5TB_Alpha/NextCloud
          - SKIP_NEXTCLOUD_CHOWN=true
    
    volumes:
      nextcloud_aio_mastercontainer:
        name: nextcloud_aio_mastercontainer

**A few things worth noting here:**

 - The /media/5TB_Alpha/NextCloud bind mount sets a custom data directory on your external drive. Make sure the path exists and is writable before starting (`ls -la /media/5TB_Alpha/` to confirm it's mounted). 
 - The same path is passed via NEXTCLOUD_DATADIR so AIO writes data there instead of the default named volume.
 - `SKIP_NEXTCLOUD_CHOWN=true` prevents AIO from recursively chowning your data directory on every start — important when the target is a large drive, as that operation can take a long time or interfere with existing data ownership.
 - `SKIP_DOMAIN_VALIDATION=true` bypasses the ACME/domain reachability check that AIO normally does during setup. This is needed because you're routing traffic through Cloudflare Tunnel rather than exposing ports 80/443 directly — AIO can't verify the domain the usual way.
 - `APACHE_PORT=11000` is the port the internal Apache reverse proxy container will listen on. Your Cloudflare Tunnel should point to localhost:11000 (or 192.168.68.3:11000).

Save and exit (Ctrl+X → Y → Enter), then start the stack:

    docker compose up -d

Confirm the container is up:

    docker ps | grep nextcloud-aio-mastercontainer

## AIO Management Interface

Navigate to: `https://192.168.68.3:8585`

You'll hit a self-signed cert warning — proceed past it. The page shows your one-time AIO passphrase. Copy it somewhere safe; it's the only way into the management interface. Enter your domain (nextcloud.domain.tld) and proceed through the setup wizard. AIO will spin up the remaining containers (database, Redis, Cron, Talk, etc.) from here.

Note the generated admin credentials:
Username: `admin`
Password: `<generated>`

## Cloudflare Tunnel
If you haven't already wired this up: in your Cloudflare Zero Trust dashboard, add a public hostname pointing nextcloud.domain.tld to http://192.168.68.3:11000. **Use HTTP and not HTTPS** on the origin side — AIO's Apache handles the internal TLS termination differently and you'll get cert errors if you set the origin to HTTPS without also disabling cert verification.

## Post-install: Dropbox Integration
In the Nextcloud web UI:

- Apps → Search "Dropbox" — install the Dropbox Integration app.
- Go to Administration Settings → Connected Accounts (or the Dropbox-specific section). Follow the link to the Dropbox developer console and create a new app with the appropriate permissions (scoped access, full Dropbox or a specific folder).
- Copy the App Key and App Secret back into the Nextcloud admin panel.

For data migration: go to Administration Settings → Data Migration, authenticate with Dropbox OAuth, and follow the prompts to queue the import.


