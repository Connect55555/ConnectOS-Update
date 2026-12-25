# ConnectOS-Update

Update information for [ConnectOS](https://github.com/Connect55555/ConnectOS),
an independent Linux distribution built from source.

**Published:** 13 programs for ConnectOS 0.1.0, and the libraries they need:
7-Zip, Audacious, feh, GIMP, GParted, Inkscape, Midnight Commander, mpv, Nmap,
rsync, GNU Screen, Transmission and tree. Get them with `cpkg update` and
`cpkg install NAME`, or with the Software app from the next beta on.

**Not yet:** updates of ConnectOS itself. They are designed but not written.

## Layout

| Path | Contents |
|---|---|
| `stable/`, `testing/` | One directory per update channel |
| `stable/index.json` | Signed list of native packages, read by `cpkg` |
| `stable/system.json` | Signed manifest of system updates (planned) |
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
