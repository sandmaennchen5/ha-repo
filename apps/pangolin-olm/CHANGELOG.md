# Changelog


## [1.12.0.1] - 2026-12-28

### Upstream Release Notes

## Container Images
- GHCR: `ghcr.io/fosrl/olm@sha256:2064ee52e326fec8122eea2928ee0b45911d5244ed2d4b112a9fb372489b8204`
- Docker Hub: `docker.io/fosrl/olm@sha256:2064ee52e326fec8122eea2928ee0b45911d5244ed2d4b112a9fb372489b8204`
**Tag:** `1.12.0`


## What's Changed
- Add user agent id to olm.go client.go
- Add match domains input control to settings
- Add routing to different upstream DNS servers based on match domains
- Add AI app governance proxy
- Fix bind IPv4-only on Apple networks without IPv6
- Fix reach IPv4 servers through NAT64
- Fix handle invalid WireGuard keys without exiting
- Fix handle IPv6 literal exit node and site endpoints
- Fix pick exit node addresses again when the network changes
- Fix org switching sometimes not using new org settings


## New Contributors
* @iconoclasthero made their first contribution in https://github.com/fosrl/olm/pull/228

**Full Changelog**: https://github.com/fosrl/olm/compare/1.11.2...1.12.0

Weitere Informationen: https://github.com/fosrl/olm/releases/latest

---

## [1.11.2.1] - 2026-12-10

### Upstream Release Notes

## Container Images
- GHCR: `ghcr.io/fosrl/olm@sha256:0aa4f4431da0364fc273a39c4b3e15cdb2386f68e60b62dc582d52da72767d97`
- Docker Hub: `docker.io/fosrl/olm@sha256:0aa4f4431da0364fc273a39c4b3e15cdb2386f68e60b62dc582d52da72767d97`
**Tag:** `1.11.2`

## What's Changed
* Fix compress and size-limit UDP replies from the DNS proxy
* Fix answer DNS over TCP and stop dropping large upstream answers
* Fix bind local DNS queries with IP_UNICAST_IF on Linux
* Performance improvements

## New Contributors
* @pcbeingused33 made their first contribution in https://github.com/fosrl/olm/pull/212

**Full Changelog**: https://github.com/fosrl/olm/compare/1.11.1...1.11.2

Weitere Informationen: https://github.com/fosrl/olm/releases/latest

---

## [1.11.0.1] - 2026-12-07

### Upstream Release Notes

## Container Images
- GHCR: `ghcr.io/fosrl/olm@sha256:44aa5d2b6cfa274acd467ec73c24b1dc72acd6dfb6fc5a667d550d0764a5523b`
- Docker Hub: `docker.io/fosrl/olm@sha256:44aa5d2b6cfa274acd467ec73c24b1dc72acd6dfb6fc5a667d550d0764a5523b`
**Tag:** `1.11.0`


## What's Changed
* Add support for restart and disconnect commands from the server
* Add support for DNS blocklists from the server
* Add support for local CA injection for placeholder page when DNS blocking
* Add logging for all DNS queries
* Add `--disable-jit` mode to turn off JIT 
* Support for thousands of concurrent site connections


**Full Changelog**: https://github.com/fosrl/olm/compare/1.10.2...1.11.0

Weitere Informationen: https://github.com/fosrl/olm/releases/latest

---

## [1.10.2.1] - 2026-11-19

### Upstream Release Notes

## Container Images
- GHCR: `ghcr.io/fosrl/olm@sha256:b843a86bd11c357fc0eb04daa907a48ffa7ab23b98d840f317b8fdb4f3b076f2`
- Docker Hub: `docker.io/fosrl/olm@sha256:b843a86bd11c357fc0eb04daa907a48ffa7ab23b98d840f317b8fdb4f3b076f2`
**Tag:** `1.10.2`


## What's Changed
* Fix move the peer to the local winner after a local fallback
* Fix separate the agent from the olm version


**Full Changelog**: https://github.com/fosrl/olm/compare/v1.10.2...1.10.2

Weitere Informationen: https://github.com/fosrl/olm/releases/latest

---

## [1.10.1.1] - 2026-10-02

### Upstream Release Notes

## Container Images
- GHCR: `ghcr.io/fosrl/olm@sha256:19943d7087262a0786f347bbefc0e9b4f01e857c198cd07de164fe83bc5e4d55`
- Docker Hub: `docker.io/fosrl/olm@sha256:19943d7087262a0786f347bbefc0e9b4f01e857c198cd07de164fe83bc5e4d55`
**Tag:** `1.10.1`

## What's Changed
* Fix sync routes on host with when interface changes
* Fix add exclude routes for websocket endpoint

**Full Changelog**: https://github.com/fosrl/olm/compare/1.10.0...1.10.1

Weitere Informationen: https://github.com/fosrl/olm/releases/latest

---

## [1.10.0.1] - 2026-09-29

### Upstream Release Notes

