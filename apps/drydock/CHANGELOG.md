# Changelog


## [1.9.0.1] - 2026-12-27

### Docker Hub

- Docker Hub image: `docker.io/codeswhat/drydock:1.9.0`
- Digest: `sha256:38cef392a9918257d5678eb5dcb79d78c71f19bd36f9dfde216ee2300ce6cccc`
- Aktualisiert auf Docker Hub: 2026-12-27

Weitere Informationen: https://docker.io/codeswhat/drydock

---

## [1.8.1.1] - 2026-12-14

### Docker Hub

- Docker Hub image: `docker.io/codeswhat/drydock:1.8.1`
- Digest: `sha256:a4f85f4aebc8c5bca92e03b2bad9317c8e5e88bead944b11d9c6920e8b97d552`
- Aktualisiert auf Docker Hub: 2026-12-14

Weitere Informationen: https://docker.io/codeswhat/drydock

---

## [1.8.0.1] - 2026-12-07

### Docker Hub

- Docker Hub image: `docker.io/codeswhat/drydock:1.8.0`
- Digest: `sha256:b9947eafc46a322a0c449d25d00cd21f5238c54ce6748184954f41e19e8ae8f8`
- Aktualisiert auf Docker Hub: 2026-12-07

Weitere Informationen: https://docker.io/codeswhat/drydock

---

## [1.7.1.1] - 2026-11-11

### Docker Hub

- Docker Hub image: `docker.io/codeswhat/drydock:1.7.1`
- Digest: `sha256:632cf3ca25c1606ac6248037672ad89ad6510640f259e8448fcc0aa460f69e15`
- Aktualisiert auf Docker Hub: 2026-11-11

Weitere Informationen: https://docker.io/codeswhat/drydock

---

## [1.8.0-rc.12] - 2026-11-02

### Manuelles Update

Manuell aktualisierte Version.

Weitere Informationen: https://docker.io/codeswhat/drydock

---

## [1.7.0.1] - 2026-10-19

### Docker Hub

- Docker Hub image: `docker.io/codeswhat/drydock:1.7.0`
- Digest: `sha256:c3646a3460a83c30f61e06945b1030c02e87f77526faa99d4b75f84d9364542d`
- Aktualisiert auf Docker Hub: 2026-10-19

Weitere Informationen: https://docker.io/codeswhat/drydock

---

## [1.6.1.1] - 2026-10-02

### Docker Hub

- Docker Hub image: `docker.io/codeswhat/drydock:1.6.1`
- Digest: `sha256:0c522e2a76cd46125478ac48f97ac4baba92b1f906f8dd91f8c9df8258bd1f8d`
- Aktualisiert auf Docker Hub: 2026-10-02

Weitere Informationen: https://docker.io/codeswhat/drydock

---

## [1.6.0.1] - 2026-08-12

### Docker Hub

- Docker Hub image: `docker.io/codeswhat/drydock:1.6.0`
- Digest: `sha256:43d4807aba1e39944275ed027d08f6ce670a07efa8916ba06a1d257a2bcbf786`
- Aktualisiert auf Docker Hub: 2026-08-12

Weitere Informationen: https://docker.io/codeswhat/drydock

---

## [1.7.0-rc.16] - 2026-09-16

### Manuelles Update

Manuell aktualisierte Version.

Weitere Informationen: https://docker.io/codeswhat/drydock

---

## 1.6.0.6

- Isolate server-side login sessions from the main Drydock database to prevent independent Loki stores overwriting each other.
- Persist session mutations before acknowledging login/logout, preserving valid remembered Ingress sessions across restarts.
- Existing lost sessions require one manual login after updating. Logout and session expiry still require authentication.


## [1.6.0.5] - 2026-08-27

### Manuelles Update

- Behebt die weiße Ingress-Seite durch angepasste Vue-Router-Basis, Assets und Live-Verbindungen.
- Wählbarer Speicherort in data/config/share mit nicht überschreibender Migration.
- Optionale, getrennte Ingress-Sitzungen pro HA-Benutzer; keine Passwortspeicherung.
- Basic-Auth-Hash und zusätzliche DD_-Einstellungen über die App-Konfiguration.
- Docker Hub image: `docker.io/codeswhat/drydock:1.6.0`
- Digest: `sha256:43d4807aba1e39944275ed027d08f6ce670a07efa8916ba06a1d257a2bcbf786`
- Aktualisiert auf Docker Hub: 2026-08-12
- Behebt den Startabbruch `EPERM: chmod '/data'` durch Initialisierung von `/data/drydock` mit Eigentümer `node`.
- Die Rechte von `/data` und `options.json` bleiben unverändert; der Upstream-Benutzerwechsel bleibt aktiv.
- Eine vorhandene `/data/dd.json` wird einmalig kopiert, nicht gelöscht oder über eine vorhandene Zieldatenbank geschrieben.
- Erste Home-Assistant-App für Drydock 1.6.0.
- Home Assistant Ingress, optionaler Direktport und persistenter Store unter `/data`.
- Zugriff auf die lokale Docker Engine über die Supervisor-Docker-API.
