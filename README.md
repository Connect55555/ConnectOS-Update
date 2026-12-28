# ConnectOS-Update

Update information for [ConnectOS](https://github.com/Connect55555/ConnectOS),
an independent Linux distribution built from source.

**Published:** 13 programs for ConnectOS 0.1.0, and the libraries they need:
7-Zip, Audacious, feh, GIMP, GParted, Inkscape, Midnight Commander, mpv, Nmap,
rsync, GNU Screen, Transmission and tree. Get them with `cpkg update` and
`cpkg install NAME`, or with the Software app.

**System updates:** ConnectOS 0.1.0 Aurora Beta 5, for the KDE Plasma and GNOME
editions. Open **Updates** on an installed ConnectOS, or use `connectos-update`.
Beta 4 does not have it yet: in its Software app, press the refresh button and
install "Updates" (or `cpkg update` and `cpkg install connectos-updater`).

## Layout

| Path | Contents |
|---|---|
| `stable/`, `testing/` | One directory per update channel |
| `stable/index.json` | Signed list of native packages, read by `cpkg` |
| `stable/system.json` | Signed list of system updates, read by `connectos-update` |
| `releases/` | Release notes |
| `keys/connectos.pem` | Public key that signs the files above |

Each package is built from source by the recipes in
[`packages/`](https://github.com/Connect55555/ConnectOS/tree/main/packages).
Package files and system images are large, so they go into this repository's
[Releases](https://github.com/Connect55555/ConnectOS-Update/releases), not into
Git. Their names, sizes and SHA-256 checksums are inside the signed files, so
there are no separate, unsigned checksum lists to trust.

## Security

* Everything a ConnectOS system reads from here must carry a valid Ed25519
  signature, be meant for its channel and architecture, not be older than what
  it has already seen, and not be expired.
* The private key is not in this repository and never will be.
* How it works: [REPOSITORIES.md](https://github.com/Connect55555/ConnectOS/blob/main/documentation/REPOSITORIES.md),
  [SECURITY.md](https://github.com/Connect55555/ConnectOS/blob/main/documentation/SECURITY.md) and
  [OTA_UPDATES.md](https://github.com/Connect55555/ConnectOS/blob/main/documentation/OTA_UPDATES.md).

The ConnectOS source code, including `cpkg`, is in the
[main repository](https://github.com/Connect55555/ConnectOS).
