# Bitcoin Core Node — Debian image releases

**Bitcoin Core Node v1.0.4** · [Download the ISO and matching source](https://github.com/btcpavao/bitcoin-core-node-releases/releases/tag/v1.0.4) · [Release notes and evidence](https://github.com/btcpavao/bitcoin-core-node-releases/blob/v1.0.4/docs/RELEASE-v1.0.4.md)

**PGP signed and verified.** `v1.0.4` publishes the clean Build 22 ISO (`1,812,643,840 bytes`, `1.81 GB`) with matching deterministic tracked source, full Debian Calamares source (`3.3.14-1+corenode8luks2`), checksums, build/test provenance, and verified detached OpenPGP signatures (`SHA256SUMS.asc` and `bitcoin-core-node-v1.0.4-core32.2-amd64.iso.asc`).

An independently developed online Bitcoin Core Node environment for amd64 Intel/AMD computers, based on Debian GNU/Linux 13 (Trixie) and the official Bitcoin Core 32.2 binaries. Designed to pair with a separate offline signer such as [Bitcoin Core Vault](https://github.com/btcpavao/bitcoin-core-vault-releases).

## Current download

- ISO: [bitcoin-core-node-v1.0.4-core32.2-amd64.iso](https://github.com/btcpavao/bitcoin-core-node-releases/releases/download/v1.0.4/bitcoin-core-node-v1.0.4-core32.2-amd64.iso).
- Size: 1,812,643,840 bytes (1.81 GB).
- SHA-256: `a3424b3afa61a83c90bf8b4366794a25047430f982a7f47474e6cc2c4f8abb5a`.
- Source commit: `2611c825cf5fc6fb92d6f739d1455e3d90cb5d19`.
- Installer package: `calamares 3.3.14-1+corenode8luks2`.
- Publisher fingerprint: `787A 2AAF B0D1 19CA 0522 B2A5 B9C9 9AF8 5788 96D0`.

`v1.0.4` builds on `v1.0.3`, `v1.0.2`, `v1.0.1`, and `v1.0.0` (default **LUKS2 full-disk encryption** with `argon2id`, unified **Dark and Light themes**, **card-first Node Guide UX**, in-dialog Network & Privacy apply flow without Home status overlap, polished Restore UI with pruning presets and encrypted `.bin` cloud archives, upfront installer passphrase guidance, default Num Lock, and security guardrails) with:

- **Upgraded bundled Bitcoin Core to `32.2` (`2611c82`)**: Bundles cryptographically verified official Bitcoin Core `32.2` binaries (`provenance/32.2/`, 6 valid non-expired release signers, 0 `BADSIG`), restoring PSBT v0 defaults in Core GUI, compacting mempool witness storage, and incorporating upstream networking and index fixes.
- **Refreshed Debian 13 (Trixie) security snapshot (Build 22)**: Rebuilt cleanly against pinned January 1, 2027 snapshots (`debian/20270101T082749Z`, `debian-security/20270101T053011Z`), upgrading the generic kernel from `linux-image-6.12.122+deb13-amd64` to **`linux-image-6.12.124+deb13-amd64` (`6.12.124-1`)** alongside pinned Apple T2 kernel `6.18.64-1-t2-trixie` and `sudo 1.9.16p2-3+deb13u9`.

Build 22 was produced via a clean full Debian 13 (Trixie) debootstrap, `dpkg-buildpackage` native Calamares build, and `live-build` hybrid ISO assembly from commit `2611c825cf5fc6fb92d6f739d1455e3d90cb5d19`.

## Check the download

Download the ISO, `SHA256SUMS`, `SHA256SUMS.asc`, and `btcpavao-pgp.asc` from the [same release](https://github.com/btcpavao/bitcoin-core-node-releases/releases/tag/v1.0.4). Confirm the full publisher fingerprint (`787A 2AAF B0D1 19CA 0522 B2A5 B9C9 9AF8 5788 96D0`) independently, verify `SHA256SUMS.asc` against `SHA256SUMS` with GnuPG, and then run `sha256sum --check --ignore-missing SHA256SUMS` in their directory. The [release notes](https://github.com/btcpavao/bitcoin-core-node-releases/blob/v1.0.4/docs/RELEASE-v1.0.4.md#verification-and-pgp-status) include the exact commands, including verification for the separate detached ISO signature (`bitcoin-core-node-v1.0.4-core32.2-amd64.iso.asc`).

The release includes `bitcoin-core-node-v1.0.4-source.tar.gz`, `SOURCE-COMMIT.txt`, `SOURCE-PROVENANCE.json`, `BUILD-INFO.json`, `ACCEPTANCE.json`, `TEST-SCOPE-LIMITS.json`, and `calamares-3.3.14-1+corenode8luks2-source.tar.gz`. An independent byte-identical rebuild of `v1.0.4` has not yet been demonstrated.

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

The host unit test suite (`774` tests, `0` failures, `0` errors, `22` skipped) plus real Bitcoin Core `32.2` integration suites (`upgrades_integration.py`, `core_profiles.py`, `wallet_integration.py`) passed on final commit `2611c825cf5fc6fb92d6f739d1455e3d90cb5d19`, and Build 22 ISO ownership (`82` paths), boot-path (`6` refs), and hardware-package (`42` packages) checks passed. Physical hardware boot/installation testing was not re-run on Build 22 (prior physical hardware acceptance was performed on Build 21 / `v1.0.3`), and the earlier five-scenario QEMU/KVM installation suite passed on Build 7 (`f137a92`) and was not re-run in full on Build 22. Physical T2 Macs, real APFS/macOS preservation, partition resize/move, Secure Boot, and an independent byte-identical rebuild are outside the demonstrated test scope. Apple Silicon/M-series Macs are not supported.

See [the release's exact evidence](https://github.com/btcpavao/bitcoin-core-node-releases/blob/v1.0.4/docs/RELEASE-v1.0.4.md), its attached source/provenance and [third-party notices](THIRD_PARTY_NOTICES.md). Upstream packages and their covered modifications retain their licenses; original Node-specific integration code is licensed under the MIT License with the scope-of-grant preamble in `LICENSE`.

Website download guide: https://btcpavao.com/bitcoin-core/debian-images/
