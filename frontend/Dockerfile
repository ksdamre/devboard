# Stage 1 — build the app into static files
FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci --legacy-peer-deps
COPY . .
RUN npm run build \
  && mkdir -p /opt/vite \
  && npm install --prefix /opt/vite --no-save --omit=dev vite@8.4.6 \
  && npm cache clean --force

# Stage 2 — small image that only serves the build (no nginx, no npm)
FROM node:22-alpine
WORKDIR /app
RUN apk upgrade --no-cache \
  && rm -rf /usr/local/lib/node_modules/npm /usr/local/bin/npm /usr/local/bin/npx /usr/local/lib/node_modules/corepack /usr/local/bin/corepack /opt/yarn* \
  && chown node:node /app
COPY --from=build --chown=node:node /app/dist ./dist
COPY --from=build --chown=node:node /opt/vite/node_modules /opt/vite/node_modules
COPY --chown=node:node vite.preview.config.js ./vite.config.mjs
USER node
EXPOSE 4173
CMD ["node", "/opt/vite/node_modules/vite/bin/vite.js", "preview", "--host", "0.0.0.0", "--port", "4173", "--config", "./vite.config.mjs"]
