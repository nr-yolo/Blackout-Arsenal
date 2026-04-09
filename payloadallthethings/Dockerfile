# Stage 1: Build MkDocs site
FROM python:3.11-alpine AS builder

WORKDIR /app

# Install dependencies
RUN apk add --no-cache git

# Install MkDocs + theme
RUN pip install --no-cache-dir \
    mkdocs \
    mkdocs-material \
    mkdocs-rss-plugin \
    mkdocs-awesome-pages-plugin \
    mkdocs-minify-plugin \
    mkdocs-redirects \
    mkdocs-glightbox \
    pymdown-extensions \
    mkdocs-git-revision-date-localized-plugin

# Clone repo
RUN git clone https://github.com/swisskyrepo/PayloadsAllTheThings.git .

# 🔥 IMPORTANT: replicate GitHub Actions logic
RUN git submodule add https://github.com/swisskyrepo/PayloadsAllTheThings/ docs && \
    mv docs/.github/overrides .
    
# Build static site
RUN mkdocs build

# Stage 2: Serve with nginx
FROM nginx:alpine

# Copy built site
COPY --from=builder /app/site /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]