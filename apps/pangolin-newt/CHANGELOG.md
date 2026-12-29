# Changelog


## [1.23.0] - 2026-12-28

### Upstream Release Notes

## Container Images
- GHCR: `ghcr.io/fosrl/newt@sha256:15e689ad40b9cfea2794430303805b6019ffe946e8be836945b5adb5082dbc56`
- Docker Hub: `docker.io/fosrl/newt@sha256:15e689ad40b9cfea2794430303805b6019ffe946e8be836945b5adb5082dbc56`
**Tag:** `1.23.0`


## What's Changed
- Fix reach IPv4 peers through NAT64 in SharedBind
- Fix crashing when invalid WireGuard keys are received
- Fix set the MTU on the Wintun adapter on Windows
- Improve skip installation when current Newt version is up to date
- Improve pick one address family for exit nodes by route
- Improve prefer native IPv6 over a CLAT and re-resolve exit nodes on demand

## New Contributors
* @TuncTaylan made their first contribution in https://github.com/fosrl/newt/pull/512
* @The-Peacemaker made their first contribution in https://github.com/fosrl/newt/pull/518

**Full Changelog**: https://github.com/fosrl/newt/compare/1.22.2...1.23.0

Weitere Informationen: https://github.com/fosrl/newt/releases/latest

---

## [1.22.2] - 2026-12-11

### Upstream Release Notes

## Container Images
- GHCR: `ghcr.io/fosrl/newt@sha256:811c1b8c383f344b60e9a264bcc4b087496de9b4a56637e7fc78e3b43c587f34`
- Docker Hub: `docker.io/fosrl/newt@sha256:811c1b8c383f344b60e9a264bcc4b087496de9b4a56637e7fc78e3b43c587f34`
**Tag:** `1.22.2`


## What's Changed
* Add blueprints let K8S services add index-free targets to a shared resource
* Add blueprints allow naming K8S Service targets
* Fix keep a K8S service's first target name when it adds a target


**Full Changelog**: https://github.com/fosrl/newt/compare/1.22.1...1.22.2

Weitere Informationen: https://github.com/fosrl/newt/releases/latest

---

## [1.22.1] - 2026-12-08

### Upstream Release Notes

## Container Images
- GHCR: `ghcr.io/fosrl/newt@sha256:477f1929fc9e2c7180e776d16b0c6b69a6603e5fadf07035ff09e9fa69680a06`
- Docker Hub: `docker.io/fosrl/newt@sha256:477f1929fc9e2c7180e776d16b0c6b69a6603e5fadf07035ff09e9fa69680a06`
**Tag:** `1.22.1`


## What's Changed
* Add support for env vars in all blueprints including annotations
* Add support for restricting k8s namespace with `KUBERNETES_NAMESPACE` and `--kubernetes-namespace`


**Full Changelog**: https://github.com/fosrl/newt/compare/1.22.0...1.22.1

Weitere Informationen: https://github.com/fosrl/newt/releases/latest

---

## [1.22.0] - 2026-12-07

### Upstream Release Notes

## Container Images
- GHCR: `ghcr.io/fosrl/newt@sha256:047ca00209592ea711a430c7858d8ef2164f3ccbb2edc8472e4a93abb0f188ca`
- Docker Hub: `docker.io/fosrl/newt@sha256:047ca00209592ea711a430c7858d8ef2164f3ccbb2edc8472e4a93abb0f188ca`
**Tag:** `1.22.0`


## What's Changed
* Add support for scraping blueprints out of K8S annotations
* Add support for CIDR alises
* Fix large Docker container lists not working in Pangolin UI
* Fix overlapping resource port restrictions by merging them
* Improve DNS looking on nodes for thousands of sites
* Improve use route socket instead of subprocess commands on MacOS

## New Contributors
* @jaydeep-pipaliya made their first contribution in https://github.com/fosrl/newt/pull/304
* @ccadruvi made their first contribution in https://github.com/fosrl/newt/pull/495

**Full Changelog**: https://github.com/fosrl/newt/compare/1.21.0...1.22.0

Weitere Informationen: https://github.com/fosrl/newt/releases/latest

---

## [1.21.0] - 2026-12-03

### Upstream Release Notes

## Container Images
- GHCR: `ghcr.io/fosrl/newt@sha256:f73152e6397df90f399878ed980405e4c4d22cb69d241cb5fb14f8a3b129c84f`
- Docker Hub: `docker.io/fosrl/newt@sha256:f73152e6397df90f399878ed980405e4c4d22cb69d241cb5fb14f8a3b129c84f`
**Tag:** `1.21.0`


