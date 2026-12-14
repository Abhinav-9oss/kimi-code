# Private Kimi Code browser deployment

This is a **single-user private deployment**, not a multi-tenant SaaS service. It runs one Kimi Code server in one container, persists its private data and workspace, and places Caddy in front for automatic HTTPS. Do not share one Kimi server or workspace between unrelated users.

## Requirements

- A Linux host with Docker Engine and the Docker Compose v2 plugin.
- A domain name whose DNS A/AAAA records point to that host.
- Inbound TCP ports 80 and 443 reachable from the internet so Caddy can issue and renew TLS certificates.
- Enough host memory and CPU for the coding agent and the projects it builds.

## Configure

From the repository root:

```sh
cp deploy/docker/.env.example deploy/docker/.env
```

Edit `deploy/docker/.env` and set `KIMI_ALLOWED_HOST` to the exact public hostname. Replace `KIMI_CODE_PASSWORD` with a long, unique password (for example, generate one with `openssl rand -base64 36`). Add only the model-provider credentials you need to that file. Keep the real file private; it is ignored by Git.

The Kimi service is not published to the host network. Only Caddy exposes ports 80/443. Caddy terminates HTTPS and forwards HTTP/WebSocket traffic over the private Compose network. The Kimi server's Host-header allowlist is set to the configured hostname. Bearer-token authentication remains enabled; do not add `--dangerous-bypass-auth`.

## Start and operate

```sh
docker compose --env-file deploy/docker/.env -f deploy/docker/compose.yaml up -d --build
docker compose --env-file deploy/docker/.env -f deploy/docker/compose.yaml logs -f kimi
```

Open `https://<KIMI_ALLOWED_HOST>`. The startup log prints browser URLs for the container's local/network interfaces; use the token value after `#token=` from one of those URLs and place it after `#token=` on the public HTTPS URL, for example `https://<KIMI_ALLOWED_HOST>/#token=<TOKEN>`. The configured `KIMI_CODE_PASSWORD` is an additional login credential. Treat both credentials as secrets: anyone who obtains access may reach the server and its workspace.

Stop without deleting data:

```sh
docker compose --env-file deploy/docker/.env -f deploy/docker/compose.yaml down
```

Persistent data lives in the `kimi_data` and `kimi_workspace` Docker volumes. Back up both volumes before upgrades or host migration. Caddy's certificate state is in `caddy_data`.

## Resource controls

Defaults are 4 GiB memory and 2 CPUs for the Kimi container. Override `KIMI_MEMORY_LIMIT` and `KIMI_CPU_LIMIT` in the Compose environment if the host requires different limits. Review capacity before increasing them.

## Security boundary and limitations

- This deployment is deliberately one user per Kimi server/container and workspace.
- Bearer-token authentication remains enabled, and a password is required through `KIMI_CODE_PASSWORD`. Do not disable authentication or reuse this password elsewhere.
- Do not expose port 58627 directly. Keep it reachable only from the private Compose network.
- Keep provider API keys in the untracked `.env` file or a host secret manager, never in the image or Git.
- The container runs as the unprivileged `node` user, drops Linux capabilities, uses a read-only root filesystem, and has process/resource limits.
- A container is not a complete hostile-code sandbox. Only use this with projects and commands you trust; for public multi-user hosting, add a separate authenticated control plane and a separately isolated runtime, data volume, credentials, and lifecycle for every tenant.
- This setup has not been deployed to a production host by this repository workflow. The CI image smoke test verifies the image and browser server startup, not your DNS, TLS issuance, host firewall, provider credentials, backups, or production availability.

## Build locally

```sh
docker build -f deploy/docker/Dockerfile -t kimi-code-web .
```
