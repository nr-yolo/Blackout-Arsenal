# -------- Stage 1: Build --------
FROM node:20-alpine AS builder

WORKDIR /app

RUN apk add --no-cache git

# Clone repo
RUN git clone https://github.com/The-Hacker-Recipes/The-Hacker-Recipes.git .

# Install dependencies
RUN npm install

# Build VitePress site (IMPORTANT: point to docs/)
RUN npx vitepress build docs

# -------- Stage 2: Serve --------
FROM nginx:alpine

RUN rm -rf /usr/share/nginx/html/*

# Copy built output
COPY --from=builder /app/docs/.vitepress/dist /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]