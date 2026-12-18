# Changelog


## [13.6.1] - 2026-12-18

### GitHub Container Registry

### Security
- This release includes an important security fix. We recommend updating your Homey as soon as possible.

Release Notes: https://homey.app/en-us/wiki/homey-shs-changelog/

Weitere Informationen: https://ghcr.io/athombv/homey-shs

---

## [13.6.0] - 2026-12-07

### GitHub Container Registry

### Energy
- Apps can now exclude devices from Energy by default (developer documentation).
- Fixes an issue where the Exclude from Energy setting disappeared for some devices, preventing users from including them again.
- Fixes an issue where resetting part of a day’s Energy report could make that month show as empty in the year overview.
### Energy Dongle
- Adds a setting to choose the active gas or water meter when more than one is detected.
- Adds a setting to keep the P1 passthrough port enabled.
- Adds correction multipliers for DLMS smart meters that report values off by a fixed factor.
### Matter
- Fixes an issue where a thermostat could ignore a new target temperature when its mode changed at the same time, for example from a Flow.
- Fixes duplicate Sensor Settings groups on Matter devices with several sensors.
### Devices
- Fixes an issue where the pairing screen could keep loading when the driver image failed to load.
### Zigbee
- Adds support for removing unknown nodes in Developer Tools.
### BLE
- Fixes an issue where apps stopped receiving Bluetooth advertisements after Homey Bridge reconnected.

Release Notes: https://homey.app/en-us/wiki/homey-shs-changelog/

Weitere Informationen: https://ghcr.io/athombv/homey-shs

---

## [13.5.5] - 2026-11-30

### GitHub Container Registry

### Core
- Reduces memory usage of Homey’s main process.
- Updates translations.
- Updates the built-in web app.
- Various security fixes.
- Corrects currency for several countries.
### Flow
- Folders that still contain Flows or other folders can no longer be deleted.
### Zigbee
- Updates various components to the latest version.
- Various stability and performance improvements.
- Fixes an issue where pairing some battery-powered Zigbee devices could fail or stall.

Release Notes: https://homey.app/en-us/wiki/homey-shs-changelog/

Weitere Informationen: https://ghcr.io/athombv/homey-shs

---

## [13.5.4.1] - 2026-11-12

### GitHub Container Registry

### Core
- Updates translations.
- Minor improvements and bug fixes.
### Devices
- Fixes an issue where Google Assistant PIN protection settings were not saved.
### Moods
- Fixes an issue that prevented HomeyScript from activating Moods.
### Matter
- Fixes devices becoming unavailable after an endpoint is removed.
- Shows a clearer error when trying to control a capability whose endpoint is no longer available.
### Zigbee
- Fixes some devices appearing as “Unknown Node” in Developer Tools and diagnostic reports.

Release Notes: https://homey.app/en-us/wiki/homey-shs-changelog/

Weitere Informationen: https://ghcr.io/athombv/homey-shs

---

## [13.5.4] - 2026-11-10

### GitHub Container Registry

### Core
- Updates translations.
- Minor improvements and bug fixes.
### Devices
- Fixes an issue where Google Assistant PIN protection settings were not saved.
### Moods
- Fixes an issue that prevented HomeyScript from activating Moods.
### Matter
- Fixes devices becoming unavailable after an endpoint is removed.
- Shows a clearer error when trying to control a capability whose endpoint is no longer available.
### Zigbee
- Fixes some devices appearing as “Unknown Node” in Developer Tools and diagnostic reports.

Release Notes: https://homey.app/en-us/wiki/homey-shs-changelog/

Weitere Informationen: https://ghcr.io/athombv/homey-shs

---

## [13.5.3] - 2026-10-22

### GitHub Container Registry

### Security
- This release includes an important security fix. We recommend keeping your Homey up to date.
### Core
- Updates translations.
### Energy
- Fixes an issue where energy reports could be duplicated or temporarily show outdated values.
### Flow
- Fixes the "Set lock mode" action card, which did not apply the selected mode.

Release Notes: https://homey.app/en-us/wiki/homey-shs-changelog/

Weitere Informationen: https://ghcr.io/athombv/homey-shs

---

## [13.5.2] - 2026-10-16

### GitHub Container Registry

### Core
- Limits Homey's name to 63 characters to prevent issues with local network discovery.
### Flow
- Fixes missing labels in Flow card dropdowns.
- Fixes an issue where Flows created through the API without explicit card groups could run actions incorrectly.
### Camera Streaming
- Updates the camera streaming component to go2rtc v1.9.14.
### Apps
- Fixes an issue that could prevent Python apps from starting on macOS hosts using shared storage.
- Improves isolation of communication between Python apps and Homey.

