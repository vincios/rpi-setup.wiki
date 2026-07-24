## Traefik [🦆]
Traefik is designed to run in docker and auto discover the services by its [providers](https://doc.traefik.io/traefik/providers/overview/) (like the [docker](https://doc.traefik.io/traefik/providers/docker/) one). But in this setup, we will install it locally and use the [file provider](https://doc.traefik.io/traefik/providers/file/) to define the dynamic configuration (i.e. Routers, Services and Middlewares).

Starting from [this](https://adapttive.com/blog/deploying-node-js-app-with-pm-2-and-traefik/) guide, we will skip the node part and change the acme configuration to work with Duckdns.

## Install
Start with this [template](https://github.com/vincios/rpi-setup/tree/main/General/Traefik) folder.

> [!TIP]
> Use this [script](basic-configuration#download-githubcom-repo-folder) to download the template.

1. Update the image version. See the [relases](https://github.com/traefik/traefik/releases) list to find the latest major version
    
    ```yaml
    # docker-compose.yml
    services:
      traefik:
        image: traefik:v3.7 # TODO: Update this
        container_name: traefik
        restart: unless-stopped
    ```
2. Set your email for letsencrypt certificate renewal
    
    ```yaml
    # static.yml
    ...
    certificatesResolvers:
      # Use dns-01 challenge with duckdns
      duckdnsResolver:
        acme:
          # Email address used for Let's Encrypt registration.
          email: YOUR_EMAIL
    ```

3. Set your duckdns parameters

    ```ini
    # traefik.env
    DUCKDNS_DOMAIN=YOUR_DUCKDNS_DOMAIN  # Duckdns domain WITHOUT .duckdns.org
    DUCKDNS_TOKEN=YOUR_DUCKDNS_TOKEN
    ```

4. Configure the BasicAuth middleware. See the [documentation](https://doc.traefik.io/traefik/reference/routing-configuration/http/middlewares/basicauth/)

    ```yaml
    # dynamic/middlewares.yml
    authentication:
      basicAuth:
        users:
          - "user:password-hash"  # TODO: configure authentication
    ```

5. Set the permissions on the `acme.json` file

    ```bash
    chmod 600 acme/acme.json
    ```
6. (Optionally) change the `dynamic/dashboard.yml` configuration

7. Start the docker stack

### Configure log rotation
Traefik doesn't rotate log files by default, so we use `logrotate` to rotate the log files.

1. `logrotate` should already be installed on Raspberry OS, you can check this with the command

    ```bash
    $ logrotate -v
    ```

    If not, install it

    ```bash
    $ sudo apt install logrotate
    ```

2. Create the file `/etc/logrotate.d/traefik` (with `sudo`) and paste this content
   
    ```config
    /YOUR/TRAEFIK/FOLDER/ABSOLUTE/PATH/logs/*.log {
      compress
      rotate 7
      daily
      missingok
      notifempty
      dateext
      postrotate
        docker kill --signal=USR1 traefik
      endscript
    }
    ```

    💡 This configuration will daily compress the logs files, keeping the last 7 days logs and deleting the oldest ones. See this [logrotate](https://guide.debianizzati.org/index.php/Logrotate:_configurare_la_rotazione_automatica_dei_log) tutorial, and the `man logrotate` command.

## Configure Services (dynamic configuration)
This configuration enables both the [file](https://doc.traefik.io/traefik/reference/routing-configuration/other-providers/file/) provider and the [docker](https://doc.traefik.io/traefik/reference/routing-configuration/other-providers/docker/) provider.

### Docker provider
1. Add the service to the `proxy` network
    ```yaml
    services:
      service:
        networks: [app_network, proxy]
    # ...
    networks:
      app_network:
        name: app_network
      proxy:
        external: true
    ```

Use labels in the service `docker-compose.yaml` file. See the example below.

```yaml
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.dashboard.rule=Host(`example.${DUCKDNS_DOMAIN}.duckdns.org`)"
      - "traefik.http.routers.dashboard.entrypoints=websecure"
      - "traefik.http.routers.dashboard.service=api@internal"
      - "traefik.http.routers.dashboard.tls=true"
      - "traefik.http.routers.dashboard.tls.certresolver=duckdnsResolver"
      - "traefik.http.routers.dashboard.tls.domains[0].main=${DUCKDNS_DOMAIN}.duckdns.org"
      - "traefik.http.routers.dashboard.tls.domains[0].sans=*.${DUCKDNS_DOMAIN}.ccloudss.duckdns.org"
```
> [!NOTE]
> Don't forget to add `DUCKDNS_DOMAIN` to the `.env` file.

### File provider
See [Annex: Add custom dynamic configuration](#annex-add-custom-dynamic-configuration).

> [!TIP]
> You can find an exaple in `dynamic/new-service.yml.example`.


## Add Crowdsec
References:
- [Crowdsec Bouncer Traefik Plugin](https://plugins.traefik.io/plugins/6335346ca4caa9ddeffda116/crowdsec-bouncer-traefik-plugin)
- [CrowdSec WAF QuickStart for Traefik](https://docs.crowdsec.net/docs/next/appsec/quickstart/traefik)
- [Configuring CrowdSec with Traefik by LRVT](https://blog.lrvt.de/configuring-crowdsec-with-traefik/#configuring-traefik)

> [!CAUTION]
> **Prerequisites**
>
> This guide assumes that you have already followed the [Crowdsec](Crowdsec) guide.


### 1. Configure Crowdsec
1. Add the `proxy` network to the Crowdsec's compose file

    Edit the **Crowdsec `docker-compose.yml`** as follow

    ```yaml
    services:
      crowdsec:
        ...
        # add the 'proxy' network to the service's networks list
        networks: [proxy, ...]

    # declare the 'proxy' network as external
    networks:
      proxy:
        external: true
    ```

2. Add the `crowdsecurity/traefik` collection to the `COLLECTIONS` environment variable

3. Add the `TRAEFIK_LOGS_FOLDER` environment variable to the **Crowdsec `.env`** file and point it to the folder where the `access.log` file resides

> [!TIP]
> You can use environment variables (like `$HOME`)


4. Create the `crowdsec/acquis.d/traefik.yaml` file and ensure that it reflects this content

    ```yaml
    poll_without_inotify: false
    filenames:
      - /var/log/traefik/*.log
    labels:
      type: traefik
    ```

5. Register the `traefik-bouncer` bouncer

    ```bash
    docker exec crowdsec cscli bouncers add traefik-bouncer
    ```
   
  This prints a single API key. Copy it.

6. Restart the crowdsec container

    ```bash
    docker compose up -d --force-recreate
    ```
### 2. Configure Traefik   

#### Static configuration
Edit the **static** configuration file (`static.yaml`) as follow

1. Configure the `accessLog` entry as follow

    ```yaml
    accessLog:
      filePath: "/var/log/traefik/access.log"
      format: json
      filters:
        statusCodes:
          - "200-299" # log successful http requests
          - "400-599" # log failed http requests
      # disable collect logs as in-memory buffer before writing into log file
      bufferingSize: 0
      fields:
        headers:
          # drop all headers per default
          defaultMode: drop
          names:
            # keep only user agent strings
            User-Agent: keep
    ```

> [!NOTE]
> **Explaination of the settings above**
> 
> As you can see, we change the log type to json to speedup the parsing of the file for the CrowdSec parser.
> 
> We log successful (200-299) and unsuccessful (400-599) HTTP requests and disable the buffering. This ensures that CrowdSec can act upon the logs instantly with no time delay.
>
> Moreover, we include the user-agent string in the logs. This helps CrowdSec to identify bad bots and block threat actors using known hacking tooling (nmap, gobuster, sqlmap etc.).

2. Add the [Crowdsec Bouncer Traefik Plugin](https://plugins.traefik.io/plugins/6335346ca4caa9ddeffda116/crowdsec-bouncer-traefik-plugin) definition
    
    ```yaml
    # Static configuration

    experimental:
      plugins:
        bouncer:
          moduleName: github.com/maxlerebourg/crowdsec-bouncer-traefik-plugin
          version: vX.Y.Z # Find latest version on the plugin web page
    ```

#### Dynamic configuration

Edit the `dynamic/middlewares.yml` and add these lines

> [!NOTE]
> The `crowdsec` middleware defines various configuration settings for the CrowdSec bouncer. If you want to read up on them, please refer to the [official documentation](https://github.com/maxlerebourg/crowdsec-bouncer-traefik-plugin?tab=readme-ov-file#variables).

```yaml
http:
  middlewares:
    ...
    crowdsec:
      plugin:
        bouncer:
          enabled: true
          defaultDecisionSeconds: 60
          crowdsecMode: live
          crowdsecAppsecEnabled: false # <--- here you can enable appsec waf
          crowdsecAppsecHost: crowdsec:7422
          crowdsecAppsecFailureBlock: true
          crowdsecAppsecUnreachableBlock: true
          crowdsecLapiKey: FIXME-LAPI-KEY # <--- replace this
          crowdsecLapiHost: crowdsec:8080
          crowdsecLapiScheme: http
          crowdsecLapiTLSInsecureVerify: false
          forwardedHeadersTrustedIPs:
            # private class ranges
            - 10.0.0.0/8
            - 172.16.0.0/12
            - 192.168.0.0/16
          clientTrustedIPs:
            # private class ranges
            - 10.0.0.0/8
            - 172.16.0.0/12
            - 192.168.0.0/16
```

> [!IMPORTANT]
> Replace the `FIXME-LAPI-KEY` string with the actual Bouncer API Token generated above.

> [!TIP]
> As you can see, we always trust connections coming from the local LAN network. Those IP addresses or network ranges will not be blocked or banned by CrowdSec.
>
> If you have a configured a private VPN (like Netbird), then you could also add the vpn's IP CIDR range to `forwardedHeadersTrustedIPs` and `clientTrustedIPs`.


### 3. Add the Crowdsec middleware to your services
You may protect individual web services only (via labels) or everything in total (via static entrypoint config).

#### Individually per service via dynamic configuration
Simply add the `crowdsec@file` middleware to the service.

**Docker provider**: whoami example
```yaml
  whoami:
    image: traefik/whoami
    container_name: whoami-crowdsec-test
    command:
       - --name=whoami
    networks:
      - proxy
    labels:
      - traefik.enable=true
      - traefik.docker.network=proxy
      - traefik.http.routers.whoami.rule=Host(`whoami.example.com`)
      - traefik.http.routers.whoami.service=whoami
      - traefik.http.services.whoami.loadbalancer.server.port=80
      - traefik.http.routers.whoami.middlewares=crowdsec@file  # enable the crowdsec middleware

networks:
  proxy:
    external: true
```

**File provider**: dashboard example
```yaml
http:
  routers:
    api-http:
      rule: Host(`raspberrypi.local`) && (PathPrefix(`/api`) || PathPrefix(`/dashboard`))
      priority: 1
      entrypoints:
        - web
        - websecure
      service: api@internal
      middlewares:
        - authentication
        - crowdsec  # enable the crowdsec middleware
```

#### Generally via Entrypoint Middleware
To do so, open your static configuration file of Traefik (`static.yml`) and add the CrowdSec middleware at the entrypoint level.

```yaml
entryPoints:
  ...
  websecure:
    address: ":443"
    ...
    http:
      middlewares:
        - crowdsec@file  # enable the crowdsec middleware
```

### 4. Test
1. Restart the docker container

    ```bash
    docker compose up -d --force-recreate
    ```

2. Follow the official [detection checks](https://docs.crowdsec.net/u/getting_started/health_check/#-detection-checks) guide.

---
## DEPRECATED
### Install Traefik
1. Go to the Traefik [releases](https://github.com/containous/traefik/releases) page, find the latest `linux_arm64` release. Download and extract

    ```bash
    $ wget https://github.com/traefik/traefik/releases/download/${traefik_version}/traefik_${traefik_version}_linux_arm64.tar.gz
    $ tar -zxvf traefik_${traefik_version}_linux_arm64.tar.gz
    ```

2. Use help to check it works

    ```bash
    $ ./traefik --help
    ```

3. Make executable and move to `/usr/local/bin`

    ```bash
    $ sudo chmod +x traefik
    $ sudo cp traefik /usr/local/bin/
    $ sudo chown root:root /usr/local/bin/traefik
    $ sudo chmod 755 /usr/local/bin/traefik
    ```

4. Give the traefik binary the ability to bind to privileged ports (80, 443) as non-root
   
    ```bash
    $ sudo setcap 'cap_net_bind_service=+ep' /usr/local/bin/traefik
    ```

5. Setup traefik user and group and permissions

    ```bash
    $ sudo groupadd -g 321 traefik
    $ sudo useradd -g traefik --no-user-group --home-dir /var/www --no-create-home --shell /usr/sbin/nologin --system --uid 321 traefik
    $ sudo usermod -a -G traefik $USER
    ```

6. Create the configuration and logs folders, give them the right permissions

    ```bash
    # configuration folders
    $ sudo mkdir /etc/traefik
    $ sudo mkdir /etc/traefik/dynamic
    $ sudo mkdir /etc/traefik/acme
    $ sudo touch /etc/traefik/acme/acme.json
    $ sudo chown -R root:root /etc/traefik
    $ sudo chown -R traefik:traefik /etc/traefik/dynamic /etc/traefik/acme
    $ sudo chmod 600 /etc/traefik/acme/acme.json

    # logs files
    $ sudo mkdir /var/log/traefik
    $ sudo touch /var/log/traefik/traefik.log
    $ sudo touch /var/log/traefik/access.log
    $ sudo chown traefik:traefik  /var/log/traefik/ /var/log/traefik/access.log  /var/log/traefik/traefik.log
    ```

### Configure Traefik (static configuration)
We configure Traefik to [automatic renew](https://doc.traefik.io/traefik/https/acme/#automatic-renewals) Let's Encrypt ACME certificates, with a `duckdns` domain and a `DNS-01` challenge.

1. Create the file `/etc/traefik/traefik.yml` with the following content:
    
    <details>
    <summary>✨ Click to see the code</summary>

    ```yml
    entryPoints:
      web:
        address: ":80"
        http:
          redirections:
            entryPoint:
              to: "websecure"
              scheme: "https"
      websecure:
        address: ":443"
        http:
    certificatesResolvers:
      duckdnsResolver:
        # Enable ACME (Let's Encrypt): automatic SSL.
        acme:
          # Email address used for Let's Encrypt registration.
          email: "<YOUR_EMAIL>"

          # File or key used for certificates storage.
          # Recommended: give to the file permissions 600
          storage: "/etc/traefik/acme/acme.json"

          # The certificates' duration in hours.
          # It defaults to 2160 (90 days) to follow Let's Encrypt certificates' duration.
          # certificatesDuration: 2160

          # With duckdns, we use a DNS-01 ACME challenge
          # NB: don't forget to set your duckdns token in a DUCKDNS_TOKEN environment variable
          dnsChallenge:
            provider: "duckdns"
            # Wait x seconds before traefik checks the TXT record
            delayBeforeCheck: 20
    log:
      level: "INFO"
      filePath: "/var/log/traefik/traefik.log"
    accessLog:
      filePath: "/var/log/traefik/access.log"
      bufferingSize: 100
    api:
      # Set to true allows to access the api without HTTPS
      insecure: false
      # Enable the dashboard service
      dashboard: true
    providers:
      # The traefik dynamic configuration (Routers/Services/Middlewares) is configured with a file provider
      file:
        # all the yml files found into this folder will be used as dynamic configuration
        # so you can split your services configuration in multiple files, one for each service
        # for an example, see /etc/traefik/dynamic/dashboard.yml
        directory: "/etc/traefik/dynamic"
        watch: true
    ```

    ⚠️ Don't forget to edit the `<YOUR_EMAIL>` field
    
    💡 For the first times, you may want to set the log level to `DEBUG` to troubleshoot (eventual) errors
    
    </details>

2. Set file permissions

    ```bash
    $ sudo chown traefik:traefik /etc/traefik/traefik.yml
    $ sudo chmod 644 /etc/traefik/traefik.yml
    ```

### Configure Services (dynamic configuration)
We use the [file provider](https://doc.traefik.io/traefik/providers/file/) to manually set the dynamic configuration (Routers, Services and Middlewares) for each service we want to be served by the Traefik proxy.

The dynamic configuration will be stored in the `/etc/traefik/dynamic` folder, split in multiple files, one for each service we want to configure.

1. Create the file `/etc/traefik/dynamic/middlewares.yml` with the following content:

    ```yaml
    http:
      middlewares:
        redirect-to-https:
          redirectScheme:
            scheme: https
            permanent: true
        authentication:
          basicAuth:
            users:
              - "<YOUR_USER>:<YOUR_HASHED_PASSWORD>"
    ```

    💡 The `middlewares.yml` file defines your shared middlewares. By default, it defines two middlewares: `redirect-to-https` to redirect a `HTTP` route to the `HTTPS` one, and `authentication` to add a basic authentication to the route.

    ⚠️ The `users` field is an array of authorized users. Each user must be declared using the `name:hashed-password` format. See the [BasicAuth (https://doc.traefik.io/traefik/middlewares/http/basicauth/#configuration-examples) documentation. 
    
     To generate the `name:hashed-password` string you can use an online HTPasswd Generator, like [this](https://www.web2generators.com/apache-tools/htpasswd-generator).

2. Create the file `/etc/traefik/dynamic/dashboard.yml`, with the following content:

    ```yaml
    http:
      routers:
        api-http:
          rule: Host(`traefik.{{ env "DUCKDNS_DOMAIN"}}.duckdns.org`)
          entrypoints:
            - web
          service: api@internal
          middlewares:
            - redirect-to-https
        # Overrides the default 'api' router
        api:
          # The rule matches http://example.com/api/ or http://example.com/dashboard/
          # but does not match http://example.com/hello
          rule: Host(`traefik.{{ env "DUCKDNS_DOMAIN"}}.duckdns.org`)
          entrypoints:
            - websecure
            # - traefik  # uncomment to use the :8080 port
          service: api@internal
          middlewares:
            - authentication
          tls:
            certResolver: duckdnsResolver
            domains:
              - main: "{{ env "DUCKDNS_DOMAIN"}}.duckdns.org"
                sans:
                  - "*.{{ env "DUCKDNS_DOMAIN"}}.duckdns.org"
    ```

    > 💡 Using this configuration the dashboard will be available at the address
    >
    >> https://traefik.DUCKDNS_DOMAIN.duckdns.org/dashboard/
    >
    > ⚠️ Note the trailing `/`: without it you should receive a _404 Not found_ error

 3. Set file permissions
  
      ```bash
      $ sudo chown -R traefik:traefik /etc/traefik/dynamic
      $ sudo chmod -R 644 /etc/traefik/dynamic
      $ sudo chmod 755 /etc/traefik/dynamic
      ```

### Setup systemd service
1. Create the file `/etc/systemd/system/traefik.service` with the following content

    <details>
    <summary>✨ Click to see the code</summary>

    ```ini
    [Unit]
    Description=traefik proxy
    After=network-online.target
    Wants=network-online.target systemd-networkd-wait-online.service

    [Service]
    Restart=on-abnormal
    ; User and group the process will run as.
    User=traefik
    Group=traefik
    ; Set environment variables
    EnvironmentFile=/etc/traefik/traefik.conf
    PassEnvironment=DUCKDNS_DOMAIN DUCKDNS_TOKEN
    ; Always set "-root" to something safe in case it gets forgotten in the traefik file.
    ExecStart=/usr/local/bin/traefik --configfile=/etc/traefik/traefik.yml
    ; Limit the number of file descriptors; see `man systemd.exec` for more limit settings.
    LimitNOFILE=1048576
    ; Use private /tmp and /var/tmp, which are discarded after traefik stops.
    PrivateTmp=true
    ; Use a minimal /dev (May bring additional security if switched to 'true', but it may not work on Raspberry Pi's or other devices, so it has been disabled >PrivateDevices=false
    ; Hide /home, /root, and /run/user. Nobody will steal your SSH-keys.
    ProtectHome=true
    ; Make /usr, /boot, /etc and possibly some more folders read-only.
    ProtectSystem=full
    ; … except /etc/traefik/acme, because we want Letsencrypt-certificates there.
    ;   This merely retains r/w access rights, it does not add any new. Must still be writable on the host!
    ReadWriteDirectories=/etc/traefik/acme
    ; The following additional security directives only work with systemd v229 or later.
    ; They further restrict privileges that can be gained by traefik. Uncomment if you like.
    ; Note that you may have to add capabilities required by any plugins in use.
    CapabilityBoundingSet=CAP_NET_BIND_SERVICE
    AmbientCapabilities=CAP_NET_BIND_SERVICE
    NoNewPrivileges=true

    [Install]
    WantedBy=multi-user.target
    ```

    </details>
2. Create the file `/etc/traefik/traefik.conf` with the following content

    ```env
    DUCKDNS_DOMAIN=<YOUR_DUCKDNS_DOMAIN>
    DUCKDNS_TOKEN=<YOUR_DUCKDNS_TOKEN>
    ```

    ⚠️ Don't forget to edit the `<YOUR_DUCKDNS_DOMAIN>` and `<YOUR_DUCKDNS_TOKEN>` fields. No quotes needed!

3. Set file permissions

    ```bash
    $ sudo chown root:root /etc/systemd/system/traefik.service
    $ sudo chown traefik:traefik /etc/traefik/traefik.conf
    $ sudo chmod 644 /etc/systemd/system/traefik.service /etc/traefik/traefik.conf
    ```

4. Reload systemd and enable the service

    ```bash
    $ sudo systemctl daemon-reload
    $ sudo systemctl enable traefik.service
    $ sudo systemctl start traefik.service
    ```

5. Now Traefik should be up and you should reach the dashboard page at the address

    > https://traefik.DUCKDNS_DOMAIN.duckdns.org/dashboard/

    ⚠️ Note the trailing `/`: without it you should receive a _404 Not found_ error

    If not, check logs for any errors with `journalctl --boot -u traefik.service` or log files at `/var/log/traefik/`

### Configure log rotation
Traefik doesn't rotate log files by default, so we use `logrotate` to rotate the log files.

1. `logrotate` should already be installed on Raspberry OS, you can check this with the command

    ```bash
    $ logrotate -v
    ```

    If not, install it

    ```bash
    $ sudo apt install logrotate
    ```

2. Create the file `/etc/logrotate.d/traefik` (with `sudo`) and paste this content
   
    ```config
    /var/log/traefik/*.log {
      compress
      rotate 7
      daily
      missingok
      notifempty
      dateext
      postrotate
        systemctl kill --signal=USR1 traefik
      endscript
    }
    ```

    💡 This configuration will daily compress the logs files, keeping the last 7 days logs and deleting the oldest ones. See this [logrotate](https://guide.debianizzati.org/index.php/Logrotate:_configurare_la_rotazione_automatica_dei_log) tutorial, and the `man logrotate` command.


### Update Traefik
Update Traefik is simple as replace the binary file with the updated one

1. Stop the service

    ```bash
    $ sudo systemctl stop traefik.service
    ```

2. Follow the first 4 steps of the [install](#install-traefik) guide

### Annex: Add custom dynamic configuration
- Add new [Middlewares](https://doc.traefik.io/traefik/middlewares/overview/) 
  - To the `/etc/traefik/dynamic/middlewares.yml` file if they are global Middlewares (i.e. can be shared between multiple routers)
  - To the Service's dynamic configuration file (see next point) if they are local Middlewares (i.e. related only to a Service's router)

 - To add a new Service
    
    1. Create a new file `service_name.yml` in the `/etc/traefik/dynamic/` folder 
    2. Configure into this file the Service's [Router](https://doc.traefik.io/traefik/routing/routers/) and [Service](https://doc.traefik.io/traefik/routing/services/) (and, eventually, local Middlewares)
    
        Use the following template as reference

        <details>
        <summary>✨ Click to see the code</summary>

        ```yaml
        http:
          routers:
            # We split the http router (my-router-http) from the https router (my-router) to better handle the cases where we need a http connection
            # But in most cases, the http router doesn't need to be touched, since it simply redirects to the https router (where all the router configuration must be set). Just set its 'rule' and 'service' parameters.
            my-router-http:  # TODO: change the router name
              rule: Host(`new-service.{{ env "DUCKDNS_DOMAIN"}}.duckdns.org`)  # TODO: set the rule
              # OR rule: (Host(`{{ env "DUCKDNS_DOMAIN"}}.duckdns.org`) && PathPrefix(`/new-service`))
              entrypoints:
                - web
              middlewares:
                - redirect-to-https
              service: "my-service"  # TODO: set the service name

            my-router:  # TODO: change the router name
              rule: Host(`new-service.{{ env "DUCKDNS_DOMAIN"}}.duckdns.org`)  # TODO: set the rule
              # OR rule: (Host(`{{ env "DUCKDNS_DOMAIN"}}.duckdns.org`) && PathPrefix(`/new-service`))
              entrypoints:
                - websecure

              service: "my-service"  # TODO: set the service name

              # Middlewares to which the request will be forwarded when the route is activated
              # Optional
              middlewares:
                - "authentication"
                - "my-local-middleware"
              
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
            my-service:  # TODO: change the service name
              loadBalancer:
                servers:
                - url: "http://<private-ip-server-1>:<private-port-server-1>/"  # TODO: set the server url

          # Local middlewares (i.e. middlewares that will be used only by my-router)
          # Optional
          middlewares:
            my-local-middleware:
              addPrefix:
                prefix: "/foo"
        ```

        </details>

        💡 For an example, see the file `/etc/traefik/dynamic/dashboard.yml` 

    1. Set file permissions

        ```bash
        $ sudo chown traefik:traefik /etc/traefik/dynamic/service_name.yml
        $ sudo chmod 644 /etc/traefik/dynamic/service_name.yml
        ```

    2. Restart the Traefik service

### Annex: tips and tricks
- Redirect base or root path to a subpath

    ```yml
    middlewares:
      redirect-to-path:
        redirectRegex:
          regex: "^https://([^/]+)/?$"
          replacement: "https://${1}/path/"
    ```

    💡 Redirects `https://domain.example.com` to `https://domain.example.com/path/`
