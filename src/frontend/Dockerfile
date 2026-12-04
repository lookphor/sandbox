FROM node:16.20.0-alpine3.18@sha256:296f32946d2fb5227e43fa51e608bbb11a208d648a833e9b264934fb0c7f404b AS base
WORKDIR /app

FROM base AS build
COPY package.json package-lock.json ./
RUN npm ci --no-audit --no-fund
COPY . .
RUN npm run build

FROM base AS runtime
RUN npm install --global --omit=dev --no-audit --no-fund http-server@14.1.1 \
    && npm cache clean --force
COPY --from=build /app/dist ./site
USER node
EXPOSE 8888
ENTRYPOINT ["sh", "-c", "exec http-server /app/site -p \"${PORT:-8888}\" --proxy \"${BACKEND_URL:-http://backend:8081}\""]
