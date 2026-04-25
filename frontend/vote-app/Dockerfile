# Build stage
FROM node:20-alpine AS build

WORKDIR /app

RUN apk add --no-cache python3 py3-pip build-base

COPY package*.json ./

RUN npm install

COPY . .

RUN npm run build

# Runtime stage
FROM nginx:alpine

COPY --from=build /app/dist/vote-app /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]