Release Notes: https://homey.app/en-us/wiki/homey-shs-changelog/

Weitere Informationen: https://ghcr.io/athombv/homey-shs

---

## [13.5.1] - 2026-09-29

### GitHub Container Registry

### Core
- Security improvements.
- Improves local network discovery of Homey Self-Hosted Server.
- Fixes an issue where open doors and windows reported by certain devices did not activate their Zone.
### Devices
- Fixes an issue where changes to a device group’s members were not saved when its icon was changed at the same time.
- Fixes an issue where removing a device from a group could leave its membership inconsistent.
- Fixes device tiles incorrectly appearing off when their quick action has no on/off state.
### Flow
- Fixes incorrect value placeholders in Logic Flow cards in the Web App.
- Fixes an issue where data passed when starting an Advanced Flow through the API was ignored.
### Moods
- Fixes an issue where a Mood could fail to determine its Zone when a device referenced a missing Zone.
### Matter
- Adds support for compatible chimes, soil moisture sensors and meter identification information.
- Adds a Flow card to play a sound on compatible chimes.
- Fixes an issue where some device data could occasionally fail to update correctly.
### Z-Wave
- Fixes an issue with Z-Wave Security S2 for Zooz devices.
### Apps
- Fixes an issue that could cause Homey to freeze when starting apps with very large numbers of drivers and Flow cards.
- Fixes an issue that could prevent an app from stopping when Bluetooth was unavailable.

Release Notes: https://homey.app/en-us/wiki/homey-shs-changelog/

Weitere Informationen: https://ghcr.io/athombv/homey-shs

---

## [13.5.0] - 2026-09-08

### GitHub Container Registry

### Core
- Updates translations.
- Fixes a Zone staying active because of a power cycle.
### Flow
- Adds Flow cards for numeric Logic variables “when a variable becomes greater than X” and “when a variable becomes less than X”.
- Adds Flow cards for numeric Logic variables “when a variable becomes greater than X for Y minutes/seconds” and “when a variable becomes less than X for Y minutes/seconds”.
### Users
- Fixes user Flow cards not listing users whose account is disabled.
### Matter
- Fixes dim level reading slightly too high on devices that use Level Control.
### Z-Wave
- Fixes firmware updates being offered to devices they don’t apply to.
- Fixes Fibaro FGS-101 pairing issue.
### BLE
- Fixes a number of issues that could cause BLE to stop working as expected until a reboot is performed.
### Apps
- Improves stability of Python apps by handling errors during inter-process communication.
- Fixes an issue with the pin input pair templates that could cause focus to jump to the wrong input field.

Release Notes: https://homey.app/en-us/wiki/homey-shs-changelog/

Weitere Informationen: https://ghcr.io/athombv/homey-shs

---

## [13.4.1] - 2026-08-19

### GitHub Container Registry

### Security
- This release includes an important security fix. We recommend keeping your Homey up to date.
### Z-Wave
- Fixes various issues with (multi channel) associations on older devices.
### Matter
- Fixes an issue where 21-digit pairing codes could not be used when adding a device.
- Decreases the priority to use the “Generic Switch” device type to use as the Homey Device’s device class.
- Improved device class assignment for bridges.
- Adds “start”, “stop”, “resume”, and “pause” Flow cards for “operational state” actions.
- Adds “Go to charging dock” Flow card for robot vacuum cleaners.

Release Notes: https://homey.app/en-us/wiki/homey-shs-changelog/

Weitere Informationen: https://ghcr.io/athombv/homey-shs

---

## [13.4.0.5] - 2026-08-05

### GitHub Container Registry

Core
- Improves stability and performance of fetching system info.
- Updates translations.
Energy
- Fixes the dynamic-price "cheapest/expensive hours" Flow condition so it evaluates correctly when the time window crosses midnight.
Matter
- Increases the maximum subscription intervals for more stable device reporting.
- Adds the ability to override the default subscription intervals for a Matter device in its device settings, for finer control over how often it reports.
- Fixes the robot vacuum "mapping" mode and related issues.
BLE
- Adds support for subscribing to BLE advertisements for sensors without a constant - connection, improving battery life and reliability.
- Fixes an issue with ‘le-connection-abort-by-local’ error.
- Fixes an issue where BLE sensors would stop updating.
- Fixes an issue where BLE advertisements stopped coming.
- Fixes an issue with ‘No peripheral found’ error.
- Fixes a race condition that could cause a "device unavailable" error.
- Fixes an issue that could cause BLE discovery and connection to fail.
Z-Wave
- Fixes an issue that causes devices to get the wrong device class after pairing.
Apps
- Fixes an issue that could cause a Python app to crash when changing app settings.

