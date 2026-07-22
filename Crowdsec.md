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
1. Start with this [template](https://github.com/vincios/rpi-setup/tree/main/General/Crowdsec).

> [!TIP]
> Use this [script](basic-configuration#download-githubcom-repo-folder) to download the template.
>

> [!TIP]
> You can safely delete the `crowdsec/dummy` file.

2. Run the container

    ```bash
    docker compose up -d
    ```

#### 2. Configure Log Parsing
Open the `crowdsec/acquis.yaml` file and ensure that it reflects this content

```yaml
filenames:
 - /var/log/auth.log
 - /var/log/syslog
labels:
  type: syslog
---
poll_without_inotify: false
filenames:
  - /var/log/traefik/*.log
labels:
  type: traefik
---
listen_addr: 0.0.0.0:7422
appsec_config: crowdsecurity/appsec-default
name: myAppSecComponent
source: appsec
labels:
  type: appsec
```
> [!NOTE]
> CrowdSec files are typically access restricted (644) by the root user. So make sure to edit the file as root (sudo) or adjust the permissions accordingly with chmod/chown. 

Then restart the container

```bash
docker compose up -d --force-recreate
```

#### 3. Enroll Security Engine
> [!NOTE]
> This part is optional.

1. Go to [app.crowdsec.net](https://app.crowdsec.net/) and login/register
2. Click on the `+` → `Enroll a Sec.Engine` button in the top right corner and copy your enroll key
3. Run the enroll command

    ```bash
    docker exec crowdsec cscli console enroll YOUR-ENROLL-KEY
    ```

4. Go back to CrowdSec's web console and approve the new security engine added to your cloud account
5. Restart the container

### Useful commands
```bash
# List current decisions
docker compose exec crowdsec cscli decisions list

# Ban an IP for 1 hour (for testing)
docker compose exec crowdsec cscli decisions add --ip 1.2.3.4 --duration 1h --reason "manual test"

# Remove all decisions for an IP
docker compose exec crowdsec cscli decisions delete --ip 1.2.3.4
```