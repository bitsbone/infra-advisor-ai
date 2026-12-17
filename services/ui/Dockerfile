# Build stage
FROM node:20-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
ARG VITE_AGENT_API_URL=/api
ARG VITE_DD_RUM_APP_ID=""
ARG VITE_DD_RUM_CLIENT_TOKEN=""
ARG VITE_DD_RUM_SITE=us3.datadoghq.com
ARG VITE_DD_ENV=dev
ARG VITE_APP_VERSION=local
ENV VITE_AGENT_API_URL=$VITE_AGENT_API_URL
ENV VITE_DD_RUM_APP_ID=$VITE_DD_RUM_APP_ID
ENV VITE_DD_RUM_CLIENT_TOKEN=$VITE_DD_RUM_CLIENT_TOKEN
ENV VITE_DD_RUM_SITE=$VITE_DD_RUM_SITE
ENV VITE_DD_ENV=$VITE_DD_ENV
ENV VITE_APP_VERSION=$VITE_APP_VERSION
RUN npm run build

# Serve stage — NGINX
FROM nginx:1.30-alpine

# Pick up Alpine security fixes (busybox, expat, libxml2) newer than the base image.
RUN apk upgrade --no-cache

LABEL org.opencontainers.image.title="ui" \
      org.opencontainers.image.description="React UI for InfraAdvisor AI — conversation navigation, streaming responses, evidence cards, and browser observability, served by nginx." \
      org.opencontainers.image.source="https://github.com/bitsbone/infra-advisor-ai"

COPY --from=build /app/dist /usr/share/nginx/html
# Rendered by the nginx entrypoint (envsubst) into /etc/nginx/conf.d/default.conf at start.
# The same image serves prod and dev; only these runtime variables differ.
COPY nginx/default.conf.template /etc/nginx/templates/default.conf.template
ENV K8S_NAMESPACE=infra-advisor
ENV APP_ENV=prod
EXPOSE 80
