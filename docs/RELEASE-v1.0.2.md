# Bitcoin Core Node v1.0.2

Release · Debian 13 · Bitcoin Core 32.1 · amd64

**PGP signatures are published and verified.** Both detached signatures (`SHA256SUMS.asc` and `bitcoin-core-node-v1.0.2-core32.1-amd64.iso.asc`) are signed with publisher key fingerprint `787A 2AAF B0D1 19CA 0522 B2A5 B9C9 9AF8 5788 96D0`.

## What is new in v1.0.2

- **Blockchain size / pruning presets in Backup and Restore (`65dc4d7`)**: **Settings → Backup and Restore → Backup → Full Node** now lets you choose `Keep current as-is`, `Fastest backup — Minimal pruned (1 GB blocks · ~15 GB total)`, `Balanced — Pruned (20 GB blocks · ~34 GB total)`, or `Custom pruned limit…` (`1–2000 GB`) before exporting. When pruning an existing larger blockchain down to a minimal fast-transfer bundle, Node safely coordinates `pruneblockchain` and clean shutdown before writing the cold snapshot, avoiding a new Initial Block Download when migrating to another computer or smaller SSD.
- **Single-file encrypted cloud archive (`workspace-archive-*.bin`) (`65dc4d7`)**: Optional **Package as 1 encrypted file for cloud upload (neutral `.bin` name)** streams `bundle-manifest.json`, `setup.gpg`, cold blockchain files, and `chain-backup.json` through POSIX PAX `tar` and GnuPG AES-256 CFB+MDC (`--no-compress`, `--set-filename ""`) directly onto USB without double-buffering on internal disk. **Restore** previews `.bin` archives in under a second by authenticating the outer header and inner `setup.gpg`, then verifies every file SHA-256 and the full outer OpenPGP MDC before offline `bitcoind` chain probe validation and atomic activation.
- **Home storage visibility backup persistence & Light theme legibility (`65dc4d7`)**: The `Show blockchain storage on Home` display preference (`home.ini`) is now included in encrypted Node backups and restores. In Warm Stone Light appearance, the Home `Blockchain storage` caption and usage bar have stronger contrast, and **Bitcoin Core Status → Show technical details** (`TechnicalDetailsDialog`) follows the active Light or Dark theme cleanly.
- **Upfront installer passphrase guidance & default Num Lock in installer and LUKS2 unlock (`65dc4d7`)**: The Calamares disk-encryption step displays passphrase guidance (*"Recommended: a 6–8 word passphrase (28+ characters). Minimum 8 characters."*) upfront before typing. Num Lock is enabled by default in the live/installed greeter, in the Calamares installer (preserved across `setxkbmap` layout changes), and at the early-boot `initramfs` LUKS2 disk-unlock prompt (`setleds -D +num`).
- **Ephemeral wallet RPC startup fix & refreshed Debian 13 snapshots (`fdd2179`, `65dc4d7`)**: Ephemeral Bitcoin Core wallet RPC inspection works reliably across both full and pruned datadirs, and Debian 13 packages are rebuilt against fresh pinned snapshots (`debian/20261222T083242Z`, `debian-security/20261222T100502Z`, generic Linux kernel `6.12.122+deb13-amd64`).

## Download

Download: [bitcoin-core-node-v1.0.2-core32.1-amd64.iso](https://github.com/btcpavao/bitcoin-core-node-releases/releases/download/v1.0.2/bitcoin-core-node-v1.0.2-core32.1-amd64.iso)

- Size: **1,812,643,840 bytes (1.81 GB)**.
- SHA-256: `d7f32071155987253e92a93780fdb7dfd55938bba0e7925213a6f5838617af4a`.
- Installer package: `calamares 3.3.14-1+corenode8luks2`.
- Source commit: `65dc4d7e75b6ac9131b028384b4ad4c489dc7de8`.

## Verification and PGP status

Download `SHA256SUMS`, `SHA256SUMS.asc`, and `btcpavao-pgp.asc` from this release beside the ISO, confirm the full publisher fingerprint independently, and verify both the manifest signature and your download:

Expected publisher fingerprint: `787A 2AAF B0D1 19CA 0522 B2A5 B9C9 9AF8 5788 96D0`.

```sh
gpg --import btcpavao-pgp.asc
gpg --fingerprint 787A2AAFB0D119CA0522B2A5B9C99AF8578896D0
gpg --verify SHA256SUMS.asc SHA256SUMS
sha256sum --check --ignore-missing SHA256SUMS
```

You can also verify the detached signature directly on the ISO (`bitcoin-core-node-v1.0.2-core32.1-amd64.iso.asc`):

```sh
gpg --verify bitcoin-core-node-v1.0.2-core32.1-amd64.iso.asc bitcoin-core-node-v1.0.2-core32.1-amd64.iso
```

## Validation and test limits

- **Final commit (`65dc4d7`) host and Build 19 ISO checks**: `bash -n build-iso.sh`, `sh -n prepare-image.sh`, `python3 tools/generate-guide.py --check`, `python3 tests/check_core_release.py`, and `QT_QPA_PLATFORM=offscreen python3 -m unittest discover -s tests -p 'test_*.py'` passed (**769 ran, 0 failures, 0 errors, 20 skipped**). Build 19 ISO checks passed (`check_ownership.py` 82 paths, `check_iso_boot_paths.py` 6 references, `check_iso_hardware.py` 42 packages).
- **Hardware acceptance (Build 19)**: Verified by the publisher on physical hardware including installer upfront passphrase guidance, default Num Lock in installer and early-boot LUKS2 disk unlock, Light theme legibility, and pruned/encrypted Full Node backup and restore.
- **Explicit limits**: The earlier 5-scenario QEMU/KVM installation suite passed on Build 7 (`f137a92`) and was not re-run in full on Build 19. Physical T2 Macs, real APFS/macOS preservation, partition resize/move, Secure Boot, and an independent byte-identical rebuild are outside the demonstrated test scope. Apple Silicon / M-series Macs are unsupported. This ISO release does not automatically update existing installed Nodes; back up your wallet/config/chain state before reinstalling.

## Source and evidence

| Asset | Contents |
| --- | --- |
| `bitcoin-core-node-v1.0.2-core32.1-amd64.iso` | Bootable Debian 13 amd64 live + installer ISO (Build 19) |
| `bitcoin-core-node-v1.0.2-source.tar.gz` | Clean deterministic tracked source archive at commit `65dc4d7e75b6ac9131b028384b4ad4c489dc7de8` |
| `calamares-3.3.14-1+corenode8luks2-source.tar.gz` | Full Debian source package and native build outputs for Calamares `3.3.14-1+corenode8luks2` |
| `SOURCE-COMMIT.txt`, `SOURCE-PROVENANCE.json`, `BUILD-INFO.json` | Source commit, provenance, and clean Build 19 records |
| `ACCEPTANCE.json`, `TEST-SCOPE-LIMITS.json` | Exact host/hardware test records and explicit scope limits |
| `filesystem.packages`, `NODE-GUIDE.html`, `THIRD_PARTY_NOTICES.md` | Package inventory, bundled Node Guide HTML, and license notices |
| `btcpavao-pgp.asc`, `SHA256SUMS`, `SHA256SUMS.asc`, `bitcoin-core-node-v1.0.2-core32.1-amd64.iso.asc` | Publisher public key, SHA-256 manifest, and verified detached OpenPGP signatures |

Download page: https://btcpavao.com/bitcoin-core/debian-images/
