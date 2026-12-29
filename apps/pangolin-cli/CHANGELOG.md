# Changelog


## [0.25.0.1] - 2026-12-28

### Upstream Release Notes

## Container Images
- GHCR: `ghcr.io/fosrl/cli@sha256:8da0af310c59cae3d0d21fc2727e62c431ec30b75a0ae1ef68e7576fe587c562`
- Docker Hub: `docker.io/fosrl/pangolin-cli@sha256:8da0af310c59cae3d0d21fc2727e62c431ec30b75a0ae1ef68e7576fe587c562`
**Tag:** `0.25.0`


## What's Changed
- Add match domains input control to settings
- Add routing to different upstream DNS servers based on match domains
- Add AI app governance proxy
- Fix bind IPv4-only on Apple networks without IPv6
- Fix reach IPv4 servers through NAT64
- Fix handle invalid WireGuard keys without exiting
- Fix handle IPv6 literal exit node and site endpoints
- Fix pick exit node addresses again when the network changes
- Fix org switching sometimes not using new org settings
- Fix name the HTTP status when a reply isn't JSON
- Fix set the MTU on the Wintun adapter on Windows
- Improve skip installation when current Newt version is up to date
- Improve prefer native IPv6 over a CLAT and re-resolve exit nodes on demand

## New Contributors
* @SyedMoin-lab made their first contribution in https://github.com/fosrl/cli/pull/217

**Full Changelog**: https://github.com/fosrl/cli/compare/0.24.3...0.25.0

Weitere Informationen: https://github.com/fosrl/cli/releases/latest

---

## [0.24.3.1] - 2026-12-11

### Upstream Release Notes

## Container Images
- GHCR: `ghcr.io/fosrl/cli@sha256:6d3d7e3ad591c600f2542a48ca4b342efc89ea17aa10fdca8c594c6d80100beb`
- Docker Hub: `docker.io/fosrl/pangolin-cli@sha256:6d3d7e3ad591c600f2542a48ca4b342efc89ea17aa10fdca8c594c6d80100beb`
**Tag:** `0.24.3`


## What's Changed
* Add blueprints let K8S services add index-free targets to a shared resource
* Add blueprints allow naming K8S Service targets
* Fix keep a K8S service's first target name when it adds a target


**Full Changelog**: https://github.com/fosrl/cli/compare/0.24.2...0.24.3

Weitere Informationen: https://github.com/fosrl/cli/releases/latest

---

## [0.24.2.1] - 2026-12-10

### Upstream Release Notes

## Container Images
- GHCR: `ghcr.io/fosrl/cli@sha256:a29dd7fae520e1a4b1764de5570c9d9a26d492e9aa10c13cca05bab9a7248429`
- Docker Hub: `docker.io/fosrl/pangolin-cli@sha256:a29dd7fae520e1a4b1764de5570c9d9a26d492e9aa10c13cca05bab9a7248429`
**Tag:** `0.24.2`


## What's Changed
* Fix compress and size-limit UDP replies from the DNS proxy
* Fix answer DNS over TCP and stop dropping large upstream answers
* Fix bind local DNS queries with IP_UNICAST_IF on Linux
* Performance improvements


**Full Changelog**: https://github.com/fosrl/cli/compare/0.24.1...0.24.2

Weitere Informationen: https://github.com/fosrl/cli/releases/latest

---

## [0.24.1.1] - 2026-12-08

### Upstream Release Notes

## Container Images
- GHCR: `ghcr.io/fosrl/cli@sha256:bdfc554902dbe7bd8180f3b18852e6f820af9d2aa7ea839dbee9851361de9e1a`
- Docker Hub: `docker.io/fosrl/pangolin-cli@sha256:bdfc554902dbe7bd8180f3b18852e6f820af9d2aa7ea839dbee9851361de9e1a`
**Tag:** `0.24.1`


## What's Changed
* Add support for env vars in all blueprints including annotations
* Add support for restricting k8s namespace with `KUBERNETES_NAMESPACE` and `--kubernetes-namespace`


**Full Changelog**: https://github.com/fosrl/cli/compare/0.24.0...0.24.1

Weitere Informationen: https://github.com/fosrl/cli/releases/latest

