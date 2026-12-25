# Bitcoin Core Node — Debian image releases

**Bitcoin Core Node v1.0.2** · [Download the ISO and matching source](https://github.com/btcpavao/bitcoin-core-node-releases/releases/tag/v1.0.2) · [Release notes and evidence](https://github.com/btcpavao/bitcoin-core-node-releases/blob/v1.0.2/docs/RELEASE-v1.0.2.md)

**PGP signed and verified.** `v1.0.2` publishes the clean Build 19 ISO (`1,812,643,840 bytes`, `1.81 GB`) with matching deterministic tracked source, full Debian Calamares source (`3.3.14-1+corenode8luks2`), checksums, build/test provenance, and verified detached OpenPGP signatures (`SHA256SUMS.asc` and `bitcoin-core-node-v1.0.2-core32.1-amd64.iso.asc`).

An independently developed online Bitcoin Core Node environment for amd64 Intel/AMD computers, based on Debian GNU/Linux 13 (Trixie) and the official Bitcoin Core 32.1 binaries. Designed to pair with a separate offline signer such as [Bitcoin Core Vault](https://github.com/btcpavao/bitcoin-core-vault-releases).

## Current download

- ISO: [bitcoin-core-node-v1.0.2-core32.1-amd64.iso](https://github.com/btcpavao/bitcoin-core-node-releases/releases/download/v1.0.2/bitcoin-core-node-v1.0.2-core32.1-amd64.iso).
- Size: 1,812,643,840 bytes (1.81 GB).
- SHA-256: `d7f32071155987253e92a93780fdb7dfd55938bba0e7925213a6f5838617af4a`.
- Source commit: `65dc4d7e75b6ac9131b028384b4ad4c489dc7de8`.
- Installer package: `calamares 3.3.14-1+corenode8luks2`.
- Publisher fingerprint: `787A 2AAF B0D1 19CA 0522 B2A5 B9C9 9AF8 5788 96D0`.

`v1.0.2` builds on `v1.0.1` and `v1.0.0` (default **LUKS2 full-disk encryption** with `argon2id`, unified **Dark and Light themes**, **card-first Node Guide UX**, unified **Backup and Restore** including legacy/raw blockchain folder restores, and security guardrails) with:

- **Blockchain size / pruning presets in Backup and Restore** (`Keep current as-is`, `Fastest backup — Minimal pruned (1 GB blocks · ~15 GB total)`, `Balanced — Pruned (20 GB blocks · ~34 GB total)`, or `Custom pruned limit…` `1–2000 GB`) so an existing synchronized Node can export a compact fast-transfer Full Node backup without requiring a new Initial Block Download (`65dc4d7`).
- **Single-file encrypted cloud archive (`workspace-archive-*.bin`)** option in **Full Node** backup, streaming `bundle-manifest.json`, `setup.gpg`, cold blocks/chainstate, and `chain-backup.json` through PAX `tar` and GnuPG AES-256 CFB+MDC (`--no-compress`, `--set-filename ""`) with instant header/manifest preview and full per-file SHA-256 + OpenPGP MDC verification on Restore (`65dc4d7`).
- **Home storage visibility backup persistence & Light theme legibility** (`Show blockchain storage on Home` saved in backups, higher Light-theme contrast on Home blockchain storage, and full Light/Dark theme adherence in **Bitcoin Core Technical Details**) (`65dc4d7`).
- **Upfront installer passphrase guidance & default Num Lock** enabled in the installer, greeter, and early-boot `initramfs` LUKS2 disk-unlock prompt (`65dc4d7`), plus **ephemeral Core wallet RPC startup fixes** on full and pruned blockchains (`fdd2179`) and refreshed December 22, 2026 Debian 13 snapshots (`debian/20261222T083242Z`, `debian-security/20261222T100502Z`, Linux `6.12.122+deb13-amd64`).

Build 19 was produced via a clean full Debian 13 (Trixie) debootstrap, `dpkg-buildpackage` native Calamares build, and `live-build` hybrid ISO assembly from commit `65dc4d7e75b6ac9131b028384b4ad4c489dc7de8`.

## Check the download

Download the ISO, `SHA256SUMS`, `SHA256SUMS.asc`, and `btcpavao-pgp.asc` from the [same release](https://github.com/btcpavao/bitcoin-core-node-releases/releases/tag/v1.0.2). Confirm the full publisher fingerprint (`787A 2AAF B0D1 19CA 0522 B2A5 B9C9 9AF8 5788 96D0`) independently, verify `SHA256SUMS.asc` against `SHA256SUMS` with GnuPG, and then run `sha256sum --check --ignore-missing SHA256SUMS` in their directory. The [release notes](https://github.com/btcpavao/bitcoin-core-node-releases/blob/v1.0.2/docs/RELEASE-v1.0.2.md#verification-and-pgp-status) include the exact commands, including verification for the separate detached ISO signature (`bitcoin-core-node-v1.0.2-core32.1-amd64.iso.asc`).

The release includes `bitcoin-core-node-v1.0.2-source.tar.gz`, `SOURCE-COMMIT.txt`, `SOURCE-PROVENANCE.json`, `BUILD-INFO.json`, `ACCEPTANCE.json`, `TEST-SCOPE-LIMITS.json`, and `calamares-3.3.14-1+corenode8luks2-source.tar.gz`. An independent byte-identical rebuild of `v1.0.2` has not yet been demonstrated.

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

The host unit test suite (`769` tests, `0` failures, `0` errors, `20` skipped) passed on final commit `65dc4d7e75b6ac9131b028384b4ad4c489dc7de8`, and Build 19 ISO ownership (`82` paths), boot-path (`6` refs), and hardware-package (`42` packages) checks passed. Build 19 was verified on physical hardware including installer upfront passphrase guidance, default Num Lock in installer and early-boot LUKS2 unlock, Light theme legibility, and pruned/encrypted Full Node backup and restore. The earlier five-scenario QEMU/KVM installation suite passed on Build 7 (`f137a92`) and was not re-run in full on Build 19. Physical T2 Macs, real APFS/macOS preservation, partition resize/move, Secure Boot, and an independent byte-identical rebuild are outside the demonstrated test scope. Apple Silicon/M-series Macs are not supported.

See [the release's exact evidence](https://github.com/btcpavao/bitcoin-core-node-releases/blob/v1.0.2/docs/RELEASE-v1.0.2.md), its attached source/provenance and [third-party notices](THIRD_PARTY_NOTICES.md). Upstream packages and their covered modifications retain their licenses; original Node-specific integration code is licensed under the MIT License with the scope-of-grant preamble in `LICENSE`.

Website download guide: https://btcpavao.com/bitcoin-core/debian-images/
