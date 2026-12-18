# Bitcoin Core Node v1.0.0

Release · Debian 13 · Bitcoin Core 32.1 · amd64

**PGP signatures are pending owner signing.** `SHA256SUMS` records the exact release files. Detached OpenPGP signatures (`SHA256SUMS.asc` and `bitcoin-core-node-v1.0.0-core32.1-amd64.iso.asc`) will be added after owner signing and verification.

## What is new in v1.0.0

- **Default LUKS2 full-disk encryption**: The installer encrypts the Node installation with LUKS2 (`argon2id`, `aes-xts-plain64` 512-bit) by default, with single Plymouth passphrase unlock at boot, Settings **Disk Encryption** passphrase management, and a redesigned unencrypted Disk Encryption risk screen when opting out.
- **Unified Dark and Light themes**: Whole-OS and installer visual system with selectable Dark and Light modes in Settings, plus Display Settings and taskbar installed path fixes.
- **Card-first Node Guide UX**: Bundled `NODE-GUIDE.html` (`GUIDE.html` in the image) and updated card-first in-app Node Guide.
- **Unified backup/restore and security guardrails**: Streamlined Backup & Restore workflows, private-keys-enabled wallet warning, backup safety checks (refusing Home-only node or empty passphrase with Wi-Fi PSK), styled Polkit dialog, and MIT License with scope-of-grant preamble for original Node-specific integration code.
- **Clean full Debian 13 rebuild (Build 10)**: Built cleanly from commit `8832a4dbd71347d04f0d2e161758a95114b7c3a6` via full Debian 13 (Trixie) debootstrap, `dpkg-buildpackage` native Calamares `3.3.14-1+corenode8luks2` build, and `live-build` hybrid ISO assembly against pinned Debian snapshot `20261119T093000Z`.

## Download

Download: [bitcoin-core-node-v1.0.0-core32.1-amd64.iso](https://github.com/btcpavao/bitcoin-core-node-releases/releases/download/v1.0.0/bitcoin-core-node-v1.0.0-core32.1-amd64.iso)

- Size: **2,170,388,480 bytes (2.17 GB)**.
- SHA-256: `e4775da9f8c0e19cb4481a648c805473881efdd15131e8f2cbdc38a3cd2663c8`.
- Installer package: `calamares 3.3.14-1+corenode8luks2`.
- Source commit: `8832a4dbd71347d04f0d2e161758a95114b7c3a6`.

## Verification and PGP status

**Owner signing is pending.** `SHA256SUMS.asc` and `bitcoin-core-node-v1.0.0-core32.1-amd64.iso.asc` will be added after owner signing and verification. Until then, comparing checksums establishes agreement with the published manifest, without OpenPGP authentication.

Expected publisher fingerprint: `787A 2AAF B0D1 19CA 0522 B2A5 B9C9 9AF8 5788 96D0`.

Download `SHA256SUMS` beside the ISO and run:

```sh
sha256sum --check --ignore-missing SHA256SUMS
```

After the signatures are published and the fingerprint has been confirmed independently, download `SHA256SUMS.asc` and `btcpavao-pgp.asc` from this release and run:

```sh
gpg --import btcpavao-pgp.asc
gpg --fingerprint 787A2AAFB0D119CA0522B2A5B9C99AF8578896D0
gpg --verify SHA256SUMS.asc SHA256SUMS
sha256sum --check --ignore-missing SHA256SUMS
```

The planned separate ISO signature is `bitcoin-core-node-v1.0.0-core32.1-amd64.iso.asc`. It is verified with:

```sh
gpg --verify bitcoin-core-node-v1.0.0-core32.1-amd64.iso.asc bitcoin-core-node-v1.0.0-core32.1-amd64.iso
```

## Validation and test limits

- **Final commit (`8832a4d`) host checks**: `bash -n build-iso.sh`, `sh -n prepare-image.sh`, `python3 tools/generate-guide.py --check`, and `QT_QPA_PLATFORM=offscreen python3 -m unittest discover -s tests -p 'test_*.py'` passed (**754 ran, 0 failures, 0 errors, 20 skipped**).
- **QEMU/KVM VM acceptance (Build 7, commit `f137a92`, ISO `ad2ed2ba…`)**: Five full scenarios passed on ThinkCentre Debian 13 amd64 QEMU/KVM:
  1. UEFI encrypted default installation (single Plymouth unlock, autologin desktop, Settings Disk Encryption passphrase rotation and re-unlock, LUKS2 Argon2id + AES-XTS-512).
  2. Legacy BIOS encrypted whole-disk installation.
  3. UEFI unencrypted opt-out (explicit risk warnings, unattended boot, zero active crypttab entries).
  4. UEFI Advanced partitioning preserving existing EFI and ext4 data partitions byte for byte while installing LUKS2 encrypted Node with a separate `/boot` and `BitcoinCoreVaultReserved` partition.
  5. Guest runtime security, unified Node backup/restore on USB, and styled `lxpolkit` dialog.
- **Explicit limits**: Commits `93b9b7a`, `230001a`, and `8832a4d` (Dark/Light themes, Display/taskbar path fixes, redesigned Disk Encryption risk screen, card-first Node Guide) were built cleanly into Build 10 and verified by the host unit test suite; the 5 KVM VM scenarios were not re-run on Build 10. Physical T2 Macs, real APFS/macOS preservation, partition resize/move, Secure Boot, and an independent byte-identical rebuild are outside the demonstrated test scope. Apple Silicon / M-series Macs are unsupported. This ISO replacement release does not automatically update existing installed Nodes.

## Source and evidence

| Asset | Contents |
| --- | --- |
| `bitcoin-core-node-v1.0.0-core32.1-amd64.iso` | Bootable Debian 13 amd64 live + installer ISO (Build 10) |
| `bitcoin-core-node-v1.0.0-source.tar.gz` | Clean tracked source archive at commit `8832a4dbd71347d04f0d2e161758a95114b7c3a6` |
| `calamares-3.3.14-1+corenode8luks2-source.tar.gz` | Full Debian source package and native build outputs for Calamares `3.3.14-1+corenode8luks2` |
| `SOURCE-COMMIT.txt`, `SOURCE-PROVENANCE.json`, `BUILD-INFO.json` | Source commit, provenance, and clean Build 10 records |
| `ACCEPTANCE.json`, `TEST-SCOPE-LIMITS.json` | Exact host/VM test records and explicit scope limits |
| `filesystem.packages`, `NODE-GUIDE.html`, `THIRD_PARTY_NOTICES.md` | Package inventory, bundled Node Guide HTML, and license notices |
| `btcpavao-pgp.asc`, `SHA256SUMS` | Publisher public key and release SHA-256 manifest |

Download page: https://btcpavao.com/bitcoin-core/debian-images/
