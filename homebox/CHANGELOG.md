# Changelog

## 0.27.1.9

- Updated HA base image from 22.0.0 to 22.1.0


## 0.27.1.8

- Updated HA base image from 21.1.0 to 22.0.0


## 0.27.1.7

- Switched to cold backups so Home Assistant copies the database and attachments while Homebox is stopped. Backups now include any remaining SQLite write-ahead log to preserve recent changes.
- Stream uploads through Home Assistant Ingress and NGINX without buffering the entire request first.
- Updated NGINX to 1.30.9-r0 to restore Alpine builds and fixed the Git line-ending rule for startup scripts on Windows.
- Added a link to the Home Assistant Community Apps version of Homebox in the README.

## 0.27.1.6

- Updated HA base image from 21.0.12 to 21.1.0


## 0.27.1.5

- Dependency updates


## 0.27.1.4

- Fix DNS resolution for SMTP so Homebox can send password reset emails.

## 0.27.1.3

- Updated HA base image from 21.0.11 to 21.0.12


## 0.27.1.2

- Important NGINX Security Update. Patches NGINX2Shell. Please update ASAP!


## 0.27.1.1

- Updated HA base image from 21.0.9 to 21.0.11


## 0.27.1.0

- Updated Homebox from 0.27.0 to 0.27.1
- Updated HA base image from 21.0.8 to 21.0.9
- This incorporates the upstream Node2Shell patch. Please update ASAP!

## 0.27.0.0

- Updated Homebox from 0.26.2 to 0.27.0
- Updated HA base image from 21.0.4 to 21.0.8
- Updated nginx ingress header filtering for Homebox 0.27.0's corrected Cross-Origin policy headers


## 0.26.2.7

- Allow nginx to read the ingress script under AppArmor so the attachment download fix works in Home Assistant

## 0.26.2.6

- Use attachment downloads for the open button through HA ingress to avoid unauthorized requests in external browsers

## 0.26.2.5

- Corrected container license metadata to include Homebox's AGPLv3 license alongside the add-on's CC BY 4.0 license

## 0.26.2.4

- Updated HA base image from 21.0.1 to 21.0.4


## 0.26.2.3

- Updated HA base image from 21.0.0 to 21.0.1
- Updated stable nginx package from 1.30.2-r1 to 1.30.4-r1 for Alpine 3.24


## 0.26.2.2

- Allow non-admin Home Assistant users to access Homebox from the sidebar


## 0.26.2.1

- Dependency updates


## 0.26.2.0

- Updated Homebox from 0.25.0 to 0.26.2
- Updated HA base image from 20.1.1 to 21.0.0


## 0.26.2.0

- Updated Homebox from 0.25.0 to 0.26.2
- Updated HA base image from 20.1.1 to 21.0.0
- Updated nginx package pin for the new HA base image
- Generate and persist the required Homebox API key pepper when it is not configured


## 0.25.0.1

- Updated HA base image from 20.0.4 to 20.1.1


## 0.25.0.0

- Updated Homebox from 0.24.2 to 0.25.0
- Updated HA base image from 20.0.1 to 20.0.4


## 0.24.2.9

- Fix add-on option schema optional markers so upgrades no longer fail validation with missing `thumbnail_height?`

## 0.24.2.8

- Expose `auto_increment_asset_id` as a configurable add-on option
- Add optional mailer configuration fields (`mailer_host`, `mailer_port`, `mailer_username`, `mailer_password`, `mailer_from`) with mailer port fallback to `587`
- Add optional OIDC/SSO configuration fields (`oidc_*`, `allow_local_login`, `hostname`)
- Add optional barcode and thumbnail settings (`barcode_token_barcodespider`, `thumbnail_enabled`, `thumbnail_width`, `thumbnail_height`)
- Document all newly exposed options in `DOCS.md`

## 0.24.2.7

- Fix ingress rewrite for root-relative `/no-image.jpg` fallback image URL so it loads correctly behind Home Assistant ingress

## 0.24.2.6

- Rewrite additional root-relative ingress asset URLs so bundled icons, manifests, and placeholder images load through Home Assistant ingress
- Rewrite template-literal websocket API URLs and extend nginx upgrade timeouts so ingress websocket connections stay connected

## 0.24.2.5

- Fix ingress login by stripping cookie Domain attribute so browsers accept auth cookies
- Remove sub_filter for /_nuxt/ that caused double-prefixed asset URLs
- Allow file uploads up to 100 MB through ingress proxy

## 0.24.2.4

- Fix nginx crash on HAOS: run nginx as root to avoid permission errors with user/group switching

## 0.24.2.3

- Fixed ingress on generic x86_64

## 0.24.2.2

- Fix nginx ingress startup on HAOS by moving runtime temp/log state to writable paths

## 0.24.2.1

- Added HA ingress support for sidebar access (nginx reverse proxy)

## 0.24.2.0

- Updated Homebox from 0.24.1 to 0.24.2


## 0.24.1.0

- Updated Homebox from 0.24.0 to 0.24.1


## 0.24.0.1

- Use pre-built GHCR images for amd64 and aarch64 installs.

## 0.24.0.0

- Updated Homebox from 0.23.1 to 0.24.0
- Updated devcontainer from 2-addons to 3-addons


## 0.23.1.0

- Initial release based on Homebox v0.23.1