---

## [0.24.0.1] - 2026-12-07

### Upstream Release Notes

## Container Images
- GHCR: `ghcr.io/fosrl/cli@sha256:1b3d9ba09bdf0e7583b3b4a016410a6d6e21fd8b576a8dba18fce946df130fbb`
- Docker Hub: `docker.io/fosrl/pangolin-cli@sha256:1b3d9ba09bdf0e7583b3b4a016410a6d6e21fd8b576a8dba18fce946df130fbb`
**Tag:** `0.24.0`


## What's Changed
* Add support for manual auth to use SSH hostname config
* Add support for restart and disconnect commands from the server
* Add support for DNS blocklists from the server
* Add support for local CA injection for placeholder page when DNS blocking
* Add logging for all DNS queries
* Add support for scraping blueprints out of K8S annotations
* Add support for CIDR alises
* Fix overlapping resource port restrictions by merging them
* Fix large Docker container lists not working in Pangolin UI
* Improve DNS looking on nodes for thousands of sites
* Improve use route socket instead of subprocess commands on MacOS
* Improve performance for thousands of concurrent site connections


## New Contributors
* @manuel-rw made their first contribution in https://github.com/fosrl/cli/pull/195

**Full Changelog**: https://github.com/fosrl/cli/compare/0.23.0...0.24.0

Weitere Informationen: https://github.com/fosrl/cli/releases/latest

---

## [0.23.0.1] - 2026-11-19

### Upstream Release Notes

## Container Images
- GHCR: `ghcr.io/fosrl/cli@sha256:43f786362db1cd4ad60fc46a48c4a62f9bd1f7cc9924902bddd207195f8ba18a`
- Docker Hub: `docker.io/fosrl/pangolin-cli@sha256:43f786362db1cd4ad60fc46a48c4a62f9bd1f7cc9924902bddd207195f8ba18a`
**Tag:** `0.23.0`


## What's Changed

- Add companion mode support for macOS

**Full Changelog**: https://github.com/fosrl/cli/compare/0.22.0...0.23.0

Weitere Informationen: https://github.com/fosrl/cli/releases/latest

---

## [0.21.0.1] - 2026-11-06

### Upstream Release Notes

## Container Images
- GHCR: `ghcr.io/fosrl/cli@sha256:b1042578bd0fafa6bd70070b515f9449b7c7caa21ebd52f6d8b6367fef096315`
- Docker Hub: `docker.io/fosrl/pangolin-cli@sha256:b1042578bd0fafa6bd70070b515f9449b7c7caa21ebd52f6d8b6367fef096315`
**Tag:** `0.21.0`


## What's Changed
* Linux GUI companion mode

Check out the new Linux GUI clients! https://pangolin.net/news/pangolin-for-linux

**Full Changelog**: https://github.com/fosrl/cli/compare/0.20.0...0.21.0

Weitere Informationen: https://github.com/fosrl/cli/releases/latest

---

## [0.20.0.1] - 2026-11-03

### Upstream Release Notes

## Container Images
- GHCR: `ghcr.io/fosrl/cli@sha256:b30c10882405eb39b4d3532302061d461228ad994034567b96d7668343bb2e5e`
- Docker Hub: `docker.io/fosrl/pangolin-cli@sha256:b30c10882405eb39b4d3532302061d461228ad994034567b96d7668343bb2e5e`
**Tag:** `0.20.0`


## What's Changed
* Add support for SSH logging on site
* Fix updating site
* Fix site auto update on Windows


**Full Changelog**: https://github.com/fosrl/cli/compare/0.19.1...0.20.0

Weitere Informationen: https://github.com/fosrl/cli/releases/latest

---

## [0.19.1.1] - 2026-10-27

### Upstream Release Notes

## Container Images
- GHCR: `ghcr.io/fosrl/cli@sha256:b411dce4457f952c343829e1071be5ea57634fda235973ead6ec1ba196ae426a`
- Docker Hub: `docker.io/fosrl/pangolin-cli@sha256:b411dce4457f952c343829e1071be5ea57634fda235973ead6ec1ba196ae426a`
**Tag:** `0.19.1`


