ARG BUILD_FROM
FROM ${BUILD_FROM}

# Home Assistant passes the app version (config.yaml) in here
ARG BUILD_VERSION
# The tuner version to download from bobnode.com.au. Change this ONE line for every new tuner release.
ARG CARD_VERSION=2.3.0

# Tiny web server (busybox httpd) - the app is just a web page
RUN apk add --no-cache busybox-extras

COPY rootfs/www /www

# The tuner itself comes straight from bobnode.com.au (same file as the dashboard card).
# The ?v= changes with every tuner release, so Docker never reuses an old download.
ADD https://bobnode.com.au/downloads/ld2410-tuner-card.js?v=${CARD_VERSION} /www/ld2410-tuner-card.js

# Stamp the versions into the start page, so it always asks the browser for this exact tuner
RUN chmod 644 /www/ld2410-tuner-card.js \
 && sed -i "s/__CARD_VERSION__/${CARD_VERSION}/g; s/__APP_VERSION__/${BUILD_VERSION}/g" /www/index.html

CMD [ "busybox-extras", "httpd", "-f", "-v", "-p", "8099", "-h", "/www" ]
