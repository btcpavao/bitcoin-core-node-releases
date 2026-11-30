# Bitcoin Core Node — Debian image releases

**Bitcoin Core Node v0.1.0-rc.5** · [Download the approved ISO and matching source](https://github.com/btcpavao/bitcoin-core-node-releases/releases/tag/v0.1.0-rc.5) · [Release notes and evidence](https://github.com/btcpavao/bitcoin-core-node-releases/blob/v0.1.0-rc.5/docs/RELEASE-v0.1.0-rc.5.md)

**Release candidate; PGP signatures pending owner signing.** RC5 publishes the exact tested installer-focus correction with checksums, matching source and build/test provenance. The checksum manifest and ISO signatures will be added after the owner signs them and they are verified. The earlier [signed RC4 release](https://github.com/btcpavao/bitcoin-core-node-releases/releases/tag/v0.1.0-rc.4) remains available.

An independently developed online Bitcoin Core Node environment for amd64 Intel/AMD computers, based on Debian GNU/Linux 13 and the official Bitcoin Core 32.1 binaries. Designed to pair with a separate offline signer such as [Bitcoin Core Vault](https://github.com/btcpavao/bitcoin-core-vault-releases).

## Current download

- ISO: [bitcoin-core-node-v0.1.0-rc.5-core32.1-amd64.iso](https://github.com/btcpavao/bitcoin-core-node-releases/releases/download/v0.1.0-rc.5/bitcoin-core-node-v0.1.0-rc.5-core32.1-amd64.iso).
- Size: 1,800,142,848 bytes (1.80 GB).
- SHA-256: `57986619b80e490311e770a23fe761f8193f41fafc2a8f875620c2b826804f58`.
- Publisher fingerprint: `787A 2AAF B0D1 19CA 0522 B2A5 B9C9 9AF8 5788 96D0`.

The installer now keeps the selected partition and returns keyboard focus to the partition list after Edit. In a reproduction on the previous image, Edit → Format → OK could move focus to Erase selected disk, and a subsequent Space opened its separate whole-disk warning. That interaction is corrected; deliberate whole-disk erasure still requires its explicit action and confirmation. The original tester's exact key sequence was not established.

Advanced partitioning can install into an existing selected partition or suitable unallocated space. It does not shrink or move existing partitions. Review shows the planned operations before installation. The full-disk installation option erases the selected disk.

These exact ISO bytes completed an Advanced UEFI installation in a disposable QEMU/KVM VM on ThinkCentre on 30 November 2026. The installed system then booted with the ISO detached. A separate ext4 data partition retained its complete partition hash and all three test files, and the existing EFI partition was reused. Physical T2 Mac and real APFS/macOS preservation remain untested in this release's new validation.

The ISO was promoted without rebuilding. Its embedded build ID remains `20261129T163418Z-focusfix-test1`; the public RC5 filename and release records describe the promotion. [The release evidence](https://github.com/btcpavao/bitcoin-core-node-releases/blob/v0.1.0-rc.5/docs/RELEASE-v0.1.0-rc.5.md#source-and-evidence) separates the original build, dated test results and frozen release source.

## Check the download

Download the ISO and `SHA256SUMS` from the [same release](https://github.com/btcpavao/bitcoin-core-node-releases/releases/tag/v0.1.0-rc.5), then run `sha256sum --check --ignore-missing SHA256SUMS` in their directory. While signatures are pending, this compares file integrity with the published manifest; it does not provide OpenPGP authentication.

Once signatures are published, download `SHA256SUMS.asc` and `btcpavao-pgp.asc`, confirm the full publisher fingerprint independently, verify the detached manifest signature, then check the files. The [release notes](https://github.com/btcpavao/bitcoin-core-node-releases/blob/v0.1.0-rc.5/docs/RELEASE-v0.1.0-rc.5.md#verification-and-pgp-status) include the commands. A separate detached ISO signature is also planned.

The release includes `bitcoin-core-node-v0.1.0-rc.5-source.tar.gz`, `SOURCE-COMMIT.txt`, `SOURCE-PROVENANCE.json`, `bitcoin-core-node-v0.1.0-rc.5-recipe-and-validation.tar.gz` and `calamares-3.3.14-1+corenode7focusfix1-source.tar.gz`. They retain the source changes, actual derivation scripts, native build records and VM evidence. An independent byte-identical rebuild of RC5 has not been demonstrated.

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

[Capture details](docs/screenshots/CAPTURE.json) · [Website gallery](https://btcpavao.com/en/bitcoin-core/debian-images/#online-node)

## What it does

The installed Node maintains a persistent blockchain, wallet data and configuration. Home includes Bitcoin Core, Wallets, Private Workspace, encryption/decryption tools, KeePassXC, Files, Editor and Node Guide. Backup and Restore is available in Settings. Use the RAM-only Private Workspace for temporary sensitive files and PSBT transfer; a separate PSBT Transfer Folder is no longer created.

The built-in Guide explains receiving with a Vault-exported watch-only wallet, offline PSBT signing, pruning, device privacy and recovery. Backup categories include blockchain/chainstate, wallet backups, portable Core configuration and supported Node settings. Keep signing keys on the separate offline signer.

Backup exports complete after copying and flushing without a second read-back pass; restore-time validation remains enabled. An optional desktop login password does not encrypt the disk. Installation writes to the selected target according to the confirmed plan. Private Workspace is temporary; ordinary Node blockchain and configuration data persist.

## Scope and source

The current release is an owner-approved test candidate. The new full installation acceptance covers the recorded UEFI VM with ext4 data preservation. Physical T2 Macs, real APFS/macOS preservation, Secure Boot, a fresh BIOS installation, networking, full mainnet synchronization and every hardware/adapter configuration are outside this new acceptance. Apple Silicon/M-series Macs are not supported. The release does not establish an independent security audit.

See [the release's exact evidence](https://github.com/btcpavao/bitcoin-core-node-releases/blob/v0.1.0-rc.5/docs/RELEASE-v0.1.0-rc.5.md), its attached source/provenance and [third-party notices](https://github.com/btcpavao/bitcoin-core-node-releases/blob/v0.1.0-rc.5/THIRD_PARTY_NOTICES.md). Upstream packages and their covered modifications retain their licenses. A separate blanket license has not been specified for all remaining project-local code.

Website download guide: https://btcpavao.com/en/bitcoin-core/debian-images/
