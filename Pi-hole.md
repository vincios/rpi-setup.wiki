## Overview
The Pi-hole® is a DNS sinkhole that protects your devices from unwanted content without installing any client-side software.

> [!NOTE]
> Since [Pihole v6](https://pi-hole.net/blog/2025/02/18/introducing-pi-hole-v6) the web server is directly embedded into the pihole-FTL binary. This eliminates the need for `lighttpd`/`nginx` and `PHP`.
>
> The web server configuration for old v5 is still in the [legacy](https://github.com/vincios/rpi-setup-old/blob/master/general-setup.md#install-pi-hole) wiki.
>

## Install Pi-hole
1. Make sure that your system is fully updated (with `apt`)
2. [Install Pi-hole](https://docs.pi-hole.net/main/basic-install/)

    ```bash
    $ curl -sSL https://install.pi-hole.net | bash
    ```

    ⚠️ Make note of the admin password

3. Change the http port to 8088

    ```bash
    $ sudo pihole-FTL --config webserver.port "8088o,8443os,[::]:8088o,[::]:8443os"
    ```
4. Install [whitelist](https://github.com/anudeepND/whitelist)

> [!CAUTION]
> ⚠️ Maybe [deprecated](https://github.com/anudeepND/whitelist/issues/273)?



    ```bash
  	$ git clone https://github.com/anudeepND/whitelist.git
    $ sudo python3 whitelist/scripts/whitelist.py
	  ```

Notes: 
- Current block lists are taken from [here](https://www.andreadraghetti.it/block-list-e-white-list-per-pi-hole-e-ad-blocker/).

## Traefik configuration
- Follow [Annex: Add custom dynamic configuration](#annex-add-custom-dynamic-configuration), use the following configuration:

    <details>
    <summary>✨ Click to see the code</summary>

    ```yml
    http:
      routers:
        pi-hole:
          rule: Host(`pihole.{{ env "DUCKDNS_DOMAIN"}}.duckdns.org`)
          service: "pi-hole"

          # Middlewares to which the request will be forwarded when the route is activated
          # Optional
          middlewares:
            - redirect-to-admin
            - authentication

          # Enable the TLS encryption
          # Normally, you should not need to edit this section
          tls:
            certResolver: "duckdnsResolver"
            domains:
              - main: "{{ env "DUCKDNS_DOMAIN"}}.duckdns.org"
                sans:
                  - "*.{{ env "DUCKDNS_DOMAIN"}}.duckdns.org"

      middlewares:
        redirect-to-admin:
          redirectRegex:
            regex: "^https://([^/]+)/?$"
            replacement: "https://${1}/admin/"

      # Service's urls where the request will be forwarded
      services:
        pi-hole:
          loadBalancer:
            servers:
            - url: "http://127.0.0.1:8088/admin/"
    ```

    </details>


## Update
```sh
$ sudo pihole -up
```