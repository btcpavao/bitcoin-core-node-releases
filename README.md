# Bitcoin Core Node — Debian image releases

**Bitcoin Core Node v1.0.0** · [Download the ISO and matching source](https://github.com/btcpavao/bitcoin-core-node-releases/releases/tag/v1.0.0) · [Release notes and evidence](https://github.com/btcpavao/bitcoin-core-node-releases/blob/v1.0.0/docs/RELEASE-v1.0.0.md)

**PGP signatures pending owner signing.** `v1.0.0` publishes the clean Build 11 ISO (`1,810,169,856 bytes`, `1.81 GB`) with matching tracked source, full Debian Calamares source (`3.3.14-1+corenode8luks2`), checksums, and build/test provenance. Detached signatures (`SHA256SUMS.asc` and `bitcoin-core-node-v1.0.0-core32.1-amd64.iso.asc`) will be added after the owner signs them and they are verified.

An independently developed online Bitcoin Core Node environment for amd64 Intel/AMD computers, based on Debian GNU/Linux 13 (Trixie) and the official Bitcoin Core 32.1 binaries. Designed to pair with a separate offline signer such as [Bitcoin Core Vault](https://github.com/btcpavao/bitcoin-core-vault-releases).

## Current download

- ISO: [bitcoin-core-node-v1.0.0-core32.1-amd64.iso](https://github.com/btcpavao/bitcoin-core-node-releases/releases/download/v1.0.0/bitcoin-core-node-v1.0.0-core32.1-amd64.iso).
- Size: 1,810,169,856 bytes (1.81 GB).
- SHA-256: `b5e28200f0f14baa0f46e1f5aa1b2517d069f6f22fedb04cba496089eca946b1`.
- Source commit: `af298f99be2b2a63178dab05a23d678e0920104b`.
- Installer package: `calamares 3.3.14-1+corenode8luks2`.
- Publisher fingerprint: `787A 2AAF B0D1 19CA 0522 B2A5 B9C9 9AF8 5788 96D0`.

`v1.0.0` enables **LUKS2 full-disk encryption by default** (`argon2id`, `aes-xts-plain64` 512-bit) with single Plymouth unlock at boot, Settings **Disk Encryption** passphrase management, and a redesigned unencrypted Disk Encryption risk screen when opting out. It also introduces unified **Dark and Light themes** across the desktop and installer, a **card-first Node Guide UX** (`NODE-GUIDE.html`), unified Node backup/restore workflows, security guardrails, and an MIT License with scope-of-grant preamble for original Node-specific code.

Build 11 was produced via a clean full Debian 13 (Trixie) debootstrap, `dpkg-buildpackage` native Calamares build, and `live-build` hybrid ISO assembly from commit `af298f99be2b2a63178dab05a23d678e0920104b` against pinned Debian snapshot `20261119T093000Z`.

## Check the download

Download the ISO and `SHA256SUMS` from the [same release](https://github.com/btcpavao/bitcoin-core-node-releases/releases/tag/v1.0.0), then run `sha256sum --check --ignore-missing SHA256SUMS` in their directory. While signatures are pending, this compares file integrity with the published manifest; it does not provide OpenPGP authentication.

Once signatures are published, download `SHA256SUMS.asc` and `btcpavao-pgp.asc`, confirm the full publisher fingerprint independently, verify the detached manifest signature, then check the files. The [release notes](https://github.com/btcpavao/bitcoin-core-node-releases/blob/v1.0.0/docs/RELEASE-v1.0.0.md#verification-and-pgp-status) include the commands. A separate detached ISO signature (`bitcoin-core-node-v1.0.0-core32.1-amd64.iso.asc`) is also planned.

The release includes `bitcoin-core-node-v1.0.0-source.tar.gz`, `SOURCE-COMMIT.txt`, `SOURCE-PROVENANCE.json`, `BUILD-INFO.json`, `ACCEPTANCE.json`, `TEST-SCOPE-LIMITS.json`, and `calamares-3.3.14-1+corenode8luks2-source.tar.gz`. An independent byte-identical rebuild of `v1.0.0` has not yet been demonstrated.

## Historical RC3 reproducibility

[RC3](https://github.com/btcpavao/bitcoin-core-node-releases/releases/tag/v0.1.0-rc.3) has signed checksums and two byte-identical GitHub rebuilds of its own ISO. Its SHA-256 is `39e9b5b76dce7d9854989365d389caa50d55f0b0c5654602eafc7e12904b6675`. [Build record](docs/proofs/v0.1.0-rc.3.json) · [Comparison run](https://github.com/btcpavao/bitcoin-core-node-releases/actions/runs/44714236174) · [Historical RC3 rebuild guide](docs/REBUILD.md).

Those results apply to RC3. The existing `rebuild/node` workflow remains the historical RC3 workflow.

## Screenshots

Actual Bitcoin Core Node v0.1.0-rc.1 interface, captured at 1280 × 800 in a demonstration session. No personal wallets, credentials or funds are shown. Open an image to see it at full size.

The Node capture is intentionally disconnected from the network. The optional Home backup shortcut is enabled.

### Node Home

![image: Node Home](docs/screenshots/home.png)

The installed Node home. The optional Backup and Restore shortcut is enabled after customization.

### Node Settings

![image: Node Settings](docs/screenshots/settings.png)

Network, devices, backups, optional login password and software updates.

### Node Guide

![image: Node Guide](docs/screenshots/guide.png)

Built-in guidance for validation, watch-only wallets and PSBT workflows.

[Capture details](docs/screenshots/CAPTURE.json) · [Website gallery](https://btcpavao.com/bitcoin-core/debian-images/#online-node)

## What it does

The installed Node maintains a persistent blockchain, wallet data and configuration. Home includes Bitcoin Core, Wallets, Private Workspace, encryption/decryption tools, KeePassXC, Files, Editor and Node Guide. Backup and Restore is available in Settings. Use the RAM-only Private Workspace for temporary sensitive files and PSBT transfer.

The built-in Guide explains receiving with a Vault-exported watch-only wallet, offline PSBT signing, pruning, device privacy and recovery. Backup categories include blockchain/chainstate, wallet backups, portable Core configuration, supported Node settings, and unified Node bundles. Keep signing keys on the separate offline signer.

## Scope and source

The host unit test suite (`755` tests) passed on final commit `af298f99be2b2a63178dab05a23d678e0920104b`, and Build 11 ISO ownership, boot-path, and hardware-package checks passed. Five full QEMU/KVM installation and runtime scenarios (UEFI encrypted default + passphrase rotation, Legacy BIOS encrypted whole-disk, UEFI unencrypted opt-out, UEFI advanced preserved ext4 + LUKS2 + Vault reserve, and guest runtime security/unified backup/Polkit) passed on Build 7 (`f137a92`) and were not re-run on Build 11. Physical T2 Macs, real APFS/macOS preservation, partition resize/move, Secure Boot, full mainnet synchronization and every hardware/adapter configuration are outside the demonstrated test scope. Apple Silicon/M-series Macs are not supported. The release does not establish an independent security audit.

See [the release's exact evidence](https://github.com/btcpavao/bitcoin-core-node-releases/blob/v1.0.0/docs/RELEASE-v1.0.0.md), its attached source/provenance and [third-party notices](THIRD_PARTY_NOTICES.md). Upstream packages and their covered modifications retain their licenses; original Node-specific integration code is licensed under the MIT License with the scope-of-grant preamble in `LICENSE`.

Website download guide: https://btcpavao.com/bitcoin-core/debian-images/
