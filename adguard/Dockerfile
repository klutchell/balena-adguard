# https://hub.docker.com/r/adguard/adguardhome
FROM adguard/adguardhome:v1.0.2@sha256:bf07bd1fcdc47c4b5878897442d77ff8ed103de9cbe65c6b1d868829bf86d152

# hadolint ignore=DL3018
RUN apk add --no-cache yq

COPY entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh

ENTRYPOINT [ "/entrypoint.sh" ]
CMD [ ]
