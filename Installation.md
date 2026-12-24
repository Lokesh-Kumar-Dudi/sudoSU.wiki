# Installation

sudoSU runs in a container, so SeisUnix does not have to be installed on your computer. You need git and [Docker](https://docs.docker.com/get-docker/) with Compose.

1. Get the source code:

       git clone https://github.com/Lokesh-Kumar-Dudi/sudoSU.git
       cd sudoSU

2. Build and start it:

       docker compose up --build

3. Open <http://localhost:6080> in your browser.

The first build downloads and compiles SeisUnix, which takes a while. If the download is interrupted, run the command again; finished steps are not repeated.

## Updating

    git pull
    docker compose up --build

Your files in `./data` and `./projects` are kept.

## Coming from an older version

`install.sh` and the `~/bin/sudoSU` command no longer exist. To keep using your old projects, copy their folders into `./projects`.
