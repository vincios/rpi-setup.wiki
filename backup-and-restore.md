## Overview
In case of factory reset, don't forget to backup this services. And then to restore them!

## Home
Don't forget to save user home directories

<details>
  <summary> Backrest configuration </summary>

  - Backup made each day at 01:00
  - Retention policy:
    - **Daily**: 5 - Keep a backup for the last 5 days that have a backup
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
        "daily": 7,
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

The compressed backups will be stored in the directory

```
/home/homeassistant/.homeassistant/backups
```

So, you only have to backup this folder.

To restore, Home Assistant core doesn't have a restore utility, so you have to manually extract the backup tar and replace the file inside the `.homeassistant` folder.


<details>
  <summary> Backrest configuration </summary>

  - Backup made each Monday at 03:30
  - Retention policy:
    - **Monthly**: 4 - Since the backup folder always contains all the oldest backups (except if manually removed), we just keep a snapshot for the last 4 months (the last one of each month)

  ```json
  {
    "id": "Home-Assistant",
    "repo": "Synlogy-NetBackup",
    "paths": [
      "/home/homeassistant/.homeassistant/backups"
    ],
    "excludes": [],
    "iexcludes": [],
    "retention": {
      "policyTimeBucketed": {
        "yearly": 0,
        "monthly": 4,
        "weekly": 0,
        "daily": 0,
        "hourly": 0
      }
    },
    "schedule": {
      "cron": "20 3 * * 1"
    }
  }
  ```
</details>

## Docker
Backup the docker compose configuration under the `dockers` folder. Exclude the `immich-app` and `vaultwarden` folders, since we will backup separately.

<details>
  <summary> Backrest configuration </summary>

  - Backup made each Wednesday at 02:00
  - Retention policy:
    - **Daily**: 3 - Keep a backup of the last 3 days with a snapshot. Since the backups are one per week, it keep the backups of the last 3 weeks.
    - **Monthly**: 4 - Keep a backup for the last 4 months (the last one of each month)
    
  ```json
  {
    "id": "Dockers",
    "repo": "Synlogy-NetBackup",
    "paths": [
      "/home/raspi/dockers"
    ],
    "excludes": [
      "immich-app",
      "vaultwarden"
    ],
    "iexcludes": [],
    "retention": {
      "policyTimeBucketed": {
        "yearly": 0,
        "monthly": 4,
        "weekly": 0,
        "daily": 5,
        "hourly": 0
      }
    },
    "schedule": {
      "cron": "40 3 * * 3"
    }
  }
  ```
</details>

