# waline for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for waline 1.43.9,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/walinejs/waline
Help / documentation: https://github.com/walinejs/waline
Publisher: fe2131-art

## Package contents

The submitted package (`waline-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `waline-fe2131art.lang`, `waline-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the GPL-2.0 licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party connection disclosure: the server sends no data to third parties in this package; the upstream social-login lookup to oauth.lithub.cc is answered by a loopback stub inside the container so social login is disabled, and Akismet antispam is disabled with AKISMET_KEY=false (upstream would otherwise send commenter IP, nickname and comment text to Akismet with a shared public key). The management UI and example page load JavaScript from unpkg.com in the visitor's browser, and comment avatars are loaded by the browser from seccdn.libravatar.org (or q1.qlogo.cn for QQ addresses) using a hash of the commenter email. No analytics or telemetry. No fixed default credentials: a random JWT token and a pre-created administrator account with a random password are generated on first start into data/jwt-token.txt and data/initial-credentials.txt in the app data folder. Plain HTTP, trusted LAN or HTTPS reverse proxy only, never expose the plain port directly to the internet.

## Licence

Upstream licence: GPL-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party connection disclosure: the server sends no data to third parties in this package; the upstream social-login lookup to oauth.lithub.cc is answered by a loopback stub inside the container so social login is disabled, and Akismet antispam is disabled with AKISMET_KEY=false (upstream would otherwise send commenter IP, nickname and comment text to Akismet with a shared public key). The management UI and example page load JavaScript from unpkg.com in the visitor's browser, and comment avatars are loaded by the browser from seccdn.libravatar.org (or q1.qlogo.cn for QQ addresses) using a hash of the commenter email. No analytics or telemetry. No fixed default credentials: a random JWT token and a pre-created administrator account with a random password are generated on first start into data/jwt-token.txt and data/initial-credentials.txt in the app data folder. Plain HTTP, trusted LAN or HTTPS reverse proxy only, never expose the plain port directly to the internet.
