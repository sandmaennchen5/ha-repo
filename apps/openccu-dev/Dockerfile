ARG UPSTREAM_VERSION=3.89.16.20261227-b93a8ee
FROM ghcr.io/openccu/openccu:3.89.16.20261227-b93a8ee@sha256:61ad94048770df5ea224d57c5285e5dd87deb7ffc447ab7155bed03a914251ff
RUN echo "e4aa50ade7dec5ea0c2678c33bd6b90157baec7086a3043df0914c8d9c4108c5  /bin/ha-proxy.js" | sha256sum -c -
COPY --chmod=755 rootfs/bin/ha-proxy.js /bin/ha-proxy.js
RUN echo "45296948ffe25454ee33ed7eadfe06e2dd53067cbedfe976a951f4f4c1b431a2  /bin/ha-proxy.js" | sha256sum -c -
LABEL org.opencontainers.image.source="https://github.com/sandmaennchen5/ha-repo"
