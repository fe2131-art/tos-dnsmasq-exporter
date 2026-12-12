# dnsmasq-exporter for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for dnsmasq-exporter 1.4.8,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/ricardbejarano/dnsmasq_exporter
Help / documentation: https://github.com/ricardbejarano/dnsmasq_exporter
Source repository: https://github.com/fe2131-art/tos-dnsmasq-exporter
Publisher: fe2131-art

## Package contents

The submitted package (`dnsmasq-exporter-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `dnsmasq-exporter-fe2131art.lang`, `dnsmasq-exporter-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-dnsmasq-exporter#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-dnsmasq-exporter (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: on every Prometheus scrape, Dnsmasq Exporter sends six DNS TXT queries in the CHAOS class (cachesize.bind, insertions.bind, evictions.bind, misses.bind, hits.bind and auth.bind) over UDP to each Dnsmasq server listed in the DNSMASQ_SERVERS environment variable (as packaged, the placeholder 127.0.0.1:53 inside the container, until an administrator edits it in the TOS Docker Manager to their own Dnsmasq address), and to nothing else. It makes no other third-party API calls and sends no analytics or telemetry. The metrics page at http://<NAS>:18976/metrics has no authentication and is plain HTTP: anyone who can reach the port can read the exported Dnsmasq cache statistics, so keep it on a trusted LAN only and never expose it to the internet. Healthcheck exemption: the scratch image ships no shell or probe tool and the binary has no probe mode; service start is verified by the live boot check instead.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: on every Prometheus scrape, Dnsmasq Exporter sends six DNS TXT queries in the CHAOS class (cachesize.bind, insertions.bind, evictions.bind, misses.bind, hits.bind and auth.bind) over UDP to each Dnsmasq server listed in the DNSMASQ_SERVERS environment variable (as packaged, the placeholder 127.0.0.1:53 inside the container, until an administrator edits it in the TOS Docker Manager to their own Dnsmasq address), and to nothing else. It makes no other third-party API calls and sends no analytics or telemetry. The metrics page at http://<NAS>:18976/metrics has no authentication and is plain HTTP: anyone who can reach the port can read the exported Dnsmasq cache statistics, so keep it on a trusted LAN only and never expose it to the internet.
