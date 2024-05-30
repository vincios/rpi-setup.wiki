# Overview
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
    1. Set the `DOMAIN` variable, edit it according to your domain

5. [Configure fail2ban](https://github.com/dani-garcia/vaultwarden/wiki/Fail2Ban-Setup)

    1. Make sure you have installed [fail2ban]([GENERAL]%20fail2ban.md]#Install)

  > [!TIP]
  > Unless changed with the `LOGS_LOCATION` env variable, the default logs location is `./vw-logs`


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
# Useful commands