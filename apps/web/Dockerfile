FROM node:24-alpine AS build

ENV PNPM_HOME="/pnpm"
ENV PATH="$PNPM_HOME:$PATH"

RUN corepack enable \
    && corepack install --global pnpm@10.29.2

WORKDIR /app

COPY package.json pnpm-lock.yaml pnpm-workspace.yaml ./
COPY apps/web/package.json ./apps/web/package.json

RUN pnpm install --frozen-lockfile --filter @pos/web...

COPY apps/web ./apps/web

ARG VITE_URL=/api/v1
ENV VITE_URL=$VITE_URL

RUN pnpm --filter @pos/web build

# =========================
# Production Runtime
# =========================

FROM nginx:alpine AS runtime

ARG NGINX_CONFIG=nginx.conf

COPY apps/web/${NGINX_CONFIG} /etc/nginx/conf.d/default.conf

COPY --from=build /app/apps/web/dist /usr/share/nginx/html

EXPOSE 80