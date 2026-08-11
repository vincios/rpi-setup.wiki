## Overview
NetBird is an open source platform consisting of a collection of components, responsible for handling peer-to-peer connections, tunneling, authentication, and network management (IPs, keys, ACLs, etc).

It uses open-source technologies like WireGuard®, Pion ICE (WebRTC), Coturn, and software developed by NetBird to make secure private networks deployment and management simple.

NetBird relies on four components - Client application (or agent), Management, Signal and Relay services.


## Install
> [!CAUTION]
> **Prerequisites**
> 
> This guide assumes that you have already followed the [Traefik](Traefik[🦆]) guide. In particular, 
> - Traefik must be installed and correctly configured
> - Traefik have a certificate resolver named `duckdnsResolver`
> - There is a network called `proxy` where Traefik lives
> 
> Edit the `docker-compose.yml` file to change this.


> [!IMPORTANT]
> **Note for Crowdsec users**
>
> Crowdsec's `AppSec` component doesn't play nice with gRPC (see [below](#crowdsec-blocks-grpc-routes-403-error)), 
> so if you have enabled the Traefik [Entrypoint Middleware](Traefik[🦆]#globally-via-entrypoint-middleware), 
> disable it or disable the appsec waf.

References: 
- [Self-Host Quickstart Guide](https://docs.netbird.io/selfhosted/selfhosted-quickstart)
- [Set Up External Relay Servers](https://docs.netbird.io/selfhosted/maintenance/scaling/set-up-external-relays)
- [Set Up Reverse Proxy](https://docs.netbird.io/selfhosted/migration/enable-reverse-proxy)
- [Migrate from SQLite to PostgreSQL](https://docs.netbird.io/selfhosted/maintenance/scaling/migrate-sqlite-to-postgresql)


1. Start with this [template](https://github.com/vincios/rpi-setup/tree/main/General/Netbird).

> [!TIP]
> Use this [script](basic-configuration#download-githubcom-repo-folder) to download the template.

2. Set your domain in all the configuration files. 
   
   You can use this convenience command

    ```bash
    find /path/to/netbird/folder/ -type f -exec sed -i -e 's|netbird.example.com|netbird.your.domain.com|g' {} \;
    ```

> [!NOTE]
> Netbird will be available to `netbird.your.domain.com`

3. Generate the database password
   1. Generate a random password, you can use any string
   2. Paste in a `secrets/pg_password.txt` file  
   3. Paste into the `config.yaml` file, 
      at the `server.store.dsn`, `server.authStore.dns` and `server.activityStore.dsn` parameters.

> [!IMPORTANT]
> Make sure that the  `secrets/pg_password.txt` doesn't end with a newline character. If you use `nano`, start it with the `-L` parameter.

4. Generate the auth secret key
   1. Generate a random key
      
      ```bash
      openssl rand -base64 32 | sed "s/=//g"
      ```

   2. Paste into the `config.yaml` file, at the `server.authSecret` parameter

5. Generate the datastore encryption key
   1. Generate a random key 
      
      ```bash
      openssl rand -base64 32
      ```

    2. Paste into the `config.yaml` file, 
        at the `server.store.encryptionKey` parameter

6. Optionally, change the `NB_PROXY_DOMAIN` into the `proxy.env` file

7. Start the database service and create missing database
    
    ```bash
    docker compose pull database
    docker compose up -d database
    
    # Create the Auth Database
    docker exec netbird-database psql -U postgres -c "CREATE DATABASE netbird_auth;"
    
    # Create the Activity Database
    docker exec netbird-database psql -U postgres -c "CREATE DATABASE netbird_events;"
    ```
    
8. First Run
    
    ```bash
    docker compose pull
    docker compose up -d dashboard netbird-server
    ```
    
9.  Create a proxy token
    
    ```bash
    docker exec -it netbird-server /go/bin/netbird-server token create --name "MY-Proxy" --config /etc/netbird/config.yaml
    ```
    
    1. Paste in `proxy.env`, under `NB_PROXY_TOKEN`

10. Enable proxy
    
    ```bash
    # Pull the new image
    docker compose pull proxy
    
    # Start the proxy alongside existing services
    docker compose up -d
    
    # Verify all services are running
    docker compose ps
    
    # Check proxy logs
    docker compose logs -f proxy
    ```
    
11. Start the onboarding process
12. Configure the Routing Peers (see below)


### Configure the Routing Peers
1. Create a [setup key](https://docs.netbird.io/manage/peers/register-machines-using-setup-keys)

> [!NOTE]
> *TL;DR*
>
> Create the setup key in the NetBird Management Dashboard under `Settings` → `Setup Keys` → `Create Key`

2. [Install](https://app.netbird.io/install) the netbird client
3. Login with 

    ```bash
    netbird up --management-url https://netbird.example.com --setup-key YOUR-SETUP-KEY --hostname "(OPTIONAL)" --allow-server-ssh --external-ip-map PUBLIC_IP/LOCAL_IP --extra-dns-labels OPTIONAL,COMMA,SEPARATED --interface-name OPTIONAL
    ```

> [!IMPORTANT]
> To use the `--extra-dns-labels` option make sure that `Allow Extra DNS Labels` option is enabled during the setup key creation.

> [!NOTE]
> **Note on `--external-ip-map` option**
> 
> Nebird could have some [issues](https://github.com/netbirdio/netbird/issues/5692) to advise the public IP of the peer. So to ensure more success to establish a P2P connection with the other peers we explicitly map public and private IP (see this [comment](https://github.com/netbirdio/netbird/issues/5692#issuecomment-4132382624)).
>
> If you have already enrolled the routing peer, follow this steps:
> 
> 1. Disconnect the routing peer
>     
>     ```bash
>     netbird down
>     ```
>     
> 2. Get the public ip
>     
>     ```bash
>     curl ident.me
>     # Output: 12.34.56.78
>     ```
>     
> 3. Start the client with the mapping configuration
>     
>     ```bash
>     netbird up --external-ip-map PUBLIC_IP/LOCAL_IP
>     # Example: netbird up --external-ip-map 12.34.56.78/192.168.133.140
>     ```
>     
>     You need to do this only once, as netbird automatically writes this configuration back to it's json file, so it will automatically use these settings next time it is launched. 
>     
>     Next times you can start with `netbird up` as usual.

4. [Configure the Network and add the routing peer](https://docs.netbird.io/manage/networks#concepts)


### Add Crowdsec to the Reverse Proxy
References:
- [Netbird Reverse Proxy Setup](https://docs.netbird.io/selfhosted/migration/enable-reverse-proxy#step-7-optional-enable-crowd-sec-ip-reputation)
- [Netbird CrowdSec IP Reputation](https://docs.netbird.io/selfhosted/maintenance/crowdsec)

> [!CAUTION]
> **Prerequisites**
>
> This guide assumes that you have already followed the [Crowdsec](Crowdsec) guide.

1. Add `netbird` network to the Crowdsec's compose file

    Edit the **Crowdsec `docker-compose.yml`** as follow

    ```yaml
    services:
      crowdsec:
        ...
        # add the 'netbird' network to the service's networks list
        networks: [netbird, ...]

    # declare the 'netbird' network as external
    networks:
      netbird:
        external: true
    ```
    Then restart the `crowdsec` containers.

> [!TIP]
> If you have already followed the [Traefik](Traefik[🦆]) and [Crowdsec](#Crowdsec) guides, then this point may be optional since `netbird`, `traefik` and `crowdsec` already belongs to the same `proxy` network.
>

2. Register the `netbird-proxy` remediation component (bouncer)

    ```bash
    docker compose exec crowdsec cscli bouncers add netbird-proxy
    ```

    This prints a single API key. Copy it.

3. Configure the Netbird reverse proxy

    Paste these lines to the **Netbird `proxy.env`** file

    ```ini
    NB_PROXY_CROWDSEC_API_URL=http://crowdsec:8080
    NB_PROXY_CROWDSEC_API_KEY=<bouncer-api-key-from-above>
    ```

> [!IMPORTANT]
> Replace the `<bouncer-api-key-from-above>` string with the actual Bouncer API key generated above.

> [!TIP]
> Optionally, assign a static IP to the `netbird-proxy` container inside the the `proxy` network. This prevents the spawn of stale Remediation Components each time the container ip change (e.g. when the container restarts). See this [issue](https://github.com/crowdsecurity/crowdsec/issues/3422).
> 
> Change the `proxy.networks` entry like this snippet
> 
> ```yaml
>   proxy:
>     ...
>     networks:
>       netbird:
>       proxy:
>         ipv4_address: 172.30.0.11  # CHANGE ME
> ```
> If you have followed the [Traefik](Traefik[🦆]) guide, your proxy network should be `172.28.0.0/24`
> and the snippet above should work as well.

4. Restart the proxy and verify the connection in the proxy log

    ```bash
    docker compose up -d proxy
    docker compose logs proxy | grep -i crowdsec
    ```

    You should see `CrowdSec bouncer synced initial decisions` once the LAPI connection is established. 
    
    **Note**: This message may not appear until at least one service with Crowdsec enabled has been configured.

5. Enable per service

    CrowdSec must be enabled individually on each service through the dashboard under the `Access Control` tab. Set the CrowdSec mode to `enforce` or `observe`.

> [!CAUTION]
> In `enforce` mode, if the bouncer has not completed its initial sync with the LAPI, all connections to that service will be denied. This is by design (fail-closed). If you want to avoid this during initial rollout, start with observe mode.


### Server Troubleshooting
#### Crowdsec blocks gRPC routes (403 error)
If in the Traefik access logs there are a lot of `403` errors on gRPC routes (for example, `/management.ManagementService/GetServerKey`) most likely is because of Crowdsec's WAF.

`AppSec` component doesn't play nice with gRPC (see this [comment](https://www.reddit.com/r/netbird/comments/1t2w5tp/why_does_crowdsec_waf_not_work_with_netbirdgrcp/)), so disable it for Netbird gRPC routes.

#### Proxy: connect to localhost services
When the netbird proxy and the service to expose are on the same host, you cannoct connect directly using `localhost` or `127.0.0.1`.

There are two options: 
- connect via tunnel: simply choose your netbird peer as service target. In this way, the connection is tunneled between the proxy netbird client and the host netbird client
- direct connection: connect the proxy container directly to the host. This avoid the netbird tunnel overhead

    1. In the `docker-compose.yml`, make sure the `proxy` container contains these lines

        ```yaml
        proxy:
          ...
          extra_hosts:
            - "host.docker.internal:host-gateway"
        ```

    2. During the service creation, select your proxy cluster as target (under the `Proxy Clusters` tab), then use `http://host.docker.internal` as host


#### Proxy: Crowdsec bouncer not blocking
This may be because the PROXY protocol is not properly configured. To verify, go to `Reverse Proxy` → `Access Logs`. If for each request the `Location/IP` columns shows the Traefik IP instead of the actual soruce IP, then see this [issue](https://github.com/netbirdio/netbird/issues/6059#issuecomment-4371982603).

### Clients Troubleshooting
#### Arch
On Arch systems don't use the official installation script, because it doesn't use any package manager (like pacman) but it barely copies the binary files in `/usr/bin`. So, you have to manually update launching the script. 

Instead, use the AUR packages.

```bash
yay -S netbird netbird-ui
sudo netbird service install
sudo systemctl enable --now netbird
```

> [!TIP]
> If you have already installed netbird with the official script, uninstall with this commands
>
> ```bash
> # uninstall the service
> sudo netbird service stop
> sudo netbird service uninstall
> # kill the ui
> sudo pkill -f netbird-ui
> # remove the binaries
> sudo rm /usr/local/bin/netbird
> sudo rm /usr/local/bin/netbird-ui
> sudo rm /usr/bin/netbird
> sudo rm /usr/bin/netbird-ui
> # remove system configuration files
> sudo rm -rf /etc/netbird
> sudo rm -rf /var/lib/netbird
> sudo rm -rf /var/log/netbird
> # (Optional) Remove user configuration files
> rm -rf ~/.netbird
> ```


## Backup and restore
Use the `backup.sh` script contained in the [template](https://github.com/vincios/rpi-setup/tree/main/General/Netbird). See the [backup and restore guide](backup-and-restore.md#netbird).

> [!IMPORTANT]
> You must genereate a Netbird `Access Token`.
> In the Netbird dashboard, go to `Team` → `Service User`. Create a Service User and, then, a new Access Token associated to the user.
>
> Paste the Access token in the `backup.sh` script.


