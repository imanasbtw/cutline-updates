# Cutline update channel

This public repository hosts signed updates for the Cutline desktop video editor.
It contains release files only. The source code is not here.

| Item | Value |
| --- | --- |
| Latest manifest | https://github.com/imanasbtw/cutline-updates/releases/latest/download/latest.json |
| Current version | 1.1.0 |
| Platform | Linux x86-64 (AppImage, Debian package) |

## Install

The AppImage is the update path. Download it, make it executable and run it:

```sh
chmod +x Cutline_1.1.0_amd64.AppImage
./Cutline_1.1.0_amd64.AppImage
```

Debian and Ubuntu users can install the package instead:

```sh
sudo apt install ./Cutline_1.1.0_amd64.deb
```

A Debian install does not replace itself. Cutline offers the signed package and
asks the user to install it with the package manager.

## Verify a download

Every package has a minisign `.sig` file. The public key is inside the Cutline
application configuration. The private key is never published.

```sh
sha256sum -c SHA256SUMS.txt
```

The update manifest contains the version, the notes and the download address for
each platform. Cutline checks the manifest signature before it installs an
update.

## 1.0.1 to 1.1.0

Cutline 1.0.1 was built before this channel existed, so it has no endpoint.
Give it the manifest address to let it find 1.1.0:

```sh
CUTLINE_UPDATE_ENDPOINT="https://github.com/imanasbtw/cutline-updates/releases/latest/download/latest.json" cutline
```

or write that address on one line in
`~/.config/com.oneline.cutline/update-endpoint.txt`. Build 1.1.0 and later
contain the address.

## Security

- HTTPS only.
- Every package is signed with the Cutline update key.
- The application verifies the signature before it installs anything.
- No update runs without a user action.

## Publishing

Release files are built from the private Cutline repository, signed there, and
attached to a GitHub release. The manifest is generated with
`scripts/release-manifest.py` and must name the tag URL. The workflow in
`.github/workflows/publish-assets.yml` was used once to move the first signed
files into the v1.1.0 release.
