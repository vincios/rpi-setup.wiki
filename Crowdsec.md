## Overview
The CrowdSec Security Engine is an open-source, lightweight security engine that detects and blocks malicious actors. It analyzes logs and HTTP requests using behavior-based patterns called scenarios.

CrowdSec is modular: it provides behavior-based detection, including AppSec rules, and optional Remediation Components that enforce blocks.

### Glossary

Quick definitions of terms used throughout the documentation and in tools like cscli:

- **Collections**: bundles of parsers, scenarios, and other items installed together. See Collections and Hub management.
- **Scenarios**: behavior detections evaluated by the Log Processor. See Scenarios.
- **AppSec rules**: WAF rules evaluated by the AppSec component. See AppSec.
- **Alerts**: records created when a scenario/AppSec rule triggers; stored in the Local API. See cscli alerts.
- **Decisions**: remediation instructions (for example ban, sometimes other types depending on your setup) created by Local API profiles or manually via cscli; consumed by bouncers. See cscli decisions and Bouncers API.
- **Remediation Components (Bouncers)**: external components in charge of enforcing decisions.

For local decision-making, CrowdSec supports various Scenarios out-of-the-box. These are typically bundled in so-called Collections. By following this guide, you will end up implementing over 100 common scenarios for local decision-making. 

In this guide, we'll also set up a few additional steps that are necessary for integration with Traefik.

