# ConnectOS-Update

Update information for [ConnectOS](https://github.com/Connect55555/ConnectOS),
an independent Linux distribution built from source.

> **Nothing is published here yet.** There are no packages and no system
> updates, and `cpkg update` will report that the package list is missing.
> The package manager is written and tested; system updates are designed but
> not written.

## Layout

| Path | Contents |
|---|---|
| `stable/`, `testing/` | One directory per update channel |
| `stable/index.json` | Signed list of native packages, read by `cpkg` (not published yet) |
| `stable/system.json` | Signed manifest of system updates (planned) |
| `releases/` | Release notes |
| `keys/connectos.pem` | Public key that signs the files above |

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
