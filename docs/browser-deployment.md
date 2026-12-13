# Kimi Code in a Browser

Kimi Code already includes a browser UI. The browser UI is the web variant of the desktop renderer, and the Kimi server serves that UI together with its REST and WebSocket APIs. It is not a standalone static website: the UI needs a running Kimi server and its workspace/runtime.

## Build the browser UI

Requirements are the same as the repository: Node.js version from `.nvmrc` and pnpm 10.33.0.

From the repository root:

```sh
pnpm install --frozen-lockfile
pnpm --filter kimi-code-app run build:web
pnpm sync:web
pnpm --filter @moonshot-ai/kimi-code run build
```

The web renderer is written to `apps/desktop/web-dist/`. `pnpm sync:web` copies the generated assets to `apps/kimi-code/web-dist/`, which is the browser bundle served by the Kimi CLI server. The CLI package build validates that the copied `index.html` exists.

The production browser experience is served by the Kimi server:

```sh
kimi web
```

The server prints a browser URL containing the local bearer credential. Open that URL only in a trusted browser session and do not share it: anyone who obtains the credential may be able to access the server and its workspace.

## Private remote access

For access from another device, run the server on a private machine or private network and use a TLS-terminating reverse proxy or private access tunnel. The reverse proxy must preserve WebSocket upgrades and forward the original Host header. Configure the Kimi server's allowed-host list for the hostname used by the proxy.

Example server invocation for a private deployment:

```sh
kimi web --host 0.0.0.0 --port 58627 --no-open --allowed-host code.example.com
```

This example assumes that:
- `code.example.com` is protected by a TLS-enabled reverse proxy or private access gateway.
- The Kimi server port is not exposed directly to the public internet; firewall it so only the proxy can reach it.
- The bearer credential remains private. Do not enable `--dangerous-bypass-auth`.
- The Kimi server's home directory and project files live on persistent storage with restrictive permissions.
- The deployment is a dedicated, single-user runtime.

## Multi-user hosting is a separate architecture

Do not put multiple unrelated users on one shared Kimi server process or workspace. The server operates against a local home directory and workspace runtime; a static web build does not provide tenant isolation. A hosted multi-user service needs a separate isolated server/container or VM, home directory, credentials, workspace volume, resource limits, and lifecycle per user, plus an authenticated control plane. That orchestration layer is not supplied by the browser renderer build.

## Verification

The `Browser Web Build` GitHub Actions workflow builds both browser asset directories, runs the workspace typecheck, and exercises the web asset serving, authentication, security-header, and exposure-boundary tests. The `Security Checks` workflow runs a dependency audit and CodeQL analysis.
