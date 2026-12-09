FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Use the distribution's patched NGINX without version-pinned optional modules.
FROM alpine:3.24
RUN apk upgrade --no-cache \
    && apk add --no-cache 'nginx>=1.30.7-r0' \
    && mkdir -p /usr/share/nginx/html /etc/nginx/conf.d \
    && printf '%s\n' \
       'worker_processes auto;' \
       'pid /tmp/nginx.pid;' \
       'error_log /dev/stderr warn;' \
       'events { worker_connections 1024; }' \
       'http {' \
       '  include /etc/nginx/mime.types;' \
       '  default_type application/octet-stream;' \
       '  access_log /dev/stdout;' \
       '  client_body_temp_path /tmp/nginx-client;' \
       '  proxy_temp_path /tmp/nginx-proxy;' \
       '  fastcgi_temp_path /tmp/nginx-fastcgi;' \
       '  uwsgi_temp_path /tmp/nginx-uwsgi;' \
       '  scgi_temp_path /tmp/nginx-scgi;' \
       '  include /etc/nginx/conf.d/default.conf;' \
       '}' > /etc/nginx/gcs.conf
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist /usr/share/nginx/html
USER 101:101
EXPOSE 8080
ENTRYPOINT ["nginx", "-c", "/etc/nginx/gcs.conf", "-g", "daemon off;"]
