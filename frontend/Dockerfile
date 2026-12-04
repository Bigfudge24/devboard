# syntax=docker/dockerfile:1

# Build static assets with the DHI Node.js development image.
FROM dhi.io/node:22-alpine3.23-dev AS build
WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

# Serve only the generated static files from a minimal DHI NGINX runtime.
FROM dhi.io/nginx:1.30.8-alpine3.23
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist/ /usr/share/nginx/html/

EXPOSE 4173