## What's Changed
* Add support for CIDR aliases
* Add machine client id to headers for private HTTP resources
* Fix resync targets dropped before the tunnel is up when applying blueprints
* Bug fixes and improvements


## New Contributors
* @blakey108 made their first contribution in https://github.com/fosrl/newt/pull/487
* @itsjxck made their first contribution in https://github.com/fosrl/newt/pull/490
* @lafoush made their first contribution in https://github.com/fosrl/newt/pull/413

**Full Changelog**: https://github.com/fosrl/newt/compare/1.20.1...1.21.0

Weitere Informationen: https://github.com/fosrl/newt/releases/latest

---

## [1.20.1] - 2026-11-19

### Upstream Release Notes

## Container Images
- GHCR: `ghcr.io/fosrl/newt@sha256:03561e3f3d10b94ee7839318ae46e5acf8b4431550ea1d0e15666ab60caa2e43`
- Docker Hub: `docker.io/fosrl/newt@sha256:03561e3f3d10b94ee7839318ae46e5acf8b4431550ea1d0e15666ab60caa2e43`
**Tag:** `1.20.1`


## What's Changed
* Add `--local-endpoints` to list IPs for local connections to try
* Fix keep the physical socket receive routine alive after read errors top prevent disconnections on MacOS
* Fix ICMP echo replies for alias resources to come from the pinged address
* Fix turn off gVisor's RACK which stalls downloads after packet loss (enable again with --enable-tcp-rack)
* Fix telemetry not enableable on CLI

## New Contributors
* @Fxnarji made their first contribution in https://github.com/fosrl/newt/pull/478
* @dingyifei made their first contribution in https://github.com/fosrl/newt/pull/480
* @rskallies made their first contribution in https://github.com/fosrl/newt/pull/483
* @adios-404 made their first contribution in https://github.com/fosrl/newt/pull/476

**Full Changelog**: https://github.com/fosrl/newt/compare/1.20.0...1.20.1

Weitere Informationen: https://github.com/fosrl/newt/releases/latest

---

## [1.20.0] - 2026-11-03

### Upstream Release Notes

## Container Images
- GHCR: `ghcr.io/fosrl/newt@sha256:2170e673c4c72d905764fa22e83d0ae0aa3239fb1ab3b9fcaefb2b00fffb2d6e`
- Docker Hub: `docker.io/fosrl/newt@sha256:2170e673c4c72d905764fa22e83d0ae0aa3239fb1ab3b9fcaefb2b00fffb2d6e`
**Tag:** `1.20.0`


## What's Changed
* Support ssh logging
* Fix auto update on Windows


**Full Changelog**: https://github.com/fosrl/newt/compare/1.19.1...1.20.0

Weitere Informationen: https://github.com/fosrl/newt/releases/latest

---

## [1.19.0] - 2026-10-20

### Upstream Release Notes

## Container Images
- GHCR: `ghcr.io/fosrl/newt@sha256:0189c8287058b800cca825590e4c39946b3815344ca48678dd0b96616d639319`
- Docker Hub: `docker.io/fosrl/newt@sha256:0189c8287058b800cca825590e4c39946b3815344ca48678dd0b96616d639319`
**Tag:** `1.19.0`

## What's Changed
* Add support for client identities in private resource HTTP requests

**Full Changelog**: https://github.com/fosrl/newt/compare/v1.19.0...1.19.0

Weitere Informationen: https://github.com/fosrl/newt/releases/latest

---

## [1.18.1] - 2026-10-02

### Upstream Release Notes

## Container Images
- GHCR: `ghcr.io/fosrl/newt@sha256:7fed6605e0a104a337e1cb903bbb1225f80c7f6e5e56ff1eb1d70c57740d8e0f`
- Docker Hub: `docker.io/fosrl/newt@sha256:7fed6605e0a104a337e1cb903bbb1225f80c7f6e5e56ff1eb1d70c57740d8e0f`
**Tag:** `1.18.1`


## What's Changed
* Watch override routes and maintain them in the route table by @oschwartz10612 in https://github.com/fosrl/newt/pull/459
* Dependency updates

**Full Changelog**: https://github.com/fosrl/newt/compare/1.18.0...1.18.1

Weitere Informationen: https://github.com/fosrl/newt/releases/latest

---

## [1.18.0] - 2026-09-29

### Upstream Release Notes

