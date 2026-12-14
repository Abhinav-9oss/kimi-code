# Build the browser-enabled Kimi Code CLI server from the locked monorepo.
FROM node:24-bookworm-slim

ENV COREPACK_HOME=/opt/corepack \
    PATH=/opt/corepack:/usr/local/bin:$PATH \
    HOME=/data/home \
    KIMI_CODE_HOME=/data/.kimi-code

RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates git openssh-client bash curl tini python3 make g++ \
    && rm -rf /var/lib/apt/lists/* \
    && corepack enable \
    && corepack prepare pnpm@10.33.0 --activate

WORKDIR /app
COPY --chown=node:node . .

RUN mkdir -p /data/home /data/.kimi-code /workspace \
    && chown -R node:node /data /workspace

USER node
RUN pnpm install --frozen-lockfile \
    && pnpm --filter @moonshot-ai/kimi-code run build

WORKDIR /workspace
EXPOSE 58627

ENTRYPOINT ["/usr/bin/tini", "--"]
CMD ["node", "/app/apps/kimi-code/dist/main.mjs", "web", "--host", "0.0.0.0", "--port", "58627", "--no-open"]
