# The package script creates this Dockerfile's complete build context.
# Only amd64 is offered until the complete appliance has been validated on ARM.
FROM golang:1.27.4-alpine3.23 AS auth
RUN apk add --no-cache git make ca-certificates
WORKDIR /src/auth
RUN git clone --depth 1 --branch v2.199.0 https://github.com/supabase/auth.git . \
    && go get github.com/go-jose/go-jose/v4@v4.1.6 golang.org/x/net@v0.62.0 \
    && go mod tidy \
    && CGO_ENABLED=0 RELEASE_VERSION=v2.199.0 make build \
    && go version -m auth | grep -F 'v4.1.6' \
    && go version -m auth | grep -F 'v0.62.0'

FROM postgrest/postgrest:v12.2.8 AS rest

# Use the same Node.js and musl packages for building and running Storage.
FROM alpine:3.22 AS node_runtime
RUN apk upgrade --no-cache && apk add --no-cache 'nodejs~22' \
    && node --version | grep -E '^v22\.'

# Use upstream's supported Node 26 runtime and matching native dependencies.
FROM supabase/storage-api:v1.109.2 AS storage
FROM node_runtime AS frontend
RUN apk add --no-cache npm
WORKDIR /web
COPY web/ ./
# The app manifest can change independently of the exported npm lockfile.
# Reconcile only this isolated build context before the clean installation.
RUN npm install --package-lock-only --ignore-scripts --no-audit --no-fund \
    && npm ci --no-audit --no-fund && npm run build -- --base=./

FROM node_runtime
RUN apk add --no-cache postgresql15 postgresql15-contrib nginx python3 py3-psycopg2 libstdc++ libgcc libatomic ca-certificates \
    && mkdir -p /run/postgresql /opt/mybanksflow/migrations /web
COPY --from=auth /src/auth/auth /usr/local/bin/auth
COPY --from=auth /src/auth/migrations /opt/auth/migrations
COPY --from=rest /bin/postgrest /usr/local/bin/postgrest
COPY --from=storage /app /opt/storage
COPY --from=storage /usr/local/bin/node /usr/local/bin/storage-node
RUN /usr/local/bin/storage-node --version | grep -E '^v26\.' \
    && test -f /opt/storage/dist/start/server.js
COPY --from=frontend /web/dist /web
COPY rootfs/ /
ARG BUILD_VERSION=1.0.2
ARG BUILD_ARCH=amd64
RUN printf '%s' "$BUILD_VERSION" > /opt/mybanksflow/version
LABEL io.hass.type="addon" io.hass.version="${BUILD_VERSION}" io.hass.arch="${BUILD_ARCH}"
ENV PYTHONUNBUFFERED=1
ENV PATH="/usr/libexec/postgresql15:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
EXPOSE 8099
CMD ["python3", "/opt/mybanksflow/run.py"]