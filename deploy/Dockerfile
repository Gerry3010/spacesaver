# Two-stage: build the bundle, then serve statically with nginx.
# Exact tag: Node >= 24.22.1 no longer trusts the emSign ECC Root CA - G3 (eMudhra, 2026-10).
# 24.22.3: Node security release November 2026 (SEC-34).
FROM node:24.22.3-alpine3.24 AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build:standalone

FROM nginx:alpine
COPY deploy/nginx-container.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/index.html /app/multi.html /app/styles.css /usr/share/nginx/html/
COPY --from=build /app/favicon.ico /app/site.webmanifest /usr/share/nginx/html/
COPY --from=build /app/icons /usr/share/nginx/html/icons/
COPY --from=build /app/dist/bundle.js /usr/share/nginx/html/dist/
COPY --from=build /app/dist/spacesaver.html /usr/share/nginx/html/dist/
