# Bitcoin Core Node — Debian image releases

**Bitcoin Core Node v1.0.1** · [Download the ISO and matching source](https://github.com/btcpavao/bitcoin-core-node-releases/releases/tag/v1.0.1) · [Release notes and evidence](https://github.com/btcpavao/bitcoin-core-node-releases/blob/v1.0.1/docs/RELEASE-v1.0.1.md)

**PGP signed and verified.** `v1.0.1` publishes the clean Build 14 ISO (`1,812,643,840 bytes`, `1.81 GB`) with matching deterministic tracked source, full Debian Calamares source (`3.3.14-1+corenode8luks2`), checksums, build/test provenance, and verified detached OpenPGP signatures (`SHA256SUMS.asc` and `bitcoin-core-node-v1.0.1-core32.1-amd64.iso.asc`).

An independently developed online Bitcoin Core Node environment for amd64 Intel/AMD computers, based on Debian GNU/Linux 13 (Trixie) and the official Bitcoin Core 32.1 binaries. Designed to pair with a separate offline signer such as [Bitcoin Core Vault](https://github.com/btcpavao/bitcoin-core-vault-releases).

## Current download

- ISO: [bitcoin-core-node-v1.0.1-core32.1-amd64.iso](https://github.com/btcpavao/bitcoin-core-node-releases/releases/download/v1.0.1/bitcoin-core-node-v1.0.1-core32.1-amd64.iso).
- Size: 1,812,643,840 bytes (1.81 GB).
- SHA-256: `aa43279da20707a28778e34aed5a97b60e0fd9db4cc392b3806532d2340f1d55`.
- Source commit: `76423bf40a58b000c39d66a9d22b2bdd55159b54`.
- Installer package: `calamares 3.3.14-1+corenode8luks2`.
- Publisher fingerprint: `787A 2AAF B0D1 19CA 0522 B2A5 B9C9 9AF8 5788 96D0`.

`v1.0.1` builds on `v1.0.0` (default **LUKS2 full-disk encryption** with `argon2id`, unified **Dark and Light themes**, **card-first Node Guide UX**, unified **Backup and Restore**, and security guardrails) with:

- **Legacy `chain-backup.json` and raw `blocks/` + `chainstate/` folder restore** in unified **Backup and Restore → Restore**, with isolated offline `bitcoind` chain probe validation and automatic Core restart (`76423bf`), verified on physical hardware with a full mainnet blockchain restore.
- **Passphrase-free restore** of unencrypted Node configuration backups from earlier versions and verified Calamares multi-disk selection and Advanced partitioning geometry (`acbe1c8`).
- **Crisp high-DPI SVG desktop logos**, descriptive hover help across Settings launcher cards, and refreshed Debian 13 snapshots (`debian/20261218T082744Z`, `debian-security/20261217T215932Z`) (`5ae6a5e`).

Build 14 was produced via a clean full Debian 13 (Trixie) debootstrap, `dpkg-buildpackage` native Calamares build, and `live-build` hybrid ISO assembly from commit `76423bf40a58b000c39d66a9d22b2bdd55159b54`.

## Check the download

Download the ISO, `SHA256SUMS`, `SHA256SUMS.asc`, and `btcpavao-pgp.asc` from the [same release](https://github.com/btcpavao/bitcoin-core-node-releases/releases/tag/v1.0.1). Confirm the full publisher fingerprint (`787A 2AAF B0D1 19CA 0522 B2A5 B9C9 9AF8 5788 96D0`) independently, verify `SHA256SUMS.asc` against `SHA256SUMS` with GnuPG, and then run `sha256sum --check --ignore-missing SHA256SUMS` in their directory. The [release notes](https://github.com/btcpavao/bitcoin-core-node-releases/blob/v1.0.1/docs/RELEASE-v1.0.1.md#verification-and-pgp-status) include the exact commands, including verification for the separate detached ISO signature (`bitcoin-core-node-v1.0.1-core32.1-amd64.iso.asc`).

The release includes `bitcoin-core-node-v1.0.1-source.tar.gz`, `SOURCE-COMMIT.txt`, `SOURCE-PROVENANCE.json`, `BUILD-INFO.json`, `ACCEPTANCE.json`, `TEST-SCOPE-LIMITS.json`, and `calamares-3.3.14-1+corenode8luks2-source.tar.gz`. An independent byte-identical rebuild of `v1.0.1` has not yet been demonstrated.

## Historical RC3 reproducibility

[RC3](https://github.com/btcpavao/bitcoin-core-node-releases/releases/tag/v0.1.0-rc.3) has signed checksums and two byte-identical GitHub rebuilds of its own ISO. Its SHA-256 is `39e9b5b76dce7d9854989365d389caa50d55f0b0c5654602eafc7e12904b6675`. [Build record](docs/proofs/v0.1.0-rc.3.json) · [Comparison run](https://github.com/btcpavao/bitcoin-core-node-releases/actions/runs/44714236174) · [Historical RC3 rebuild guide](docs/REBUILD.md).

## Screenshots

Actual Bitcoin Core Node v0.1.0-rc.1 interface, captured at 1280 × 800 in a demonstration session. No personal wallets, credentials or funds are shown. Open an image to see it at full size.

### Node Home

![image: Node Home](docs/screenshots/home.png)

### Node Settings

![image: Node Settings](docs/screenshots/settings.png)

### Node Guide

![image: Node Guide](docs/screenshots/guide.png)

[Capture details](docs/screenshots/CAPTURE.json) · [Website gallery](https://btcpavao.com/bitcoin-core/debian-images/#online-node)

## Scope and source

The host unit test suite (`759` tests, `0` failures, `0` errors, `20` skipped) passed on final commit `76423bf40a58b000c39d66a9d22b2bdd55159b54`, and Build 14 ISO ownership (`82` paths), boot-path (`6` refs), and hardware-package (`42` packages) checks passed. Build 14 was verified on physical hardware including a full mainnet blockchain restore. The earlier five-scenario QEMU/KVM installation suite passed on Build 7 (`f137a92`) and was not re-run in full on Build 14. Physical T2 Macs, real APFS/macOS preservation, partition resize/move, Secure Boot, and an independent byte-identical rebuild are outside the demonstrated test scope. Apple Silicon/M-series Macs are not supported.

See [the release's exact evidence](https://github.com/btcpavao/bitcoin-core-node-releases/blob/v1.0.1/docs/RELEASE-v1.0.1.md), its attached source/provenance and [third-party notices](THIRD_PARTY_NOTICES.md). Upstream packages and their covered modifications retain their licenses; original Node-specific integration code is licensed under the MIT License with the scope-of-grant preamble in `LICENSE`.

Website download guide: https://btcpavao.com/bitcoin-core/debian-images/
