1. Start a [NAIM controller](https://github.com/Chainzano/naim-cli). The default Web UI configuration expects the controller on port `18080` of the Docker host. If the controller uses a different address, set `NAIM_CONTROLLER_UPSTREAM` to a URL the Web UI container can reach.
2. From the Web UI repository, build the image and start the container.

```bash
docker build --tag naim-web-ui:local .
docker compose up --detach
```

3. Open `http://localhost:18081` and sign in. Check that the plane or node list loads.
4. If the page opens but the lists do not load, check the controller address and read the container logs.

```bash
docker compose logs naim-web-ui
```

See the [Compose settings](https://github.com/Chainzano/naim-web-ui/blob/main/docker-compose.yml) for examples of a different listen address or an existing Docker network.
