# Codock downloads

This repository contains signed installation packages for Codock clients and the
standalone Codock Server. Source code is maintained separately in the private
`co-dock/codock` repository.

Download packages from [the releases page](https://github.com/co-dock/codock-download/releases).
Select **Watch → Custom → Releases** on GitHub to receive release notifications.

| Platform | Package |
| --- | --- |
| Linux x64 client | `codock-VERSION-linux-amd64.deb` |
| Windows x64 client | `codock-VERSION-windows-x64-setup.exe` to install; `.zip` for in-app updates |
| Android ARM64 client | `codock-VERSION-android-arm64.apk` |
| macOS Apple Silicon beta (M1/M2 and newer) | `codock-VERSION-macos-arm64-beta.dmg` |
| macOS Intel beta | `codock-VERSION-macos-x86_64-beta.dmg` |
| Linux x64 server | `codock-VERSION-server-linux-amd64.tar.gz` |
| Linux ARM64 server | `codock-VERSION-server-linux-arm64.tar.gz` |

Server archives contain `codockd` and `release.json`. Choose an explicit release
tag for a beta. The stable channel does not include prereleases. Client updates
do not update a separate server. Back up the server before upgrading it.

Linux x64 and Windows x64 support in-app updates from managed installations.
Android packages are currently installed through ADB. The macOS beta supports
server connections only and is updated manually. Its ad-hoc signature is not
Apple Developer ID signing or notarization: if macOS blocks a trusted beta,
allow this specific Codock app through **System Settings → Privacy & Security
→ Open Anyway**. Use the DMG matching your Mac's processor.

## Install Codock Server

For Ubuntu 24.04+ or Debian 12+ with systemd on x64 or ARM64, use an existing
non-root Linux account with SSH access. Replace `alice` with that login.

### Installing 1.0.0-beta.2

[Beta.2](https://github.com/co-dock/codock-download/releases/tag/v1.0.0-beta.2)
and beta.1 include signed server archives but no installer. For beta.2, get
`codock-server` from your Codock administrator or copy it from
`deploy/server-installer/codock-server` in the trusted private source checkout
at tag `v1.0.0-beta.2`. You need this manager for the instructions below.

On the server, run these commands from the directory containing the manager.
The first command checks the exact beta.2 manager. The manager downloads
the server for your architecture and verifies its checksum and signature.

```sh
(
  set -eu
  echo 'a35a7709c29b649953220d87006b2dfd46b1f965d29312ecdbf9b15015f000b7  codock-server' | sha256sum --check
  sudo python3 ./codock-server install --version v1.0.0-beta.2 --admin-user alice
  sudo codock-server check
)
```

Connect to `ssh://alice@host` in Codock, replacing `host` with your server name.

### Releases that include a signed installer

Use this procedure only if the release includes `install.sh`, `codock-server`
and their matching signatures. Download `install.sh`, `install.sh.sig` and
`SHA256SUMS` from the same release into a new directory. Put an independently
trusted copy of the Codock public key there as `release-public-key.pem`.

```sh
(
  set -eu
  sha256sum --check --ignore-missing SHA256SUMS
  base64 --decode install.sh.sig > install.signature
  openssl pkeyutl -verify -pubin -inkey release-public-key.pem -rawin -in install.sh -sigfile install.signature
  sudo bash ./install.sh --admin-user alice
  sudo codock-server check
)
```

The installer verifies the matching manager and installs the signed server
archive for that exact tag. For an existing installation, use
`sudo codock-server update --version TAG` with the full release tag.
An update requires idle services. Rollback restores the previous binary and
does not undo database migrations.

## Verify a download

Packages are signed with the dedicated Ed25519 key embedded in the clients.
The public key is also available in [release-public-key.pem](release-public-key.pem).
The private key is never distributed. Download your package, its matching
`.sig`, `SHA256SUMS` and `release-public-key.pem` from the release.

```sh
sha256sum --check --ignore-missing SHA256SUMS
base64 --decode YOUR_PACKAGE.sig > package.signature
openssl pkeyutl -verify -pubin -inkey release-public-key.pem -rawin \
  -in YOUR_PACKAGE -sigfile package.signature
```

These commands use Linux `sha256sum` and `base64`; on macOS use
`shasum -a 256 -c SHA256SUMS` (missing, undownloaded files are reported) and
`base64 -D -i YOUR_PACKAGE.sig -o package.signature`, with an OpenSSL version
supporting Ed25519. The client verifies release signatures before offering
installation. Release signatures do not replace Windows Authenticode or Apple
code signing.

Each release lists its source revision, verified platforms and known
installation limitations. Read its notes before installing.
