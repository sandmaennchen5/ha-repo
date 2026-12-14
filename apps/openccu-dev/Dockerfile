ARG UPSTREAM_VERSION=3.89.14.20261214-eed68ba
FROM ghcr.io/openccu/openccu:3.89.14.20261214-eed68ba@sha256:719a01cd94f317dc37fccfa142c0d96162bade6eacdfe9980c72bcfe630866fb
RUN echo "e4aa50ade7dec5ea0c2678c33bd6b90157baec7086a3043df0914c8d9c4108c5  /bin/ha-proxy.js" | sha256sum -c -
COPY --chmod=755 rootfs/bin/ha-proxy.js /bin/ha-proxy.js
RUN echo "45296948ffe25454ee33ed7eadfe06e2dd53067cbedfe976a951f4f4c1b431a2  /bin/ha-proxy.js" | sha256sum -c -
LABEL org.opencontainers.image.source="https://github.com/sandmaennchen5/ha-repo"
