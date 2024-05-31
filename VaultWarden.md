## Overview
[VaultWarden]() is an unofficial Bitwarden compatible server written in Rust.

## Install VaultWarden [🦆]
> [!WARNING]
> Immich requires [docker](#install-docker).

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

5. [Configure fail2ban](#configure-fail2ban)

## Configure fail2ban
> [!WARNING]
> Make sure you have installed [fail2ban](fail2ban#install)


Follow official [docs](https://github.com/dani-garcia/vaultwarden/wiki/Fail2Ban-Setup).


> [!TIP]
> Logs file location is `./vw-data/logs`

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
    > Set the logs path. Logs file location is `./vw-data/logs`

## First run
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

4. Start the container

    ```bash
    $ docker compose up -d
    ```
