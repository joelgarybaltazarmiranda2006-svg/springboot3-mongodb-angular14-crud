FROM node:18-alpine
WORKDIR /app

RUN apk add --no-cache nginx && mkdir -p /run/nginx

COPY crud-application/package*.json ./
RUN npm install --legacy-peer-deps

COPY crud-application/ ./
RUN npx ng build --configuration production \
    && mkdir -p /usr/share/nginx/html \
    && cp -r dist/*/. /usr/share/nginx/html/

COPY nginx.conf /etc/nginx/http.d/default.conf

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]