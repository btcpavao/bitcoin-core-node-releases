# Bitcoin Core Node — Debian image releases

**Bitcoin Core Node v1.0.3** · [Download the ISO and matching source](https://github.com/btcpavao/bitcoin-core-node-releases/releases/tag/v1.0.3) · [Release notes and evidence](https://github.com/btcpavao/bitcoin-core-node-releases/blob/v1.0.3/docs/RELEASE-v1.0.3.md)

**PGP signed and verified.** `v1.0.3` publishes the clean Build 21 ISO (`1,812,643,840 bytes`, `1.81 GB`) with matching deterministic tracked source, full Debian Calamares source (`3.3.14-1+corenode8luks2`), checksums, build/test provenance, and verified detached OpenPGP signatures (`SHA256SUMS.asc` and `bitcoin-core-node-v1.0.3-core32.1-amd64.iso.asc`).

An independently developed online Bitcoin Core Node environment for amd64 Intel/AMD computers, based on Debian GNU/Linux 13 (Trixie) and the official Bitcoin Core 32.1 binaries. Designed to pair with a separate offline signer such as [Bitcoin Core Vault](https://github.com/btcpavao/bitcoin-core-vault-releases).

## Current download

- ISO: [bitcoin-core-node-v1.0.3-core32.1-amd64.iso](https://github.com/btcpavao/bitcoin-core-node-releases/releases/download/v1.0.3/bitcoin-core-node-v1.0.3-core32.1-amd64.iso).
- Size: 1,812,643,840 bytes (1.81 GB).
- SHA-256: `2e30cdd4d545cca5dd8f38e5fb2cc497962e87122f7663e9b6e6486a73268bd4`.
- Source commit: `cb760e1344949b4451fe916293be639a32a6909f`.
- Installer package: `calamares 3.3.14-1+corenode8luks2`.
- Publisher fingerprint: `787A 2AAF B0D1 19CA 0522 B2A5 B9C9 9AF8 5788 96D0`.

`v1.0.3` builds on `v1.0.2`, `v1.0.1`, and `v1.0.0` (default **LUKS2 full-disk encryption** with `argon2id`, unified **Dark and Light themes**, **card-first Node Guide UX**, unified **Backup and Restore** with pruning presets, encrypted single-file cloud `.bin` archives, and legacy/raw blockchain folder restores, upfront installer passphrase guidance, default Num Lock, and security guardrails) with:

- **In-dialog Network & Privacy apply flow & non-overlapping Home status (`81031d0`)**: **Settings → Bitcoin Core Network & Privacy** applies WireGuard/Tor/Clearnet profile changes inside the dialog, clears imported WireGuard key text on completion, refreshes Home activity immediately, and no longer leaves a stale `"Profile applied. Refresh status to see synchronization."` message overlapping Bitcoin Core status on the desktop. Home activity, private-key wallet warnings, and status lines now stack vertically without overlap across all supported resolutions.
- **Polished Node Restore UI & confirmation checkbox fixes (`cb760e1`)**: In **Settings → Backup and Restore → Restore**, typing a passphrase before previewing no longer unchecks the confirmation checkbox, global Dark/Light theme styling preserves a visibly checked & locked indicator (`QCheckBox::indicator:checked:disabled`) with bundled SVG checkmarks while restore runs, and the expanded `Backup contents` box shows all 7 preview summary lines without scrolling.
- **Immutable T2 kernel release URL & refreshed Debian 13 snapshots (`77765b2`, Build 21)**: Pinned Apple T2 kernel `6.18.64-1-t2-trixie` uses its immutable versioned GitHub release tag (`v6.18.64-1`, identical bytes and SHA-256), and Debian 13 packages are rebuilt against fresh pinned snapshots (`debian/20261229T083517Z`, `debian-security/20261228T211859Z`, updating `sudo` to `1.9.16p2-3+deb13u9`, Linux `6.12.122+deb13-amd64`).

Build 21 was produced via a clean full Debian 13 (Trixie) debootstrap, `dpkg-buildpackage` native Calamares build, and `live-build` hybrid ISO assembly from commit `cb760e1344949b4451fe916293be639a32a6909f`.

## Check the download

Download the ISO, `SHA256SUMS`, `SHA256SUMS.asc`, and `btcpavao-pgp.asc` from the [same release](https://github.com/btcpavao/bitcoin-core-node-releases/releases/tag/v1.0.3). Confirm the full publisher fingerprint (`787A 2AAF B0D1 19CA 0522 B2A5 B9C9 9AF8 5788 96D0`) independently, verify `SHA256SUMS.asc` against `SHA256SUMS` with GnuPG, and then run `sha256sum --check --ignore-missing SHA256SUMS` in their directory. The [release notes](https://github.com/btcpavao/bitcoin-core-node-releases/blob/v1.0.3/docs/RELEASE-v1.0.3.md#verification-and-pgp-status) include the exact commands, including verification for the separate detached ISO signature (`bitcoin-core-node-v1.0.3-core32.1-amd64.iso.asc`).

The release includes `bitcoin-core-node-v1.0.3-source.tar.gz`, `SOURCE-COMMIT.txt`, `SOURCE-PROVENANCE.json`, `BUILD-INFO.json`, `ACCEPTANCE.json`, `TEST-SCOPE-LIMITS.json`, and `calamares-3.3.14-1+corenode8luks2-source.tar.gz`. An independent byte-identical rebuild of `v1.0.3` has not yet been demonstrated.

## Historical RC3 reproducibility

[RC3](https://github.com/btcpavao/bitcoin-core-node-releases/releases/tag/v0.1.0-rc.3) has signed checksums and two byte-identical GitHub rebuilds of its own ISO. Its SHA-256 is `39e9b5b76dce7d9854989365d389caa50d55f0b0c5654602eafc7e12904b6675`. [Build record](docs/proofs/v0.1.0-rc.3.json) · [Comparison run](https://github.com/btcpavao/bitcoin-core-node-releases/actions/runs/44714236174) · [Historical RC3 rebuild guide](docs/REBUILD.md).

## Screenshots

Actual Bitcoin Core Node v1.0.2 interface, captured at 1280 × 800 in a disposable offline test session. No personal wallets, credentials or funds are shown. Open an image to see it at full size.

### Node Home

![Node v1.0.2 Home desktop in default Dark theme with ten application cards](docs/screenshots/home.png)

### Node Home (Light theme)

![Node v1.0.2 Home desktop in selectable Warm Stone Light theme](docs/screenshots/home-light.png)

### Node Settings

![Node v1.0.2 Settings with eleven cards including Display Settings, Backup and Restore, Bitcoin Core Status, and Disk Encryption](docs/screenshots/settings.png)

### Node Guide

![Node v1.0.2 card-first Node Guide showing structured Node and Vault workflows](docs/screenshots/guide.png)

[Backup and Restore](docs/screenshots/backup-restore.png) · [Disk Encryption](docs/screenshots/disk-encryption.png) · [Capture details](docs/screenshots/CAPTURE.json) · [Website gallery](https://btcpavao.com/bitcoin-core/debian-images/#online-node)

## Scope and source

The host unit test suite (`774` tests, `0` failures, `0` errors, `20` skipped) passed on final commit `cb760e1344949b4451fe916293be639a32a6909f`, and Build 21 ISO ownership (`82` paths), boot-path (`6` refs), and hardware-package (`42` packages) checks passed. Build 21 was verified on physical hardware including WireGuard VPN configuration import without Home status overlap and the polished Node Restore UI and confirmation checkbox flow. The earlier five-scenario QEMU/KVM installation suite passed on Build 7 (`f137a92`) and was not re-run in full on Build 21. Physical T2 Macs, real APFS/macOS preservation, partition resize/move, Secure Boot, and an independent byte-identical rebuild are outside the demonstrated test scope. Apple Silicon/M-series Macs are not supported.

See [the release's exact evidence](https://github.com/btcpavao/bitcoin-core-node-releases/blob/v1.0.3/docs/RELEASE-v1.0.3.md), its attached source/provenance and [third-party notices](THIRD_PARTY_NOTICES.md). Upstream packages and their covered modifications retain their licenses; original Node-specific integration code is licensed under the MIT License with the scope-of-grant preamble in `LICENSE`.

Website download guide: https://btcpavao.com/bitcoin-core/debian-images/
