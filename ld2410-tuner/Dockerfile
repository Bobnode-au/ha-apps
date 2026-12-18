ARG BUILD_FROM
FROM ${BUILD_FROM}

# Tiny web server (busybox httpd) - the app is just a web page
RUN apk add --no-cache busybox-extras

COPY rootfs/www /www

# The tuner itself comes straight from bobnode.com.au (same file as the dashboard card).
# The ?v= changes with every tuner release, so Docker never reuses an old download.
ADD https://bobnode.com.au/downloads/ld2410-tuner-card.js?v=2.1.0 /www/ld2410-tuner-card.js
RUN chmod 644 /www/ld2410-tuner-card.js

CMD [ "busybox-extras", "httpd", "-f", "-v", "-p", "8099", "-h", "/www" ]
