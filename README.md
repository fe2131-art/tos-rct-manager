# rct-manager for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for rct-manager 1.3.0,
packaged unmodified from the official upstream Docker image.
Official site: https://gill-bates.github.io/rct-manager/
Help / documentation: https://github.com/Gill-Bates/rct-manager
Source repository: https://github.com/fe2131-art/tos-rct-manager
Publisher: fe2131-art

## Package contents

The submitted package (`rct-manager-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `rct-manager-fe2131art.lang`, `rct-manager-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-rct-manager#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MPL-2.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-rct-manager (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package sends no telemetry, analytics or automatic update checks. The only network peer the app contacts without user action is the inverter(s) you add (TCP 8899 on your LAN). The Energy Manager fetches day-ahead prices (Energy-Charts) and the solar forecast (Open-Meteo) only after you enable and configure them; location search uses Photon (default) or Open-Meteo geocoding, only when you type a location. Local metrics history (Internal TSDB) records nothing until you enable it. InfluxDB/QuestDB push export sends nothing until you configure a target database, and the Prometheus /metrics endpoint is off until you enable it in the GUI. The version check is manual only (admin-triggered, api.github.com). It runs as a non-root user (10001:10001). There are no fixed default credentials: until changed, each start prints a new one-time admin password in the container log — log in and change it at first login. The web UI is plain HTTP (no TLS), so keep it on a trusted LAN only and never expose it directly to the internet.

## Licence

Upstream licence: MPL-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package sends no telemetry, analytics or automatic update checks. The only network peer the app contacts without user action is the inverter(s) you add (TCP 8899 on your LAN). The Energy Manager fetches day-ahead prices (Energy-Charts) and the solar forecast (Open-Meteo) only after you enable and configure them; location search uses Photon (default) or Open-Meteo geocoding, only when you type a location. Local metrics history (Internal TSDB) records nothing until you enable it. InfluxDB/QuestDB push export sends nothing until you configure a target database, and the Prometheus /metrics endpoint is off until you enable it in the GUI. The version check is manual only (admin-triggered, api.github.com). It runs as a non-root user (10001:10001). There are no fixed default credentials: until changed, each start prints a new one-time admin password in the container log — log in and change it at first login. The web UI is plain HTTP (no TLS), so keep it on a trusted LAN only and never expose it directly to the internet.