## Immich
To backup and restore the Immich database, follow the official [wiki](https://immich.app/docs/administration/backup-and-restore).

Don't backup the `data` folder, because it cannot be read.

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

    if [ ! -d $PLAN_DIR/data-backups ]; then
      mkdir $PLAN_DIR/data-backups 
    fi

    docker exec -t immich_postgres pg_dumpall --clean --if-exists --username=postgres > $PLAN_DIR/data-backups/immich-database.sql
    ```


  ```json
  {
    "id": "Immich",
      "repo": "Synlogy-NetBackup",
      "paths": [
        "/home/raspi/dockers/immich-app"
      ],
      "excludes": [
        "data"
      ],
      "iexcludes": [],
      "retention": {
        "policyTimeBucketed": {
          "yearly": 0,
          "monthly": 3,
          "weekly": 4,
          "daily": 2,
          "hourly": 0
        }
      },
      "hooks": [
        {
          "conditions": [
            "CONDITION_SNAPSHOT_START"
          ],
          "onError": "ON_ERROR_CANCEL",
          "actionCommand": {
            "command": "#!/bin/bash\nPLAN_DIR=\"{{ index .Plan.Paths 0 }}\"\n\nif [ ! -d $PLAN_DIR/data-backups ]; then\n  mkdir $PLAN_DIR/data-backups \nfi\n\ndocker exec -t immich_postgres pg_dumpall --clean --if-exists --username=postgres > $PLAN_DIR/data-backups/immich-database.sql"
          }
        }
      ],
      "schedule": {
        "cron": "40 2 * * */2"
  }
  }
  ```
</details>


## Traefik
Save the traefik static/dynamic configuration. 

Don't backup the `data` folder, because it cannot be read.

<details>
  <summary> Backrest configuration </summary>

  - Backup made two times per month, on 1st and 16th of the month, at 02:30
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
      "cron": "30 3 1,16 * *"
    },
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
| Home-Assistant                | every Monday                  | 03:20    | 20 3 * * 1          |
| Traefik                       | 1st and 16th day of the month | 03:30    | 30 3 1,16 * *       |
| Dockers                       | each Wednesday                | 03:40    | 40 3 * * 3          |
| Vaultwarden-Dropbox           | every odd days                | 06:00    | 0 6 2-30/2 * *      |
| Vaultwarden-GDrive-Vinciosdev | every even days               | 06:00    | 0 6 */2 * *         |
## BONUS: Complete backrest configuration
Copy this into `~/.config/backrest/config.json`

Don't forget to set your repository password!

<details>
<summary>Click to see</summary>
  
  ```json
  {
    "modno":  16,
    "version":  1,
    "host":  "raspberrypi",
    "repos":  [
      {
        "id":  "Synlogy-NetBackup",
        "uri":  "sftp://vincenzo@192.168.1.200:2222//NetBackup/raspberrypi",
        "password":  <REDACTED>,
        "prunePolicy":  {
          "maxFrequencyDays":  7,
          "maxUnusedPercent":  25
        }
      }
    ],
    "plans":  [
      {
        "id":  "Dockers",
        "repo":  "Synlogy-NetBackup",
        "paths":  [
          "/home/raspi/dockers"
        ],
        "excludes":  [
          "immich-app"
        ],
        "cron":  "0 2 * * 3",
        "retention":  {
          "policyTimeBucketed":  {
            "daily":  3,
            "monthly":  4
          }
        }
      },
      {
        "id":  "Home",
        "repo":  "Synlogy-NetBackup",
        "paths":  [
          "/home/raspi/.backup",
          "/home/raspi/.bash_aliases",
          "/home/raspi/.config",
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
        "cron":  "0 1 * * *",
        "retention":  {
          "policyTimeBucketed":  {
            "daily":  7,
            "weekly":  2,
            "monthly":  4
          }
        }
      },
      {
        "id":  "Home-Assistant",
        "repo":  "Synlogy-NetBackup",
        "paths":  [
          "/home/homeassistant/.homeassistant/backups"
        ],
        "cron":  "30 3 * * 1",
        "retention":  {
          "policyTimeBucketed":  {
            "monthly":  4
          }
        }
      },
      {
        "id":  "Immich",
        "repo":  "Synlogy-NetBackup",
        "paths":  [
          "/home/raspi/dockers/immich-app"
        ],
        "excludes":  [
          "data"
        ],
        "cron":  "0 2 * * */2",
        "retention":  {
          "policyTimeBucketed":  {
            "daily":  2,
            "weekly":  4,
            "monthly":  3
          }
        },
        "hooks":  [
          {
            "conditions":  [
              "CONDITION_SNAPSHOT_START"
            ],
            "onError":  "ON_ERROR_CANCEL",
            "actionCommand":  {
              "command":  "#!/bin/bash\nif [ ! -d /home/raspi/dockers/immich-app/data-backups ]; then\n  mkdir /home/raspi/dockers/immich-app/data-backups \nfi\n\ndocker exec -t immich_postgres pg_dumpall --clean --if-exists --username=postgres > /home/raspi/dockers/immich-app/data-backups/immich-database.sql"
            }
          }
        ]
      }
    ],
    "auth":  {
      "disabled":  true
    }
  }
  ```
</details>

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