# Appearance

The **Dark** switch at the top right of the app changes between the dark and the light theme.

The desktop takes the size of your browser window.

# Container Settings

Set these in the environment, or in a file named `.env` next to `docker-compose.yml`. Run `docker compose up -d` again to apply them.

| Variable | Default | Purpose |
|---|---|---|
| `VNC_PASSWORD` | none | Password for the desktop and the uploads (VNC uses the first 8 characters) |
| `SUDOSU_BIND` | `127.0.0.1` | Address to listen on; `0.0.0.0` opens it to the network |
| `SUDOSU_ALLOWED_HOSTS` | none | Extra host names accepted when no password is set, separated by commas |
| `VNC_GEOMETRY` | `1920x1080` | Initial desktop size |

For example, to let others on your network use it, put this in `.env`:

    SUDOSU_BIND=0.0.0.0
    VNC_PASSWORD=choose-one

Always set a password when you do this. The traffic is not encrypted, so put a TLS reverse proxy in front before using it over an untrusted network.
