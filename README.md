# grist for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for grist 1.7.23,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/gristlabs/grist-core
Help / documentation: https://github.com/gristlabs/grist-core
Publisher: fe2131-art

## Package contents

The submitted package (`grist-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `grist-fe2131art.lang`, `grist-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the Apache-2.0 licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party connection disclosure: Grist connects out only to services an administrator or user configures, for example Google Drive and Airtable import/export, outgoing webhooks and Zapier, the AI Formula Assistant endpoint (OpenAI or OpenRouter), an OIDC/SAML or getgrist.com sign-in provider, S3-compatible attachment storage, custom widgets and templates from templates.getgrist.com. Nothing is sent until such a service is configured; telemetry and automatic version checking are off. First start shows Quick setup at /boot: enter the random BOOT KEY from the container log and choose the admin email and sign-in method; no default password. Plain HTTP, trusted LAN only. Root-start exemption: the container starts as root only so the upstream entrypoint can chown the TOS data folder (/persist) to the grist user, then it drops privileges with setpriv to grist (uid 1001) before running the server

## Licence

Upstream licence: Apache-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party connection disclosure: Grist connects out only to services an administrator or user configures, for example Google Drive and Airtable import/export, outgoing webhooks and Zapier, the AI Formula Assistant endpoint (OpenAI or OpenRouter), an OIDC/SAML or getgrist.com sign-in provider, S3-compatible attachment storage, custom widgets and templates from templates.getgrist.com. Nothing is sent until such a service is configured; telemetry and automatic version checking are off. First start shows Quick setup at /boot: enter the random BOOT KEY from the container log and choose the admin email and sign-in method; no default password. Plain HTTP, trusted LAN only.