## Container Images
- GHCR: `ghcr.io/fosrl/newt@sha256:07507a530f3f239bee4dc208aabdd25095df650f132e926245659e1a67aa5de9`
- Docker Hub: `docker.io/fosrl/newt@sha256:07507a530f3f239bee4dc208aabdd25095df650f132e926245659e1a67aa5de9`
**Tag:** `1.18.0`

## What's Changed
* Add exit node support

**Full Changelog**: https://github.com/fosrl/newt/compare/1.17.0...1.18.0

Weitere Informationen: https://github.com/fosrl/newt/releases/latest

---

## [1.17.0] - 2026-09-15

### Upstream Release Notes

## Container Images
- GHCR: `ghcr.io/fosrl/newt@sha256:3465d85200cceb0f46dad8e63a40b69ec043a81df66ed0c514714302e9b83dde`
- Docker Hub: `docker.io/fosrl/newt@sha256:3465d85200cceb0f46dad8e63a40b69ec043a81df66ed0c514714302e9b83dde`
**Tag:** `1.17.0`


## What's Changed
* Add support for local endpoint interface allowlist
* Add aliased SITE_ prefixed env vars
* Add support for importing into the CLI package for running there with `pangolin up site`
* Fix crashing with nil pointer checks
* Fix accept bare site addresses in client WireGuard config by @totalolage in https://github.com/fosrl/newt/pull/435
* Update dependencies

## New Contributors
* @totalolage made their first contribution in https://github.com/fosrl/newt/pull/435

**Full Changelog**: https://github.com/fosrl/newt/compare/1.16.0...1.17.0

Weitere Informationen: https://github.com/fosrl/newt/releases/latest

---

## [1.16.0.2] - 2026-08-27

### Manuelles Update

- App-Revision für einen vollständigen Neuaufbau um eins erhöht.

Weitere Informationen: https://github.com/fosrl/newt

---

## [1.16.0.1] - 2026-08-27

### Manuelles Update

- App-Revision für einen vollständigen Neuaufbau um eins erhöht.

Weitere Informationen: https://github.com/fosrl/newt

---

## [1.16.0] - 2026-08-19

### Upstream Release Notes

## Container Images
- GHCR: `ghcr.io/fosrl/newt@sha256:345fdeb369be6608d82c41d70637636c78b2c04a6112ff6ec20fc21c48afc899`
- Docker Hub: `docker.io/fosrl/newt@sha256:345fdeb369be6608d82c41d70637636c78b2c04a6112ff6ec20fc21c48afc899`
**Tag:** `1.16.0`


## What's Changed
* Add fallback self signed cert so not locked out of http resources
* fix: preserve the pending WireGuard registration chain by @Serph91P in https://github.com/fosrl/newt/pull/424
* fix: preserve pending registration chain
* Add support for exit node connections in Olm

## New Contributors
* @Serph91P made their first contribution in https://github.com/fosrl/newt/pull/424

**Full Changelog**: https://github.com/fosrl/newt/compare/1.15.0...1.16.0

Weitere Informationen: https://github.com/fosrl/newt/releases/latest

---

## [1.15.0.3] - 2026-08-27

- Healthcheck ohne TCP-Port; entfernt den HTTP-Healthserver und die socat-Abhängigkeit.
- Verhindert Health-Port-Konflikte im Host-Netzwerk, auch bei parallelen App-Instanzen.
- Bestehende Prozess-, Statusdatei- und Endpoint-Prüfungen bleiben erhalten.


## [1.15.0.2] - 2026-08-04

### Manuelles Update

- App-Revision für einen vollständigen Neuaufbau um eins erhöht.

Weitere Informationen: https://github.com/fosrl/newt

---

## [1.15.0.1] - 2026-07-31

### Manuelles Update

- App-Revision für einen vollständigen Neuaufbau um eins erhöht.

Weitere Informationen: https://github.com/fosrl/newt

---

## [1.15.0] - 2026-07-19

### Upstream Release Notes

## Container Images
- GHCR: `ghcr.io/fosrl/newt@sha256:d69d047c816ca7721eae90d5f3cd3be53b615b3d498678be21488d666538ee5c`
- Docker Hub: `docker.io/fosrl/newt@sha256:d69d047c816ca7721eae90d5f3cd3be53b615b3d498678be21488d666538ee5c`
**Tag:** `1.15.0`


## What's Changed
- Add PKGBUILD
- Scrape and send local endpoints to accept local network connections from clients
- Add option to add metric to routes to make local routes the default


**Full Changelog**: https://github.com/fosrl/newt/compare/1.14.0...1.15.0

Weitere Informationen: https://github.com/fosrl/newt/releases/latest

---

