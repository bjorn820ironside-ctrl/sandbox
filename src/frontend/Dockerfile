FROM node:22-bookworm@sha256:e273cf2a19c7334c03f52e2ca933ecdfc3fbfaad49db7b8bc8c3edd9ac34e9c7 AS builder

WORKDIR /build

COPY package.json package-lock.json ./
RUN npm ci --legacy-peer-deps

COPY . .

RUN NODE_OPTIONS=--openssl-legacy-provider npm run build

RUN mkdir -p /runtime/srv/frontend /runtime/etc/nginx/templates \
    && cp -r dist/. /runtime/srv/frontend/ \
    && cp default.conf.template /runtime/etc/nginx/templates/


FROM ghcr.io/nginx/nginx-unprivileged:stable-alpine-slim@sha256:bb9e3d088ffe714630d4b7bc8f76dd27dd905b24c4436819069555db5fd81e00

COPY --from=builder /runtime/ /

ENV FRONTEND_PORT=8888 \
    BACKEND_URL=http://backend:8081

EXPOSE 8888