## What's Changed
* Add select login org by id by @ZanzyTHEbar in https://github.com/fosrl/cli/pull/71
* Fix https://github.com/fosrl/newt/issues/471 crashes
* Dependency updates

## New Contributors
* @ZanzyTHEbar made their first contribution in https://github.com/fosrl/cli/pull/71
* @tursom made their first contribution in https://github.com/fosrl/cli/pull/167

**Full Changelog**: https://github.com/fosrl/cli/compare/0.19.0...0.19.1

Weitere Informationen: https://github.com/fosrl/cli/releases/latest

---

## [0.19.0.1] - 2026-10-20

### Upstream Release Notes

## Container Images
- GHCR: `ghcr.io/fosrl/cli@sha256:4ad90b27b7363def9b7f6f7c65ca78ad9357701aa8ecf687a41254553eeb1382`
- Docker Hub: `docker.io/fosrl/pangolin-cli@sha256:4ad90b27b7363def9b7f6f7c65ca78ad9357701aa8ecf687a41254553eeb1382`
**Tag:** `0.19.0`


## What's Changed
* Fall back to other socket path so commands work on Windows services
* Add support for client identities in private resource HTTP requests

## New Contributors
* @gauravch-code made their first contribution in https://github.com/fosrl/cli/pull/158

**Full Changelog**: https://github.com/fosrl/cli/compare/0.18.1...0.19.0

Weitere Informationen: https://github.com/fosrl/cli/releases/latest

---

## [0.18.1.4] - 2026-10-05

- Lokale Docker-Integration für Site- und Dual-Modus über `docker_api: true`.
- Standard-Socket für neue Installationen: `unix:///var/run/docker.sock`.
- Dokumentation und Übersetzungen für lokalen Socket und externe Socket-Proxys aktualisiert.

## [0.18.1.3] - 2026-10-05

- Dual-Modus für gleichzeitigen Machine Client und Site Connector.
- Zwei getrennte s6-Dienste mit unabhängigen Neustarts; Healthcheck prüft beide aktiven Prozesse.
- Unterschiedliche Standard-Interfaces und getrennte zusätzliche Argumente je Rolle.
- Optionale Client-Interface- und HTTP-API-Einstellungen.

## [0.18.1.2] - 2026-10-05

- Wählbarer Client- und Site-Modus mit SITE_ID und SITE_SECRET.
- Site-ENV-Optionen einschließlich Provisioning, Metriken, mTLS, Blueprints und nativen Interfaces.
- Persistente Site-Konfiguration unter /data und Zugriff auf das App-Konfigurationsverzeichnis.
- Bestehende Machine-Client-Konfigurationen bleiben kompatibel.


## [0.18.1.1] - 2026-10-01

### Upstream Release Notes

## Container Images
- GHCR: `ghcr.io/fosrl/cli@sha256:c64847e840302eab60cb3ec6fec0ee57e6a3534c23bff80621ad0c4b5e1dee27`
- Docker Hub: `docker.io/fosrl/pangolin-cli@sha256:c64847e840302eab60cb3ec6fec0ee57e6a3534c23bff80621ad0c4b5e1dee27`
**Tag:** `0.18.1`

## What's Changed

- Fix replace excluded routes if interface is removed
- Fix add exclude routes for websocket endpoint

**Full Changelog**: https://github.com/fosrl/cli/compare/0.18.0...0.18.1

Weitere Informationen: https://github.com/fosrl/cli/releases/latest

---

## [0.18.0.1] - 2026-09-29

### Upstream Release Notes

## Container Images
- GHCR: `ghcr.io/fosrl/cli@sha256:a3607f2aa23d830eef07f161cb342c3e2a442beda150c7bac013412f63e022ff`
- Docker Hub: `docker.io/fosrl/pangolin-cli@sha256:a3607f2aa23d830eef07f161cb342c3e2a442beda150c7bac013412f63e022ff`
**Tag:** `0.18.0`

## What's Changed
* Add support for exit nodes
* Add support for subnet routing
* Add ManagedBy build flag to disable auto-updates whne nessicary by @ToBinio in https://github.com/fosrl/cli/pull/117
* Add `--config-file` support to site service by @itsjxck in https://github.com/fosrl/cli/pull/149

