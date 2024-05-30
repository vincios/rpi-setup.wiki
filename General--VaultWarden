## VaultWarden
[VaultWarden]() is an unofficial Bitwarden compatible server written in Rust.

### Install VaultWarden [🦆]
> [!WARNING]
> Immich requires [docker](#install-docker).

1. Create a `vaultwarden` folder somewhere

2. Create a `docker-compose.yml` file inside it, paste the following code

    ```yml

    ```

3. Download the default `.env` file

    ```bash
    $ wget -O .env https://raw.githubusercontent.com/dani-garcia/vaultwarden/main/.env.template
    ```

4. Edit the `.env` file
    1. Uncomment a `DOMAIN` variable, edit it according to your domain

5. [Configure fail2ban](https://github.com/dani-garcia/vaultwarden/wiki/Fail2Ban-Setup)

  > [!TIP]
  > Unless changed with the `LOGS_LOCATION` env variable, the default logs location is `./vw-logs`


### First run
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