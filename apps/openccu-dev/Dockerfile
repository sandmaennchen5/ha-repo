ARG UPSTREAM_VERSION=3.89.14.20261219-71dd709
FROM ghcr.io/openccu/openccu:3.89.14.20261219-71dd709@sha256:65ef33939cf52c8e3d09737ba986d66772d05b4ff30742769df0d9b19de1d403
RUN echo "e4aa50ade7dec5ea0c2678c33bd6b90157baec7086a3043df0914c8d9c4108c5  /bin/ha-proxy.js" | sha256sum -c -
COPY --chmod=755 rootfs/bin/ha-proxy.js /bin/ha-proxy.js
RUN echo "45296948ffe25454ee33ed7eadfe06e2dd53067cbedfe976a951f4f4c1b431a2  /bin/ha-proxy.js" | sha256sum -c -
LABEL org.opencontainers.image.source="https://github.com/sandmaennchen5/ha-repo"
