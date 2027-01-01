# Development image: docker-compose.yml mounts the source at /app.
FROM node:22-slim
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
