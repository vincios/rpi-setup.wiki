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


### Install

Just donwload this [template](https://github.com/vincios/rpi-setup/tree/main/General/Crowdsec) and run.

> [!TIP]
> Use this [script](basic-configuration#download-githubcom-repo-folder) to download the template.

```bash
# download the template
gh-download https://github.com/vincios/rpi-setup/tree/main/General/Crowdsec 

# create the crowdsec configuration folder
mkdir crowdsec

# run
docker compose up -d
```


### Useful commands
```bash
# List current decisions
docker compose exec crowdsec cscli decisions list

# Ban an IP for 1 hour (for testing)
docker compose exec crowdsec cscli decisions add --ip 1.2.3.4 --duration 1h --reason "manual test"

# Remove all decisions for an IP
docker compose exec crowdsec cscli decisions delete --ip 1.2.3.4
```