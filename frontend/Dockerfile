

FROM nginx:alpine

# Copy frontend files, including images and assets
COPY . /usr/share/nginx/html/

# Install NGINX web server and reverse proxy configuration
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