### Install
References:
- [Configuring CrowdSec with Traefik by LRVT](https://blog.lrvt.de/configuring-crowdsec-with-traefik/#introduction-to-crowdsec)

#### 1. Docker Compose
0. Start with this [template](https://github.com/vincios/rpi-setup/tree/main/General/Crowdsec).

> [!TIP]
> Use this [script](basic-configuration#download-githubcom-repo-folder) to download the template.
>

1.  Generate the database password
    1. Generate a random password, you can use any string
    2. Paste into the `secrets/pg_password.txt` file  

> [!IMPORTANT]
> Make sure that the  `secrets/pg_password.txt` doesn't end with a newline character. If you use `nano`, start it with the `-L` parameter.

2. Run the container for the first time, to generate the default files

    ```bash
    docker compose up -d
    # wait about 2 minutes
    ```

3. Stop when in the container's logs appear the line 

    ```
    level=info msg="Appsec listening on 0.0.0.0:7422" module=acquisition.appsec name=myAppSecComponent type=appsec
    ```

#### 2. Switch to postgres
Edit the `crowdsec/config.yaml` file, replace the `db_config` section with the snippet below

  ```yaml
  db_config:
    type: postgresql
    user: postgres
    password: <db_password>  # database password generated above
    db_name: crowdsec
    host: database
    port: 5432
    sslmode: disable
    decision_bulk_size: 2000
    flush:
      max_items: 5000
      max_age: 7d
  ```

> [!IMPORTANT]
> Don't forget to paste the database password generated above

Then, start the container

```bash
docker compose up -d
```

#### 3. Optional configuration
1. Enable exponential banning
    
    Open the `crowdsec/profiles.yaml` and uncomment the `duration_expr` line

2. [Add `crowdsec-blocklist-import` to import additional external blocklists](#crowdsec-blocklist-import)

#### 4. Enable the [firewall bouncer](https://docs.crowdsec.net/u/bouncers/firewall/)
1. Add Crowdsec repositories to your apt sources

    ```bash
    curl -s https://install.crowdsec.net | sudo sh
    ```

2. Install the nftables firewall bouncer

    ```bash
    sudo apt install crowdsec-firewall-bouncer-nftables
    ```

3. Register the `firewall-bouncer` bouncer

    ```bash
    docker exec crowdsec cscli bouncer add firewall-bouncer
    ```

    This prints a single API key. Copy it.

4. Edit the local `/etc/crowdsec/bouncers/crowdsec-firewall-bouncer.yaml` file and paste the bouncer API key 

    ```yaml
    ...
    api_url: http://127.0.0.1:8080/
    api_key: <API_KEY>
    ...
    ```

> [!TIP]
> Check the [Configuration Reference](https://docs.crowdsec.net/u/bouncers/firewall/#configuration-reference) to see all the available options

5. Restart the service

    ```bash
    sudo service crowdsec-firewall-bouncer restart
    ```

6. Confirm new bouncer 'firewall-bouncer' is active

    ```bash
    docker exec crowdsec cscli bouncer list
    ```

#### 5. Enroll Security Engine
> [!NOTE]
> This part is optional.

1. Go to [app.crowdsec.net](https://app.crowdsec.net/) and login/register
2. Click on the `+` → `Enroll a Sec.Engine` button in the top right corner and copy your enroll key
3. Run the enroll command

    ```bash
    docker exec crowdsec cscli console enroll --name [instance_name] YOUR-ENROLL-KEY
    ```

4. Go back to CrowdSec's web console and approve the new security engine added to your cloud account
5. Restart the container
    
    ```bash
    docker compose up crowdsec -d --force-recreate
    ```

#### 6. Test
Follow the official [detection checks](https://docs.crowdsec.net/u/getting_started/health_check/#-detection-checks) guide.

> [!NOTE]
> At this point you should only perform a SSH detection test


### crowdsec-blocklist-import
[crowdsec-blocklist-import](https://github.com/wolffcatskyy/crowdsec-blocklist-import) imports 28+ threat intelligence feeds into CrowdSec with automatic deduplication, normalization, and real-time sync.

See the official [quickstart](https://github.com/wolffcatskyy/crowdsec-blocklist-import#quickstart) for reference.

1. Create the credentials

    ```bash
    # Create machine credentials (for writing decisions)
    docker exec crowdsec cscli machines add blocklist-import --password 'SecurePassword123' -f /etc/crowdsec/blocklist-import-credentials.yaml

    # Create bouncer key (for reading existing decisions)
    docker exec crowdsec cscli bouncers add blocklist-import
    ```

    This prints a single API key. Copy it.

2. Add the **Preconfigured docker compose snippet** to the Crowdsec `docker-compose.yml`

    ```yaml
      # additional blocklist importer
      blocklist-import:
        image: ghcr.io/wolffcatskyy/crowdsec-blocklist-import:latest
        container_name: crowdsec-blocklist-import
        restart: no
        networks:
          crowdsec:
            ipv4_address: 172.28.0.20
        depends_on:
          - crowdsec
        environment:
          - CROWDSEC_LAPI_URL=http://crowdsec:8080
          - CROWDSEC_LAPI_KEY=YOUR_BOUNCER_KEY
          - CROWDSEC_MACHINE_ID=blocklist-import
          - CROWDSEC_MACHINE_PASSWORD=SecurePassword123
          - DECISION_DURATION=24h
          - INTERVAL=0          # Disable daemon mode
          - CROWDSEC_HEARTBEAT_INTERVAL=60
          - LOG_LEVEL=INFO
          - ALLOWLIST_GITHUB=true
          - CONSOLIDATE_ALERTS=true  # Prevents the 500 alerts/month quota limit
          - PRESET=server # or max for the full blocklist
        logging:
          driver: "local"
            options:
              max-size: "500m"
              max-file: "3"
    ```

> [!WARNING]
> **Change the `ipv4_address` according your Crowdsec docker compose configuration.**
>
> Setting a static ip prevents the spawn of stale Remediation Components each time the container ip change (e.g. when the container restarts).
> See this [issue](https://github.com/crowdsecurity/crowdsec/issues/3422).
> 
> If you have configured Crowdsec with the template above, your crowdsec network should be `172.28.0.0/24`
> and the snippet above should work as well.

> [!IMPORTANT]
> Replace the `YOUR_BOUNCER_KEY` and `SecurePassword123` strings with the actual keys generated above.

3. Start the first import 

   ```bash
   docker compose up blocklist-import --abort-on-container-exit
   ```

> [!NOTE]
> The first run could take up to 20 minutes. 
>
> When finished, a new alert with reason `external/blocklist (all sources)` should appear in the alerts list. 
> ```bash
> docker exec crowdsec cscli alerts list
> ```

4. Configure the systemd timer

   1. Create the `crowdsec-blocklist-import.service` and `crowdsec-blocklist-import.timer` files, with the following content:

       ⚠️ Edit the `ExecStart` line with the full path of the Crowdsec `docker-compose.yaml` file.

       ```ini
       # crowdsec-blocklist-import.service
       [Unit]
       Description="Run Crowdsec blocklist import"

       [Service]
       ExecStart=docker compose -f /path/to/crowdsec/compose.yml up blocklist-import --abort-on-container-exit
       ```

       ```ini
       # crowdsec-blocklist-import.timer
       [Unit]
       Description="Run crowdsec-blocklist-import.service every 2 hours"

       [Timer]
       OnCalendar=0/2:0:0
       Unit=crowdsec-blocklist-import.service

       [Install]
       WantedBy=multi-user.target
       ```
   
       This timer runs the blocklist every 2 hours, to edit change the `OnCalendar` configuration

   2. Install the files and enable the timer

       ```bash
       # install the unit files
       sudo install -m644 crowdsec-blocklist-import.service crowdsec-blocklist-import.timer /etc/systemd/system/

       # restart systemd
       sudo systemctl daemon-reload

       # enable the timer
       sudo systemctl enable crowdsec-blocklist-import.timer

       # check 
       systemctl list-timers  # check the crowdsec-blocklist-import.timer next schedule
       ```

### Useful commands
```bash
# Show metrics
docker exec crowdsec cscli metrics

# Show bouncer metrics
docker exec crowdsec cscli metrics show bouncers

# Inspect the container logs for alerts/decisions (run in the crowdsec docker folder)
docker logs -f | grep -i "performed\|ban on Ip" 

# List current decisions
docker exec crowdsec cscli decisions list

# Ban an IP for 1 hour (for testing)
docker exec crowdsec cscli decisions add --ip 1.2.3.4 --duration 1h --reason "manual test"

# Remove all decisions for an IP
docker exec crowdsec cscli decisions delete --ip 1.2.3.4
```