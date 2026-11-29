ARG UPSTREAM_VERSION=3.89.14.20261129-5d199a0
FROM ghcr.io/openccu/openccu:3.89.14.20261129-5d199a0@sha256:b2267374333951932ae9c8f476d8a683386c54cf734e80a8b0fd2dc0931b119a
RUN echo "e4aa50ade7dec5ea0c2678c33bd6b90157baec7086a3043df0914c8d9c4108c5  /bin/ha-proxy.js" | sha256sum -c -
COPY --chmod=755 rootfs/bin/ha-proxy.js /bin/ha-proxy.js
RUN echo "45296948ffe25454ee33ed7eadfe06e2dd53067cbedfe976a951f4f4c1b431a2  /bin/ha-proxy.js" | sha256sum -c -
LABEL org.opencontainers.image.source="https://github.com/sandmaennchen5/ha-repo"
