FROM fedora:45
RUN dnf install -y httpd && dnf clean all
COPY html/ /var/www/html/
EXPOSE 80
CMD ["httpd", "-D", "FOREGROUND"]