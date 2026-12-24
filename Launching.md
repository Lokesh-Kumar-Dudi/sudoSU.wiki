# Launching

Run these in the `sudoSU` folder:

| To | Command |
|---|---|
| Start in the background | `docker compose up -d` |
| Stop | `docker compose down` |
| See the messages | `docker compose logs` |

Then open <http://localhost:6080>. sudoSU starts by itself. If you close its window, open it again from the *Applications* menu of the desktop.

A container that is not stopped with `docker compose down` starts again together with Docker.

A native VNC client can connect to `localhost:5901` instead. The upload panel is only available in the browser.

## Problems

If something does not work, look at `docker compose logs` first. If you cannot resolve it, create an [issue](https://github.com/Lokesh-Kumar-Dudi/sudoSU/issues) and include the messages.
