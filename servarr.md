## Overview
Servarr applications are designed to automatically grab, sort, organize, and monitor your Music, Movie, E-Book, or TV Show collections for Lidarr, Radarr, Readarr, Sonarr, and Whisparr; and to manage your indexers and keep them in sync with the aforementioned apps for Prowlarr.  Collectively they are referred to as "*Arr", "*Arrs", "Starr", or "Starrs". Also includes some utilities, like configarr.

### Sonarr
#### Install
Follow the [install](https://wiki.servarr.com/sonarr/installation/docker) and [quick start](https://wiki.servarr.com/sonarr/quick-start-guide) guide.

Follow the [trash paths guide](https://trash-guides.info/File-and-Folder-Structure/How-to-set-up/Docker/) see how to setup the docker volumes mount paths.

> [!IMPORTANT]
> If you use an external torrent client (like a NAS) you must define a [remote path mapping](https://trash-guides.info/Sonarr/Tips/Sonarr-remote-path-mapping/).
>
> Obiously, the torrent's download folder must be always mounted in the docker container, under the `/data` folder.

