## Overview
In case of factory reset, don't forget to backup this services. And then to restore them!

## Home
Don't forget to save user home directories

<details>
  <summary> Backrest configuration </summary>

  - Backup made each day at 01:00
  - Retention policy:
    - **Daily**: 3 - Keep a backup for the last 3 days that have a backup
    - **Weekly**: 2 - Keep a backup for the last 2 weeks (the last one of each week)
      
      **NB**: if one of them will coincide with a daily backup, only the daily will be kept

    - **Monthly**: 4 - Keep a backup for the last 4 months (the last one of each month)
      
      **NB**: if one of them will coincide with a daily or a weekly backup, only one will be kept

    - **Yearly**: 1 - Keep a backup for the last year (the last one of the year)

  ```json
  {
    "id": "Home",
    "repo": "Synlogy-NetBackup",
    "paths": [
      "/home/raspi/.backup",
      "/home/raspi/.bash_aliases",
      "/home/raspi/.config",
      "/home/raspi/.ssh",
      "/home/raspi/Apps/instaloader",
      "/home/raspi/Bookshelf",
      "/home/raspi/Desktop",
      "/home/raspi/Documenti",
      "/home/raspi/Immagini",
      "/home/raspi/Modelli",
      "/home/raspi/Musica",
      "/home/raspi/Pubblici",
      "/home/raspi/Scaricati",
      "/home/raspi/Video"
    ],
    "excludes": [],
    "iexcludes": [],
    "retention": {
      "policyTimeBucketed": {
        "yearly": 0,
        "monthly": 4,
        "weekly": 2,
        "daily": 3,
        "hourly": 0
      }
    },
    "schedule": {
      "cron": "0 3 * * *"
    }
  }
  ```
</details>

## Home Assistant 

<details>
  <summary> ⚠️ Deprecated since Home Assistant now have a backups settings page </summary>
  On Home Assistant, create an automation to backup your configuration. For example, this automation will make a backup each Monday at 3AM

  ```yml
  alias: ⚙️ [System] Backup each Monday
  description: Make a configuration backup each Monday at 3AM
  trigger:
    - platform: time
      at: "03:00:00"
  condition:
    - condition: time
      weekday:
        - mon
  action:
    - service: backup.create
      data: {}
  mode: single
  ```

</details>

