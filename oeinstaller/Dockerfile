FROM ubuntu:22.04

ARG oe_version_base=13.1
ARG DOCKER_TAG=13.1.0

COPY ./binaries/oe/${oe_version_base}/PROGRESS_OE_${DOCKER_TAG}_LNX_64.tar.gz /binaries/oe/PROGRESS_OE.tar.gz
COPY ./oeinstaller/start.sh /install/start.sh
CMD [ "/install/start.sh" ]