## Container Images
- GHCR: `ghcr.io/fosrl/olm@sha256:f537fffddc4aa5fe1a284fcc1d2881672bb44a5451eda1fc9f28ed0aa6070be4`
- Docker Hub: `docker.io/fosrl/olm@sha256:f537fffddc4aa5fe1a284fcc1d2881672bb44a5451eda1fc9f28ed0aa6070be4`
**Tag:** `1.10.0`


## What's Changed
* Add support for exit nodes
* Add support for subnet routing
* Improve batched relay,unrelay,local,unlocal messages


**Full Changelog**: https://github.com/fosrl/olm/compare/v1.9.1...1.10.0

Weitere Informationen: https://github.com/fosrl/olm/releases/latest

---

## [1.9.1.1] - 2026-09-01

### Upstream Release Notes

## Container Images
- GHCR: `ghcr.io/fosrl/olm@sha256:298062dacd9e27dd0283925efb52566e5f07eb4967f3581460c463c0910bebcb`
- Docker Hub: `docker.io/fosrl/olm@sha256:298062dacd9e27dd0283925efb52566e5f07eb4967f3581460c463c0910bebcb`
**Tag:** `1.9.1`


## What's Changed
* Fix normalize bare server IP before route setup by @totalolage in https://github.com/fosrl/olm/pull/140
* Fix separate out the dns handler so Swift does not double override
* Add immediate ping methods for websocket connection liveness checks
* Add connection management methods and tests for websocket client 

## New Contributors
* @totalolage made their first contribution in https://github.com/fosrl/olm/pull/140

**Full Changelog**: https://github.com/fosrl/olm/compare/1.9.0...1.9.1

Weitere Informationen: https://github.com/fosrl/olm/releases/latest

---

## [1.9.0.4] - 2026-08-27

### Manuelles Update

- App-Revision für einen vollständigen Neuaufbau um eins erhöht.

Weitere Informationen: https://github.com/fosrl/olm

---

## [1.9.0.3] - 2026-08-27

### Manuelles Update

- App-Revision für einen vollständigen Neuaufbau um eins erhöht.

Weitere Informationen: https://github.com/fosrl/olm

---

## [1.9.0.2] - 2026-08-27

### Manuelles Update

- App-Revision für einen vollständigen Neuaufbau um eins erhöht.

Weitere Informationen: https://github.com/fosrl/olm

---

## [1.9.0.1] - 2026-08-19

### Upstream Release Notes

## Container Images
- GHCR: `ghcr.io/fosrl/olm@sha256:9082c9cfccae6f977332ef996004e1b0f214de66292345e81fbf9d71f357427d`
- Docker Hub: `docker.io/fosrl/olm@sha256:9082c9cfccae6f977332ef996004e1b0f214de66292345e81fbf9d71f357427d`
**Tag:** `1.9.0`


## What's Changed
* Add exit node connections as a peer
* Add aliases pointing to exit node
* Fix attempt to reduce crashing on all platforms
* Fix create nm conf directory if missing by @Gurkinator1 in https://github.com/fosrl/olm/pull/137

## New Contributors
* @Gurkinator1 made their first contribution in https://github.com/fosrl/olm/pull/137

**Full Changelog**: https://github.com/fosrl/olm/compare/1.8.2...1.9.0

Weitere Informationen: https://github.com/fosrl/olm/releases/latest

---

## [1.8.2.2] - 2026-08-27

- Healthcheck ohne TCP-Port; entfernt den HTTP-Healthserver und die socat-Abhängigkeit.
- Verhindert Health-Port-Konflikte im Host-Netzwerk, auch bei parallelen App-Instanzen.
- Der Docker-Healthcheck prüft den App-Prozess direkt.


## [1.8.2.1] - 2026-08-03

### Upstream Release Notes

## Container Images
- GHCR: `ghcr.io/fosrl/olm@sha256:9a8486519830768cc365451cf2bf07d4717f9d9c85fd830f7a800d1f6ba417ef`
- Docker Hub: `docker.io/fosrl/olm@sha256:9a8486519830768cc365451cf2bf07d4717f9d9c85fd830f7a800d1f6ba417ef`
**Tag:** `1.8.2`


## What's Changed
* Fix some websocket disconnections by adding deadlines to websocket
* Fix local to relay flapping if there is an overlapping CIDR route with a site local address


**Full Changelog**: https://github.com/fosrl/olm/compare/1.8.1...1.8.2

Weitere Informationen: https://github.com/fosrl/olm/releases/latest

---

## [1.8.1.1] - 2026-07-31

- `BUILD_FROM` wird zentral und architekturspezifisch aus `build.json` übernommen.
- Doppelpflege des Basisimages im Dockerfile entfernt.
- Erste Home-Assistant-App auf Basis von Olm 1.8.1.
- Konfiguration für Pangolin-Zugang, WireGuard, DNS und Verbindungsoptionen ergänzt.
