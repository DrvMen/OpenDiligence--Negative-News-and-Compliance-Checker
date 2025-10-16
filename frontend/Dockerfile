# Build frontend with Vite, then serve via Nginx
FROM node:20-alpine AS build
WORKDIR /app
COPY frontend/package*.json ./
RUN npm ci || npm i
COPY frontend/ ./
RUN npm run build

FROM nginx:1.27-alpine
WORKDIR /usr/share/nginx/html
# Remove default static assets
RUN rm -rf ./*
COPY --from=build /app/dist/ ./
# Copy nginx config separately later via compose bind mount or image copy
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
