ARG UPSTREAM_VERSION=3.89.16.20261224-49d16da
FROM ghcr.io/openccu/openccu:3.89.16.20261224-49d16da@sha256:55fe3cfc1ac468f6d669afd2471aa2c24e4ab0eae975e14a5dd72b5ab2b7efb4
RUN echo "e4aa50ade7dec5ea0c2678c33bd6b90157baec7086a3043df0914c8d9c4108c5  /bin/ha-proxy.js" | sha256sum -c -
COPY --chmod=755 rootfs/bin/ha-proxy.js /bin/ha-proxy.js
RUN echo "45296948ffe25454ee33ed7eadfe06e2dd53067cbedfe976a951f4f4c1b431a2  /bin/ha-proxy.js" | sha256sum -c -
LABEL org.opencontainers.image.source="https://github.com/sandmaennchen5/ha-repo"
