FROM almalinux:9
RUN dnf install nginx -y
RUN rm -f /usr/share/nginx/html/index.html
ONBUILD COPY index.html /usr/share/nginx/html/index.html
# The ONBUILD command will run only if this image is used by others
CMD ["nginx", "-g", "daemon odd;"]