Read the official [documentation](https://www.home-assistant.io/common-tasks/general/#backups).

The compressed backups will be stored in the `backups` directory under the `homeassistant` configuration folder.
So, you only have to backup this folder.

To restore a backup read the [documentation](https://www.home-assistant.io/common-tasks/general/#restoring-a-backup).

> [!CAUTION]
> Don't forget to save your backup encryption key!
> See how to save your [backup emergency kit](https://www.home-assistant.io/more-info/backup-emergency-kit/)

<details>
  <summary> Backrest configuration </summary>

  - Backup made each Monday at 09:30
  - Retention policy:
    - **Monthly**: 4 - Since the backup folder always contains oldest backups (as configurated in Home Assistant), we just keep a snapshot for the last 3 months (the last one of each month)

  ```json
  {
    "id": "Home-Assistant",
    "repo": "Synlogy-NetBackup",
    "paths": [
      "/home/raspi/dockers/homeassistant/hass/backups"
    ],
    "excludes": [],
    "iexcludes": [],
    "schedule": {
      "clock": "CLOCK_LOCAL",
      "cron": "30 9 * * 1"
    },
    "backup_flags": [],
    "retention": {
      "policyTimeBucketed": {
        "yearly": 0,
        "monthly": 3,
        "weekly": 0,
        "daily": 0,
        "hourly": 0,
        "keepLastN": 0
      }
    },
    "hooks": []
  }
  ```
</details>

## Docker
Backup the docker compose configuration under the `dockers` folder. Exclude the `immich-app`, `vaultwarden` and `homeassistant` folders, since we will backup separately.

<details>
  <summary> Backrest configuration </summary>

  - Backup made each Wednesday at 03:15
  - Retention policy:
    - **Daily**: 3 - Keep a backup of the last 3 days with a snapshot. Since the backups are one per week, it keep the backups of the last 3 weeks.
    - **Monthly**: 3 - Keep a backup for the last 4 months (the last one of each month)
    
  ```json
  {
    "id": "Dockers",
    "repo": "Synlogy-NetBackup",
    "paths": [
      "/home/raspi/dockers"
    ],
    "excludes": [
      "immich-app",
      "vaultwarden",
      "homeassistant"
    ],
    "iexcludes": [],
    "schedule": {
      "clock": "CLOCK_DEFAULT",
      "cron": "15 3 * * 3"
    },
    "backup_flags": [],
    "retention": {
      "policyTimeBucketed": {
        "yearly": 0,
        "monthly": 3,
        "weekly": 0,
        "daily": 3,
        "hourly": 0,
        "keepLastN": 0
      }
    },
    "hooks": []
  }
  ```
</details>

## Immich
> [!IMPORTANT]
> Immich now saves [Automatic Backups](https://docs.immich.app/administration/backup-and-restore/#restoring-a-database-backup) in `UPLOAD_LOCATION\backups`. 
> To restore a backup, follow the official [wiki](https://docs.immich.app/administration/backup-and-restore/#restoring-a-database-backup).
> 
> ⚠️ Use this guide only as last chance if Automatic Backups are missing or not working!

### Backup
Don't backup the `data` folder, because it cannot be read.

[This](https://github.com/vincios/rpi-setup/blob/main/General/Immich/backup.sh) script automatize the backup process..

You can just download the script, place it in the same folder where the Immich's `docker-compose.yml` file is located and run. It will create a `data-backups` folder containing the database dump. 

Optionally, you can customize the behavior setting some environment variables:

|        **Variable**       |                                     **Description**                                     | **Default Value** |                                              **Note**                                              |
|:-------------------------:|:---------------------------------------------------------------------------------------:|:-----------------:|:--------------------------------------------------------------------------------------------------:|
|     `IMMICH_ROOT`    | Path of the root Immich folder, where the `docker-compose.yml` resides        | `pwd` output      | Set this variable if the `backup.sh` script is not placed in the same directory of the data folder |
| `IMMICH_DATABASE_NAME` | Name of the Immich's Postgres container, as set in the `.env` file | immich           |               
| `IMMICH_POSTGRES_CONTAINER` | Name of the Immich's Postgres container, as set in the `docker-compose.yml` file | immich_postgres           |                                                                                                    |
| `IMMICH_POSTGRES_USER`                 | Name of the Immich's Postgres user, as set in the `.env` file           | postgres  | |


<details>
  <summary> Backrest configuration </summary>

  - Backup made every two days at 02:40
  - Retention policy:
    - **Daily**: 2 - Keep a backup of the last 2 days with a snapshot.
    - **Weekly**: 4 - Keep a backup for the last 4 weeks (the last one of each week)
    - **Monthly**: 3 - Keep a backup for the last 3 months (the last one of each month)

  - Hooks: the hook executes the postgres dump 

      - **Condition**: `CONDITION_SNAPSHOT_START`
      - **Error Behavior**: `ON_ERROR_FATAL` 

    ```sh
    #!/bin/bash

    PLAN_DIR="{{ index .Plan.Paths 0 }}"
    IMMICH_ROOT=${PLAN_DIR}
    source ${IMMICH_ROOT}/backup.sh
    ```


  ```json
  {
  "id": "Immich",
  "repo": "Synlogy-NetBackup",
  "paths": [
    "/home/raspi/dockers/immich-app",
    "/media/snas/Immich-Library/backups"
  ],
  "excludes": [
    "data"
  ],
  "retention": {
    "policyTimeBucketed": {
      "hourly": 0,
      "daily": 2,
      "weekly": 4,
      "monthly": 3,
      "yearly": 0,
      "keepLastN": 0
    }
  },
  "hooks": [
    {
      "conditions": [
        "CONDITION_SNAPSHOT_START"
      ],
      "onError": "ON_ERROR_FATAL",
      "actionCommand": {
        "command": "#!/bin/bash\n\nPLAN_DIR=\"{{ index .Plan.Paths 0 }}\"\nIMMICH_ROOT=${PLAN_DIR}\nsource ${IMMICH_ROOT}/backup.sh"
      }
    }
  ],
  "iexcludes": [],
  "backup_flags": [],
  "schedule": {
    "cron": "40 2 */2 * *",
    "clock": "CLOCK_LOCAL"
  },
  "skipIfUnchanged": false
}
```

</details>


### Restore
To restore, place the `data-backups` folder near the `docker-compose.yml` file and follow the official [wiki](https://docs.immich.app/administration/backup-and-restore/#restore-cli).


## Netbird
### Backup

[This](https://github.com/vincios/rpi-setup/blob/main/General/Netbird/backup.sh) script automatize the backup process..

You can just download the script, place it in the same folder where the Netbird's `docker-compose.yml` file is located and run. It will create a `backups` folder containing the database dump. 

Optionally, you can customize the behavior setting some environment variables:


|        **Variable**       |                                     **Description**                                     | **Default Value** |                                              **Note**                                              |
|:-------------------------:|:---------------------------------------------------------------------------------------:|:-----------------:|:--------------------------------------------------------------------------------------------------:|
|     `NETBIRD_ROOT`    | Path of the root Netbird folder, where the `docker-compose.yml` resides        | `pwd` output      | Set this variable if the `backup.sh` script is not placed in the same directory of the data folder |
| `NB_POSTGRES_CONTAINER` | Name of the Netbird's Postgres container, as set in the `docker-compose.yml` file | immich_postgres           |                                                                                                    |
| `NB_POSTGRES_USER`      | Name of the Netbird's Postgres user, as set in the `database.env` file           | postgres  | |
| `NETBIRD_API_TOKEN`     | Netbird API token.            | ""  | See below |


To retrieve the Netbird version, you must genereate a Netbird `Access Token`.
In the Netbird dashboard, go to `Team` → `Service User`. Create a Service User and, then, a new Access Token associated to the user.

Paste the Access token in the `backup.sh` script or in a `NETBIRD_API_TOKEN` environment variable.

<details>
  <summary> Backrest configuration </summary>

  - Backup at 03:30 AM, every 7 days in a month
  - Retention policy:
    - **Daily**: 1 - Keep a backup of the last 1 days with a snapshot.
    - **Weekly**: 2 - Keep a backup for the last 2 weeks (the last one of each week)
    - **Monthly**: 1 - Keep a backup for the last 1 month (the last one of each month)

  - Hooks: the hook executes the postgres dump 

      - **Condition**: `CONDITION_SNAPSHOT_START`
      - **Error Behavior**: `ON_ERROR_FATAL` 

    ```sh
    #!/bin/bash

    PLAN_DIR="{{ index .Plan.Paths 0 }}"
    NETBIRD_ROOT=${PLAN_DIR}
    source ${NETBIRD_ROOT}/backup.sh
    ```


  ```json
  {
  "id": "Netbird",
  "repo": "Synlogy-NetBackup",
  "paths": [
    "/home/raspi/dockers/netbird"
  ],
  "excludes": [],
  "retention": {
    "policyTimeBucketed": {
      "hourly": 0,
      "daily": 1,
      "weekly": 2,
      "monthly": 1,
      "yearly": 0,
      "keepLastN": 0
    }
  },
  "hooks": [
    {
      "conditions": [
        "CONDITION_SNAPSHOT_START"
      ],
      "onError": "ON_ERROR_FATAL",
      "actionCommand": {
        "command": "#!/bin/bash\n\nPLAN_DIR=\"{{ index .Plan.Paths 0 }}\"\nNETBIRD_ROOT=${PLAN_DIR}\nsource ${NETBIRD_ROOT}/backup.sh"
      }
    }
  ],
  "iexcludes": [],
  "backup_flags": [],
  "schedule": {
    "cron": "30 3 */7 * *",
    "clock": "CLOCK_LOCAL"
  },
  "skipIfUnchanged": false
  }
```
</details>


### Restore
To restore a backup:

```bash
docker compose pull             # Make sure that the netbird and postgres vesions match with your backup
docker compose create           # Create Docker containers for apps without running them
docker compose up -d database   # Start Postgres server
sleep 10                        # Wait for Postgres server to start up

# Check the database user if you deviated from the default
# Replace <DB_USERNAME> with the database username - usually postgres unless you have changed it.
gunzip --stdout "/path/to/backup/dump.sql.gz" \
| docker exec -i netbird-database psql -U <DB_DATABASE_NAME> --single-transaction --set ON_ERROR_STOP=on 

docker compose up -d            # Start remainder of Netbird apps
```

## Outline
### Backup

[This](https://github.com/vincios/rpi-setup/blob/main/General/Outline/backup.sh) script automatize the backup process..

You can just download the script, place it in the same folder where the Netbird's `docker-compose.yml` file is located and run. It will create a `backups` folder containing the database dump. 

Optionally, you can customize the behavior setting some environment variables:


|        **Variable**       |                                     **Description**                                     | **Default Value** |                                              **Note**                                              |
|:-------------------------:|:---------------------------------------------------------------------------------------:|:-----------------:|:--------------------------------------------------------------------------------------------------:|
|     `ROOT`    | Path of the root Outline folder, where the `docker-compose.yml` resides        | `pwd` output      | Set this variable if the `backup.sh` script is not placed in the same directory of the data folder |
| `POSTGRES_CONTAINER` | Name of the Outline's Postgres container, as set in the `docker-compose.yml` file | immich_postgres           |                                                                                                    |
| `POSTGRES_USER`      | Name of the Outline's Postgres user, as set in the `database.env` file           | postgres  | |
| `APP_CONTAINER`         | Name of the Outline Server container.            | outline_server  | See below |

> [!IMPORTANT]
> The script requires `jq`

<details>
  <summary> Backrest configuration </summary>

  - Backup at 03:25 AM, each day
  - Retention policy:
    - **Daily**: 1 - Keep a backup of the last 3 days with a snapshot.
    - **Weekly**: 2 - Keep a backup for the last 2 weeks (the last one of each week)
    - **Monthly**: 1 - Keep a backup for the last 1 month (the last one of each month)

  - Hooks: the hook executes the postgres dump 

      - **Condition**: `CONDITION_SNAPSHOT_START`
      - **Error Behavior**: `ON_ERROR_FATAL` 

    ```sh
    #!/bin/bash

    PLAN_DIR="{{ index .Plan.Paths 0 }}"
    NETBIRD_ROOT=${PLAN_DIR}
    source ${NETBIRD_ROOT}/backup.sh
    ```


  ```json
  {
  "id": "Outline",
  "repo": "Synlogy-NetBackup",
  "paths": [
    "/home/raspi/dockers/outline"
  ],
  "excludes": [],
  "retention": {
    "policyTimeBucketed": {
      "hourly": 0,
      "daily": 3,
      "weekly": 2,
      "monthly": 1,
      "yearly": 0,
      "keepLastN": 0
    }
  },
  "hooks": [
    {
      "conditions": [
        "CONDITION_SNAPSHOT_START"
      ],
      "onError": "ON_ERROR_FATAL",
      "actionCommand": {
        "command": "#!/bin/bash\n\nPLAN_DIR=\"{{ index .Plan.Paths 0 }}\"\nROOT=${PLAN_DIR}\nsource ${ROOT}/backup.sh"
      }
    }
  ],
  "iexcludes": [],
  "backup_flags": [],
  "schedule": {
    "cron": "25 3 * * *",
    "clock": "CLOCK_LOCAL"
  },
  "skipIfUnchanged": false
}
```
</details>


### Restore
To restore a backup:

```bash
docker compose pull             # Make sure that the netbird and postgres vesions match with your backup
docker compose create           # Create Docker containers for apps without running them
docker compose up -d postgres   # Start Postgres server
sleep 10                        # Wait for Postgres server to start up

# Check the database user if you deviated from the default
# Replace <DB_USERNAME> with the database username - usually postgres unless you have changed it.
gunzip --stdout "/path/to/backup/dump.sql.gz" \
| docker exec -i outline_postgres psql -U <DB_DATABASE_NAME> --single-transaction --set ON_ERROR_STOP=on 

docker compose up -d            # Start remainder of Outline apps
```

## Traefik
Save the traefik static/dynamic configuration. 

Don't backup the `acme` folder, because it cannot be read.

<details>
  <summary> Backrest configuration </summary>

  - Backup made two times per month, on 1st and 16th of the month, at 03:10
  - Retention policy:
    - **Count**: 5 - keep the last 5 snapshot
    
  ```json
  {
    "id": "Traefik",
    "repo": "Synlogy-NetBackup",
    "paths": [
      "/etc/traefik"
    ],
    "excludes": [
      "acme"
    ],
    "iexcludes": [],
    "schedule": {
      "clock": "CLOCK_DEFAULT",
      "cron": "10 3 1,16 * *"
    },
    "backup_flags": [],
    "hooks": [],
    "retention": {
      "policyKeepLastN": 5
    }
  }
  ```
</details>

## Vaultwarden
The official [documentation](https://github.com/dani-garcia/vaultwarden/wiki/Backing-up-your-vault) explain what and how to backup relevant data. The default data folder is `./vw-data`.

### Backup
Don't backup the `vw-data` folder directly, the backup could be invalid if the sqlite database is in use!

[This](https://github.com/vincios/rpi-setup/blob/main/General/VaultWarden/backup.sh) script automatize the backup process according the official documentation.

> [!IMPORTANT]
> This script needs `sqlite3`, so make sure you have it somewhere. You can set the path of the executable through the `SQLITE3` environment variable.

You can just download the script, place it in the same folder of where the `wv-data` folder is located and run. It will create a `vw-data-backup` folder next to the `vw-data` folder containing all the file and folder needed to backup. 

Optionally, you can customize the behavior setting some environment variables:

|        **Variable**       |                                     **Description**                                     | **Default Value** |                                              **Note**                                              |
|:-------------------------:|:---------------------------------------------------------------------------------------:|:-----------------:|:--------------------------------------------------------------------------------------------------:|
|     `VAULTWARDEN_ROOT`    | Path of the root Vaultwarden folder, where the `VAULTWARDEN_DATA_FOLDER` resides        | `pwd` output      | Set this variable if the `backup.sh` script is not placed in the same directory of the data folder |
| `VAULTWARDEN_DATA_FOLDER` | Name of the Vaultwarden data folder, as set in the Vaultwarden `DATA_LOCATION` variable | wv-data           |                                                                                                    |
| `SQLITE3`                 | Path of the `sqlite3` executable                                                        | /usr/bin/sqlite3  | No need to change if sqlite was installed through `apt`                                            |

> [!IMPORTANT]
> Don't forget to backup the `vw-data-backup` folder, possibly in multiple locations.



<details>
  <summary> Backrest configuration </summary>
  This configuration backups entire Vaultwarden folder, including the `docker-compose.yml` and the `.env` file.
 
  ⚠️ This configuration uses the [backup.sh](https://github.com/vincios/rpi-setup/blob/main/General/VaultWarden/backup.sh) script, it must be located into the Vaultwarden root folder.
  
  - Backup made every day, at 02:30 
  - Retention policy:
    - **Daily**: 7 - keep (the last one) backup of the last 7 days that have a backup
    - **Weekly**: 4 - keep (the last one) backup of the last 4 weeks that have a backup
    - **Monthly**: 3 - keep (the last one) backup of the last 3 months that have a backup

  - Hooks: the hook calls the `backup.sh` script placed into the defined Plan path

      - **Condition**: `CONDITION_SNAPSHOT_START`
      - **Error Behavior**: `ON_ERROR_FATAL` 

    ```sh
    #!/bin/bash
    PLAN_DIR="{{ index .Plan.Paths 0 }}"
    VAULTWARDEN_ROOT=${PLAN_DIR}

    source ${VAULTWARDEN_ROOT}/backup.sh
    ```
    
  **Full configuration**
  ```json
  {
    "id": "Vaultwarden-Synlogy",
    "repo": "Synlogy-NetBackup",
    "paths": [
      "/home/raspi/dockers/vaultwarden"
    ],
    "excludes": [
      "secrets",
      "vw-data"
    ],
    "iexcludes": [],
    "retention": {
      "policyTimeBucketed": {
        "yearly": 0,
        "monthly": 3,
        "weekly": 4,
        "daily": 7,
        "hourly": 0
      }
    },
    "hooks": [
      {
        "conditions": [
          "CONDITION_SNAPSHOT_START"
        ],
        "onError": "ON_ERROR_FATAL",
        "actionCommand": {
          "command": "#!/bin/bash\nPLAN_DIR=\"{{ index .Plan.Paths 0 }}\"\nVAULTWARDEN_ROOT=${PLAN_DIR}\nsource ${VAULTWARDEN_ROOT}/backup.sh"
        }
      }
    ],
    "schedule": {
      "cron": "30 2 * * *"
    }
  }
  ```

  ___

  **Extra**
  Due the cruciality of these data, other two Plans backups the data off-site (Dropbox and GDrive), each two days.

  The configuration is the same, but the fist backups in the odd days, the latter backups in the even days.

  - Backup made every 2 days, at 06:00
  - Retention policy:
    - **Count**: 3 - to keep the data usage low, only last 3 backups are kept
  - Hooks: same as above

  ```json
  {
    "id": "Vaultwarden-GDrive-Vinciosdev",
    "repo": "GDrive-Vinciosdev",
    "paths": [
      "/home/raspi/dockers/vaultwarden"
    ],
    "excludes": [
      "secrets",
      "vw-data"
    ],
    "iexcludes": [],
    "hooks": [
      {
        "conditions": [
          "CONDITION_SNAPSHOT_START"
        ],
        "onError": "ON_ERROR_FATAL",
        "actionCommand": {
          "command": "#!/bin/bash\nPLAN_DIR=\"{{ index .Plan.Paths 0 }}\"\nVAULTWARDEN_ROOT=${PLAN_DIR}\nsource ${VAULTWARDEN_ROOT}/backup.sh"
        }
      }
    ],
    "schedule": {
      "cron": "0 6 */2 * *"
    },
    "retention": {
      "policyKeepLastN": 3
    }
  }
  ```

  ```json
  {
    "id": "Vaultwarden-Dropbox",
    "repo": "Dropbox",
    "paths": [
      "/home/raspi/dockers/vaultwarden"
    ],
    "excludes": [
      "secrets",
      "vw-data"
    ],
    "iexcludes": [],
    "hooks": [
      {
        "conditions": [
          "CONDITION_SNAPSHOT_START"
        ],
        "onError": "ON_ERROR_FATAL",
        "actionCommand": {
          "command": "#!/bin/bash\nPLAN_DIR=\"{{ index .Plan.Paths 0 }}\"\nVAULTWARDEN_ROOT=${PLAN_DIR}\nsource ${VAULTWARDEN_ROOT}/backup.sh"
        }
      }
    ],
    "schedule": {
      "cron": "0 6 2-30/2 * *"
    },
    "retention": {
      "policyKeepLastN": 3
    }
  }
  ```
</details>

### Restore
After you have restored the `vw-data-backup` folder into the Vaultwarden root folder, follow these steps to restore the backup.

1. Stop Vaultwarden
2. Rename the `vw-data-backup` folder

    ```sh
    $ mv vw-data-backup/ vw-data
    ```

3. If necessary, recreate your Docker secrets

    ```sh
    $ mkdir secrets
    $ nano secrets/your_secret.txt
    ```

4. Change the `vw-data` owner to `root`

    ```sh
    $ sudo chown -R root:root vw-data/
    ```

5. Start Vaultwarden

6. If the Admin page is enabled, force the clients to refresh their data

    - `Users` > `Force clients to resync`

7. If you have fail2ban setup, restart it to reload the logs file

    ```
    $ sudo systemctl restart fail2ban.service
    ```

## Backup plan schedule recap
|            **Plan**           |            **Days**           | **Time** | **Cron Expression** |
|:-----------------------------:|:-----------------------------:|:--------:|:-------------------:|
| Vaultwarden-Synlogy           | every day                     | 02:30    | 30 2 * * *          |
| Immich                        | every 2 days                  | 02:40    | 40 2 * * */2        |
| Home                          | every day                     | 03:00    | 0 3 * * *           |
| Traefik                       | 1st and 16th day of the month | 03:10    | 10 3 1,16 * *       |
| Dockers                       | each Wednesday                | 03:15    | 15 3 * * 3          |
| Netbird                       | each Saturday                 | 03:15    | 15 3 * * 6          |
| Outline                       | each day                      | 03:25    | 25 3 * * *          |
| Vaultwarden-Dropbox           | every odd days                | 06:00    | 0 6 2-30/2 * *      |
| Vaultwarden-GDrive-Vinciosdev | every even days               | 06:00    | 0 6 */2 * *         |
| Home-Assistant                | every Monday                  | 09:30    | 30 9 * * 1          |


## Restic Hooks
This hooks sends some Telegram notification (via Shoutrrr).

### Repository Synlogy-NetBackup
- `CONDITION_SNAPSHOT_START`

    ```html
    🗄️ <b>Ho avviato il backup di <code>{{ .Plan.Id }}</code></b>.

    Ti avviso in caso di problemi.
    ```

- `CONDITION_SNAPSHOT_END`

    ```html
    {{ if .Error -}}
    🟥 <b>Si è verificato un problema mentre creavo lo snapshot per <code>{{ .Plan.Id }}</code></b>.

    Cerco di capirci qualcosa e ti aggiorno...
    {{ else -}}
    ✅ <b>Lo snapshot per <code>{{ .Plan.Id }}</code> è stato creato con successo!</b>
    {{ if .SnapshotStats -}}
    Ci sono voluti appena {{ .SnapshotStats.TotalDuration }} secondi 😎

    <b>Dati aggiunti</b>: {{ .FormatSizeBytes .SnapshotStats.DataAdded }}
    <b>File processati in totale</b>: {{ .SnapshotStats.TotalFilesProcessed }}
    <b>Bytes processati in totale</b>: {{ .FormatSizeBytes .SnapshotStats.TotalBytesProcessed }}
    {{ end }}
    {{ end }}
    ```

- `CONDITION_SNAPSHOT_ERROR`

    ```html
    🟥 <b>Si è verificato un problema nella creazione dello snapshot per <code>{{ .Plan.Id }}</code></b>.

    Dunque, durante la creazione dello snapshot si è verificato questo errore:

    <blockquote>{{ .Error }}</blockquote>

    Dovresti dargli un'occhiata.
    ```

- `CONDITION_SNAPSHOT_WARNING`

    ```html
    🟨 <b>Si è verificato un problema nella creazione dello snapshot per <code>{{ .Plan.Id }}</code></b>.

    Dunque, durante la creazione dello snapshot si è verificato questo errore:

    <blockquote>{{ .Error }}</blockquote>

    Non preoccuparti però, lo snapshot è stato creato lo stesso.
    ```

- `CONDITION_CHECK_START`

    ```html
    🩺 <b>Verifico lo stato del repository <code>{{ .Repo.Id }}</code></b>.
    Ti avviso in caso di problemi.
    ```

- `CONDITION_CHECK_ERROR`

    ```html
    🟥 🩺 <b>C'è un problema nel repository {{ .Repo.Id }}</b>

    {{ if .Error -}}
    <blockquote>{{ .Error }}</blockquote>
    {{end}}

    Dovresti dargli un'occhiata.
    ```

## [DEPRECATED] Backup utility
You can use this utility to schedule the backup of your Raspberry folders.

[RSYNC backup script](https://github.com/vincios/rsync_script)

Just clone the repository and follow the Readme to create the backup tasks.

### tasks.txt
This `tasks.txt` file is a good starting point to backup the services listed in this wiki.

⚠️ Make sure to adjust it with your paths!

```
# Backup Home Assistant
-> /home/homeassistant/.homeassistant/
@ /media/qnas/Vincenzo/Raspberry/Backups/homeassistant/
+backups/***
-*
<-

# Backup all the docker configurations
-> /home/raspi/dockers/
@ /media/qnas/Vincenzo/Raspberry/Backups/dockers/
<-

# Backup the rest of the raspi folder
-> /home/raspi/
@ /media/qnas/Vincenzo/Raspberry/Backups/raspi/
+Apps/
+Apps/instaloader/***
+.backup/***
+.bash_aliases
+Bookshelf/***
+Desktop/***
+Documenti/***
+Immagini/***
+Modelli/***
+Musica/***
+Pubblici/***
+Scaricati/***
+Video/***
-*
<-
```