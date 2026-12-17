FROM nginxinc/nginx-unprivileged:alpine

# Temporarily switch to root to update system packages
USER root

# Upgrade installed Alpine packages to patched versions
RUN apk upgrade --no-cache

# Copy our application
COPY index.html /usr/share/nginx/html/index.html

# Switch back to the non-root Nginx user
USER 101
