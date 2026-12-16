# syntax=docker/dockerfile:1
# ClinicFlow UI — multi-stage build
#   stage 1 (build):   reproducible `npm ci` + `vite build`
#   stage 2 (runtime): static files served by Alpine's nginx, unprivileged
#                      (runs as uid 101, listens on 8080 — no root, no port < 1024)

FROM node:24-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --no-audit --no-fund
COPY index.html vite.config.js ./
COPY src ./src
RUN npm run build

# Alpine's own nginx package: it gets security fixes ahead of the nginx.org build that
# nginxinc/nginx-unprivileged ships (trivy flagged nginx 1.30.6 there).
FROM alpine:3.24 AS runtime
ARG GIT_SHA=dev
LABEL org.opencontainers.image.title="clinicflow-frontend" \
      org.opencontainers.image.description="ClinicFlow React UI served by nginx" \
      org.opencontainers.image.revision="${GIT_SHA}"
RUN apk upgrade --no-cache \
 && apk add --no-cache "nginx>=1.30.7-r0" \
 && rm -f /etc/nginx/http.d/*.conf
COPY nginx.main.conf /etc/nginx/nginx.conf
COPY nginx.conf /etc/nginx/http.d/default.conf
COPY --from=build --chown=101:101 /app/dist /usr/share/nginx/html
# Unprivileged: uid 101, port 8080, writes only to /tmp.
USER 101:101
EXPOSE 8080
HEALTHCHECK --interval=15s --timeout=3s --start-period=10s --retries=3 \
  CMD ["wget", "-q", "--spider", "http://127.0.0.1:8080/healthz"]
CMD ["nginx", "-e", "/dev/stderr", "-g", "daemon off;"]