## New Contributors
* @ToBinio made their first contribution in https://github.com/fosrl/cli/pull/117
* @itsjxck made their first contribution in https://github.com/fosrl/cli/pull/149

**Full Changelog**: https://github.com/fosrl/cli/compare/0.17.0...0.18.0

Weitere Informationen: https://github.com/fosrl/cli/releases/latest

---

## [0.17.0.1] - 2026-09-15

### Upstream Release Notes

## Container Images
- GHCR: `ghcr.io/fosrl/cli@sha256:cb9b46cb0e14966c50d49676e43b7206c77267fd0ec490a3d48b86faa419bc37`
- Docker Hub: `docker.io/fosrl/pangolin-cli@sha256:cb9b46cb0e14966c50d49676e43b7206c77267fd0ec490a3d48b86faa419bc37`
**Tag:** `0.17.0`

## What's Changed
* Add site support with `pangolin up site`
* Support machine client use on Windows
* Add service management support on Windows, Linux, MacOS for sites and clients `pangolin service install site/client`
* Improve login command when already logged in  
* Update dependencies

**Full Changelog**: https://github.com/fosrl/cli/compare/0.16.0...0.17.0

Weitere Informationen: https://github.com/fosrl/cli/releases/latest

---

## [0.16.0.3] - 2026-08-27

### Manuelles Update

- App-Revision für einen vollständigen Neuaufbau um eins erhöht.

Weitere Informationen: https://github.com/fosrl/cli

---

## [0.16.0.2] - 2026-08-27

### Manuelles Update

- App-Revision für einen vollständigen Neuaufbau um eins erhöht.

Weitere Informationen: https://github.com/fosrl/cli

---

## [0.16.0.1] - 2026-08-21

### Upstream Release Notes

## Container Images
- GHCR: `ghcr.io/fosrl/cli@sha256:a25a6d81b1f6c20f9f4c47fda4c82e61ec5a7cf72f6465174db552b0fe616434`
- Docker Hub: `docker.io/fosrl/pangolin-cli@sha256:a25a6d81b1f6c20f9f4c47fda4c82e61ec5a7cf72f6465174db552b0fe616434`
**Tag:** `0.16.0`


## What's Changed
* Add support for Pangolin (>= 1.22.0) AI Gateway private resources
* Add support for configuring common AI clients to connect to Pangolin AI Gateway resources

**Full Changelog**: https://github.com/fosrl/cli/compare/0.15.1...0.16.0

Weitere Informationen: https://github.com/fosrl/cli/releases/latest

---

## [0.15.1.2] - 2026-08-27

- Healthcheck ohne TCP-Port; entfernt den HTTP-Healthserver und die socat-Abhängigkeit.
- Verhindert Health-Port-Konflikte im Host-Netzwerk, auch bei parallelen App-Instanzen.
- Der Docker-Healthcheck prüft den App-Prozess direkt.


## [0.15.1.1] - 2026-08-03

### Upstream Release Notes

## Container Images
- GHCR: `ghcr.io/fosrl/cli@sha256:18575106ba5c2e705df293396d7edeca36fab39fa551fe4ccfb0977f644cc82a`
- Docker Hub: `docker.io/fosrl/pangolin-cli@sha256:18575106ba5c2e705df293396d7edeca36fab39fa551fe4ccfb0977f644cc82a`
**Tag:** `0.15.1`


## What's Changed
* Fix some websocket disconnections by adding deadlines to websocket
* Fix local to relay flapping if there is an overlapping CIDR route with a site local address
* Support -i in the native Pangolin ssh command


**Full Changelog**: https://github.com/fosrl/cli/compare/0.15.0...0.15.1

Weitere Informationen: https://github.com/fosrl/cli/releases/latest

---

## [0.15.0.1] - 2026-07-31

- `BUILD_FROM` wird zentral und architekturspezifisch aus `build.json` übernommen.
- Doppelpflege des Basisimages im Dockerfile entfernt.
- Erste Home-Assistant-App auf Basis der Pangolin CLI 0.15.0.
- Dauerhafter Machine-Client-Modus mit Pangolin-Endpunkt und Zugangsdaten.
