## Overview
[VaultWarden]() is an unofficial Bitwarden compatible server written in Rust.

## Install VaultWarden [🦆]
> [!WARNING]
> Vaultwarden requires [docker](#install-docker).

1. Create a `vaultwarden` folder somewhere

2. Clone the `docker-compose.yml`

    ```bash
    $ wget https://raw.githubusercontent.com/vincios/rpi-setup/main/General/VaultWarden/docker-compose.yml
    ```

3. Clone the default `.env` file

    ```bash
    $ wget -O .env https://raw.githubusercontent.com/vincios/rpi-setup/main/General/VaultWarden/example.env
    ```

4. Setup the `.env` file
    
    - Set the `DOMAIN` variable, edit it according to your domain
    - Only after [first run](#first-run), set `SIGNUPS_ALLOWED` to false.

5. [Configure fail2ban](#configure-fail2ban)

6. [Configure logrotate](#configure-logrotate)

7. [Configure SMTP](https://github.com/dani-garcia/vaultwarden/wiki/SMTP-Configuration)

> [!TIP]
> SMTP could be configured via `.env` variables or via the Admin page (if enabled).
>
> You could rely on external SMTP Severs (like [Resend](https://resend.com) or [these](https://github.com/dani-garcia/vaultwarden/wiki/SMTP-Configuration#smtp-servers)) but note that this requires you are able to verify your domain through DNS Records.


8. Configure your reverse proxy ([traefik](#traefik-configuration))

9. Configure your backup strategy

10. Follow first run [steps](#first-run)

## Configure fail2ban
> [!WARNING]
> Make sure you have installed [fail2ban](fail2ban#install)

Follow official [docs](https://github.com/dani-garcia/vaultwarden/wiki/Fail2Ban-Setup). 

Default filter/jail configuration snippets should be enough ([vault](https://github.com/dani-garcia/vaultwarden/wiki/Fail2Ban-Setup#setup-for-web-vault) / [admin](https://github.com/dani-garcia/vaultwarden/wiki/Fail2Ban-Setup#setup-for-admin-page)), follow the other note and/or tips only in case of trouble.

In case of trouble, make sure you satisfy [pre-requisiteş](https://github.com/dani-garcia/vaultwarden/wiki/Fail2Ban-Setup#pre-requisite) and follow accurately the tips in [this](https://github.com/dani-garcia/vaultwarden/wiki/Fail2Ban-Setup#testing-fail2ban) paragraph.


> [!IMPORTANT]
> Logs file location is `./vw-data/logs/vaultwarden.log`, make sure to specify your full path into the jails configuration parameters.

## Configure logrotate
1. Create the logrotate file

    ```sh
    $ sudo nano /etc/logrotate.d/vaultwarden
    ```

2. Paste the following content

    ```
    /your/logs/path/*.log {
        # Rotate daily
        daily
        # Rotate when the size is bigger than 5MB
        size 5M
        # Compress old log files
        compress
        # Keep 4 rotations of log files before removing or mailing to the address specified in a mail directive
        rotate 4
        # Truncate the original log file in place after creating a copy
        copytruncate
        # Don't panic if not found
        missingok
        # Don't rotate log if file is empty
        notifempty
        # Add date instead of number to rotated log file
        dateext
    }
    ```

> [!IMPORTANT]
> Logs file location is `./vw-data/logs/vaultwarden.log`, make sure to specify your full path at the top of the logrotate file.


## Traefik configuration
Follow [Annex: Add custom dynamic configuration](#annex-add-custom-dynamic-configuration).


Use this example as reference.

<details>
<summary>✨ Click to see the code</summary>

```yml
http:
  routers:
    # We split the http router (my-router-http) from the https router (my-router) to better handle the cases where we need a http connection
    # But in most cases, the http router doesn't need to be touched, since it simply redirects to the https router (where all the router configuration must be set). Just set its 'rule' and 'service' parameter>    vaultwarden-http:
      rule: (Host(`subdomain.{{ env "DUCKDNS_DOMAIN"}}.duckdns.org`) && PathPrefix(`/subpath/`))
      entrypoints:
        - web
      middlewares:
        - redirect-to-https
      service: "vaultwarden"

    vaultwarden:
      rule: (Host(`subdomain.{{ env "DUCKDNS_DOMAIN"}}.duckdns.org`) && PathPrefix(`/subpath/`))
      entrypoints:
        - websecure
      service: "vaultwarden"

      # Middlewares to which the request will be forwarded when the route is activated
      # Optional
      middlewares:

      # Enable the TLS encryption
      # Normally, you should not need to edit this section
      tls:
        certResolver: "duckdnsResolver"
        domains:
          - main: "{{ env "DUCKDNS_DOMAIN"}}.duckdns.org"
            sans:
              - "*.{{ env "DUCKDNS_DOMAIN"}}.duckdns.org"

  # Service's urls where the request will be forwarded
  services:
    vaultwarden:
      loadBalancer:
        servers:
        - url: "http://127.0.0.1:8666/subpath/"
```
</details>


**Note:** Since IP access is limited to localhost (via `docker-compose.yml` port), the Service IP must be `http://127.0.0.1:8666`. Make sure that the reverse proxy is on the same host of the vaultwarden server.

**Note:** If you use a [subpath](https://github.com/dani-garcia/vaultwarden/wiki/Using-an-alternate-base-dir) (like advised [here](https://github.com/dani-garcia/vaultwarden/wiki/Hardening-Guide#hiding-under-a-subdir)), make sure that all your subpath (like `PathPrefix` or Service URL) MUST end with a trailing `/`.

## First run
> [!NOTE]
> Access via IP is limited only to localhost (see `port` entry of `docker-compose.yml`), so you cannot access to the service using the server LAN IP.
>
> Make sure to setup HTTPS access via [reverse proxy](#traefik-configuration) before to continue.


If you want to [enable the Admin page](https://github.com/dani-garcia/vaultwarden/wiki/Enabling-admin-page) and generate the `ADMIN_TOKEN` via a temporary container, follow the steps 1-3.

Otherwise, skip to the step 4.

In the `docker-compose.yml` folder
1. Pull the container

    ```bash
    $ docker compose pull
    ```

2. Generate the `ADMIN_TOKEN`

    ```bash
    $ docker run --rm -it vaultwarden/server /vaultwarden hash --preset owasp
    ```

3. Paste the result into the `.env` file
4. (Temporarily) enable user registration 

    - Set the `SIGNUPS_ALLOWED` variable into the `.env` file to `true`

> [!TIP]
> If the Admin page is enabled, you can skip this step and register the user via an Admin [invitation mail](https://github.com/dani-garcia/vaultwarden/wiki/Disable-registration-of-new-users#invitations-via-the-admin-page).

5. Start the container

    ```bash
    $ docker compose up -d
    ```

6. (Optional) Configure via Admin page
7. Create the account
8. ⚠️ Disable user registration
   - Set the `SIGNUPS_ALLOWED` variable into the `.env` file to `false`
9. ⚠️Setup your [backups](backup-and-restore.md#vaultwarden)!