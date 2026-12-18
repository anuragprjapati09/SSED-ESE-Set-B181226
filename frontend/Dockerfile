# Stage 1: Angular build
FROM node:20-alpine AS build

WORKDIR /app

# Copy package configuration
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy Angular source
COPY . .

# Production build
RUN npm run build

# Stage 2: Nginx runtime
FROM nginx:alpine

# Copy Angular production files
COPY --from=build /app/dist/food-ui/browser/ /usr/share/nginx/html/

# Configure Nginx
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]