Release Notes: https://homey.app/en-us/wiki/homey-shs-changelog/

Weitere Informationen: https://ghcr.io/athombv/homey-shs

---

## [13.4.0.4] - 2026-08-03

### Manuelles Update

- App-Revision für einen vollständigen Neuaufbau um eins erhöht.

Weitere Informationen: https://ghcr.io/athombv/homey-shs

---

## [13.4.0.3] - 2026-07-31

- Home-Assistant-Ingress mit angepassten HTML-, API-, Ressourcen- und
  Navigationspfaden ergänzt.
- Socket.IO- und WebSocket-Verbindungen über Ingress unterstützt.
- Homey-Anmeldung, Schriftarten, App-Bilder sowie Zonen- und Raumsymbole für
  den dynamischen Ingress-Pfad angepasst.
- Seitenleisteneintrag als **Homey** mit eigenem Symbol konfiguriert.
- Nicht benötigte direkte `webui`- und Portzuordnung entfernt; der direkte
  Zugriff bleibt wegen des Host-Netzwerkmodus über den konfigurierten
  `port_server_http` möglich.
- Optional eine eigene Homey-Sitzung je Home-Assistant-Benutzer speicherbar,
  ohne lokale Homey-Passwörter abzulegen.
- Homey-Datenspeicher zwischen `/data`, `/config` und einem frei wählbaren
  Unterordner von `/share` auswählbar.
- Vorhandene Homey-Daten beim Speicherwechsel sicher übernommen und aus nicht
  mehr verwendeten Speicherorten entfernt; `/data/options.json` bleibt
  erhalten.
- Optionaler Export nach `/share` beim Stoppen sowie automatischer oder
  manueller Import aus frei definierbaren `/share`-Pfaden ergänzt.
- Optionales Überschreiben bestehender Daten, Löschen eines erfolgreich
  importierten Archivs und bewusstes Umgehen des Downgrade-Schutzes ergänzt.
- Import/Export als letzter aufklappbarer Konfigurationsbereich gruppiert.
- Dokumentation für lokalen Homey-Benutzer, Ingress, Datenspeicher,
  Migration, Backups und Sicherheitsbewertung aktualisiert.

## [13.4.0.1] - 2026-07-29

- Konfigurierbare Server-Ports und erweiterte Homey-SHS-Optionen hinzugefügt.
- Deutsche Beschreibungen für alle Konfigurationsfelder ergänzt.
- App-Version von der verwendeten Homey-Upstream-Version getrennt.

## [13.4.0] - 2026-07-28

### GitHub Container Registry

Core

- Improves stability and performance of fetching system info.
- Updates translations.

Energy

- Fixes the dynamic-price "cheapest/expensive hours" Flow condition so it
  evaluates correctly when the time window crosses midnight.

Matter

- Increases the maximum subscription intervals for more stable device
  reporting.
- Adds the ability to override the default subscription intervals for a Matter
  device in its device settings, for finer control over how often it reports.
- Fixes the robot vacuum "mapping" mode and related issues.

BLE

- Adds support for subscribing to BLE advertisements for sensors without a
  constant connection, improving battery life and reliability.
- Fixes an issue with ‘le-connection-abort-by-local’ error.
- Fixes an issue where BLE sensors would stop updating.
- Fixes an issue where BLE advertisements stopped coming.
- Fixes an issue with ‘No peripheral found’ error.
- Fixes a race condition that could cause a "device unavailable" error.
- Fixes an issue that could cause BLE discovery and connection to fail.

Z-Wave

- Fixes an issue that causes devices to get the wrong device class after
  pairing.

Apps

- Fixes an issue that could cause a Python app to crash when changing app
  settings.

Release Notes: https://homey.app/en-us/wiki/homey-shs-changelog/

Weitere Informationen: https://ghcr.io/athombv/homey-shs

---

## [13.3.1] - 2026-07-24

### GitHub Container Registry

- Fixed an issue where reboot would not work.

Release Notes: https://homey.app/en-us/wiki/homey-shs-changelog/

Weitere Informationen: https://ghcr.io/athombv/homey-shs

---

## 13.2.1

- Offizielles Homey-SHS-Image auf Version 13.2.1 aktualisiert.
- Fehlerhafte mehrstufige `BUILD_FROM`-Konstruktion entfernt.
- Laufzeit-Entrypoint für persistente Daten unter `/data` hinzugefügt.
- `rrdcached`-Basispfad auf das persistente Datenverzeichnis umgeleitet.
