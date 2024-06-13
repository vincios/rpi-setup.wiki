## Install Immich
> [!WARNING]
> Immich requires [docker](#install-docker).

Follow the official [documentation](https://immich.app/docs/install/docker-compose).

See this `.env` example as reference:

<details>
  <summary>✨ Click to see the code</summary>

  ```ini
  # You can find documentation for all the supported env variables at https://immich.app/docs/install/environment-variables

  # The location where your uploaded files are stored
  UPLOAD_LOCATION=/media/snas/Immich-Library
  # The location where your database files are stored
  DB_DATA_LOCATION=./data/postgres

  # The Immich version to use. You can pin this to a specific version like "v1.71.0"
  IMMICH_VERSION=release

  # Connection secret for postgres. You should change it to a random password
  DB_PASSWORD=<redacted>

  # The values below this line do not need to be changed
  ###################################################################################
  DB_USERNAME=postgres
  DB_DATABASE_NAME=immich
  ```
</details>


## Outsource microservices and machine learning computation
Immich [uses](https://github.com/immich-app/immich/discussions/7925#discussioncomment-9280718) redis to issue jobs to the workers (microservices and machine learning), so you can setup multiple worker instances on different remote hosts and let the server outsource computation to them.

> [!IMPORTANT]
> Since the docker configuration must coincide between the server and microservices instances, you should fully configure your `docker-compose.yml`/`.env` files (including the definition of external library [volumes](https://immich.app/docs/features/libraries/#mount-docker-volumes)) on the host machine (server) and then clone them to the worker machine.

> [!IMPORTANT]
> The UPLOAD library and (eventually) external libraries must be accessible on both the server and the worker hosts, so make sure to share them from a common source (e.g. a NAS).

On the **server host**:

1. On the `docker-compose.yml` file, expose the ports on both the `database` and the `redis` services

    Take the default ports form the official [documentation](https://immich.app/docs/install/environment-variables#ports).

    Example:
    ```yml
    redis:
      # ...
      ports:
        - 6379:6379

    database:
      # ...
      ports:
        - 5432:5432
    ```

2. Run **all** the services

    ```bash
    $ docker compose up -d
    ```

3. Stop the `immich-machine-learning` and (optional) the `immich-microservices` services 

    ```bash
    $ docker compose down immich-microservices immich-machine-learning
    ```

> [!TIP]
> You can leave the `immich-microservices` service running if you want to make a computation cluster. Each instance will pick up some waiting jobs.
> 
> The same cannot be made for the `immich-machine-learning` because, on the frontend, you can set only one Machine Learning url. [But could be possible because, theoretically, also the ML Jobs queue is managed with redis, and the endpoint url is used only for the search - NEED TO INVESTIGATE THIS].

On the **worker host**:

4. Copy the `docker-compose.yml` and `.env` files from the server to the worker host

> [!TIP]
> If you can SSH your server, you can use [SCP](https://www.freecodecamp.org/news/scp-linux-command-example-how-to-ssh-file-transfer-from-remote-to-local/) to transfer files.

5. Remove `immich-server`, `redis`, and `database` services from `docker-compose.yml`

6. On the `docker-compose.yml` expose the port on the `immich-machine-learning` service

    Take the default port form the official [documentation](https://immich.app/docs/install/environment-variables#ports).

    Example:
    ```yml
    immich-machine-learning:
      # ...
      ports:
        - 3003:3003
    ```

7. (Optional) Enable hardware acceleration ([transcoding](https://immich.app/docs/features/hardware-transcoding)/[machine learning](https://immich.app/docs/features/ml-hardware-acceleration)).


8. On the `.env` file, add [`DB_HOSTNAME`](https://immich.app/docs/install/environment-variables#database) and [`REDIS_HOSTNAME`](https://immich.app/docs/install/environment-variables#redis) variables. Set them to the server's IP

    ```ini
    # Remote server configuration
    DB_HOSTNAME=192.168.1.X
    REDIS_HOSTNAME=192.168.1.X
    ```


9. **⚠️ Important!** Mount the UPLOAD LIBRARY and (eventually) EXTERNAL LIBRARIES ***exactly on the same paths*** as defined in the `volumes` section of the `docker-compose.yml` file

    - For example, if you have defined your volumes like this

        ```yml
        # UPLOAD_LOCATION=/media/nas/immich
        # LIBRARY_LOCATION=/media/nas/photo

        immich-microservices:
          # ...
          volumes:
            - ${UPLOAD_LOCATION}:/usr/src/app/upload
            - ${LIBRARY_LOCATION}:/mnt/media/library:ro
        ```

      Make sure that

        1. on the host, the UPLOAD library is correctly mounted into the `/media/nas/immich` folder and the external library is correctly mounted into the `/media/nas/photo` folder
        2. into the docker container, the libraries are correctly visible 

            i.e. connect to the docker container and check with `ls` that folder and files are correctly visible
            ```
            $ docker exec -it immich_microservices /bin/bash
            # ls /usr/src/app/upload
            # ls /mnt/media/library
            ```

10. Start `immich-microservices` and `immich-machine-learning` services

    ```bash
    $ docker compose up
    ```

> [!TIP]
> Run without `-d` so you can have some feedback from the logs

> [!NOTE]
> In some circumstances, the `immich_microservices` instance could several minutes to start, so **don't move to the next step** until you see the line
> ```
> LOG [ImmichMicroservice] Immich Microservices is listening on http://[::1]:3002
> ```

On the **frontend**:
> [!IMPORTANT]
> Note that also the frontend settings (**Administration** > **Settings** page) are sent to the microservices via redis when you click on a `Save` button. 
>
> So, before to change any settings make sure that microservices/machine learning services are running on the worker host.

11. Make sure that server settings are applied also to the worker's microservices
    1. Go to the **Administation** -> **Settings** page
    2. Export settings as JSON and re-import them
    3. Check on the worker's logs that settings was updated

12. Update the Machine Learning URL in Settings

Now you can start any Job / upload assets / import external libraries and the computation will be automatically picked up by the workers.

## Immich tools
### immich-go
[immich-go](https://github.com/simulot/immich-go/) is an alternative to the immich-CLI command.

To install/update simply download the latest release and extract.

```bash
$ wget https://github.com/simulot/immich-go/releases/latest/download/immich-go_Linux_arm64.tar.gz
$ tar -zxvf immich-go_Linux_arm64.tar.gz 
```

> [!TIP]
> On the first run the tool stores the Server URL and the API key into a configuration file (default `$HOME/.immich-go/immich-go.json` if not specified with the `-use-configuration` parameter). So, `-server` and `-key` can be omitted for the next runs.
