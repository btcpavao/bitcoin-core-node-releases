# Bitcoin Core Node v1.0.4

Release · Debian 13 · Bitcoin Core 32.2 · amd64

**PGP signatures are published and verified.** Both detached signatures (`SHA256SUMS.asc` and `bitcoin-core-node-v1.0.4-core32.2-amd64.iso.asc`) are signed with publisher key fingerprint `787A 2AAF B0D1 19CA 0522 B2A5 B9C9 9AF8 5788 96D0`.

## What is new in v1.0.4

- **Upgraded bundled Bitcoin Core to `32.2` (`2611c82`)**: Bundles cryptographically verified official Bitcoin Core `32.2` binaries (`bitcoind` `d7e4d355...`, `bitcoin-qt` `edc5afe0...`, `bitcoin-cli` `8e7fa660...`, verified against 6 valid non-expired primary Core release signers in `provenance/32.2/`, 0 `BADSIG`). Core `32.2` restores PSBT v0 as the default in Bitcoin Core GUI (improving compatibility with older nodes and hardware/offline signers), compacts mempool witness storage in RAM, and includes upstream networking and index fixes.
- **Refreshed Debian 13 (Trixie) security snapshot (Build 22)**: Rebuilt cleanly from scratch against pinned January 1, 2027 Debian 13 snapshots (`debian/20270101T082749Z`, `debian-security/20270101T053011Z`), upgrading the standard kernel from `linux-image-6.12.122+deb13-amd64` (`6.12.122-1`) to **`linux-image-6.12.124+deb13-amd64` (`6.12.124-1`)** alongside the pinned Apple T2 kernel `6.18.64-1-t2-trixie` (`6.18.64-1`) and `sudo 1.9.16p2-3+deb13u9`.
- Retains all `v1.0.3` / `v1.0.2` / `v1.0.1` / `v1.0.0` capabilities: default LUKS2 full-disk encryption, unified Dark/Light themes, in-dialog Network & Privacy apply flow without Home status overlap, polished Restore UI, pruning presets, encrypted `.bin` cloud archives, upfront installer passphrase guidance, and default Num Lock.

## Download

Download: [bitcoin-core-node-v1.0.4-core32.2-amd64.iso](https://github.com/btcpavao/bitcoin-core-node-releases/releases/download/v1.0.4/bitcoin-core-node-v1.0.4-core32.2-amd64.iso)

- Size: **1,812,643,840 bytes (1.81 GB)**.
- SHA-256: `a3424b3afa61a83c90bf8b4366794a25047430f982a7f47474e6cc2c4f8abb5a`.
- Installer package: `calamares 3.3.14-1+corenode8luks2`.
- Source commit: `2611c825cf5fc6fb92d6f739d1455e3d90cb5d19`.

## Verification and PGP status

Download `SHA256SUMS`, `SHA256SUMS.asc`, and `btcpavao-pgp.asc` from this release beside the ISO, confirm the full publisher fingerprint independently, and verify both the manifest signature and your download:

Expected publisher fingerprint: `787A 2AAF B0D1 19CA 0522 B2A5 B9C9 9AF8 5788 96D0`.

```sh
gpg --import btcpavao-pgp.asc
gpg --fingerprint 787A2AAFB0D119CA0522B2A5B9C99AF8578896D0
gpg --verify SHA256SUMS.asc SHA256SUMS
sha256sum --check --ignore-missing SHA256SUMS
```

You can also verify the detached signature directly on the ISO (`bitcoin-core-node-v1.0.4-core32.2-amd64.iso.asc`):

```sh
gpg --verify bitcoin-core-node-v1.0.4-core32.2-amd64.iso.asc bitcoin-core-node-v1.0.4-core32.2-amd64.iso
```

## Validation and test limits

- **Final commit (`2611c82`) host, real Core `32.2`, and Build 22 ISO checks**: `bash -n build-iso.sh`, `sh -n prepare-image.sh`, `python3 tools/generate-guide.py --check`, `python3 tests/check_core_release.py`, `tests/upgrades_integration.py`, `tests/core_profiles.py`, `tests/wallet_integration.py` (against official Bitcoin Core `32.2`), and `QT_QPA_PLATFORM=offscreen python3 -m unittest discover -s tests -p 'test_*.py'` passed (**774 ran, 0 failures, 0 errors, 22 skipped**). Build 22 ISO checks passed (`check_ownership.py` 82 paths, `check_iso_boot_paths.py` 6 references, `check_iso_hardware.py` 42 packages) along with direct SquashFS SHA-256 verification of Core `32.2` binaries and `kernel-profile.json` (`6.12.124+deb13-amd64`).
- **Explicit limits**: Physical hardware boot/installation testing was **not** re-run on Build 22 (prior physical hardware acceptance was performed on Build 21 / `v1.0.3`), and the earlier 5-scenario QEMU/KVM installation suite passed on Build 7 (`f137a92`) and was not re-run in full on Build 22. Physical T2 Macs, real APFS/macOS preservation, partition resize/move, Secure Boot, and an independent byte-identical rebuild are outside the demonstrated test scope. Apple Silicon / M-series Macs are unsupported. Existing installed Nodes can update Bitcoin Core from `32.1` to `32.2` via **Settings → Bitcoin Core Updates** and Debian packages via **Settings → Software Updates** without reinstalling.

## Source and evidence

| Asset | Contents |
| --- | --- |
| `bitcoin-core-node-v1.0.4-core32.2-amd64.iso` | Bootable Debian 13 amd64 live + installer ISO (Build 22) |
| `bitcoin-core-node-v1.0.4-source.tar.gz` | Clean deterministic tracked source archive at commit `2611c825cf5fc6fb92d6f739d1455e3d90cb5d19` |
| `calamares-3.3.14-1+corenode8luks2-source.tar.gz` | Full Debian source package and native build outputs for Calamares `3.3.14-1+corenode8luks2` |
| `SOURCE-COMMIT.txt`, `SOURCE-PROVENANCE.json`, `BUILD-INFO.json` | Source commit, provenance, and clean Build 22 records |
| `ACCEPTANCE.json`, `TEST-SCOPE-LIMITS.json` | Exact host/Core `32.2`/ISO test records and explicit scope limits |
| `filesystem.packages`, `NODE-GUIDE.html`, `THIRD_PARTY_NOTICES.md` | Package inventory, bundled Node Guide HTML, and license notices |
| `btcpavao-pgp.asc`, `SHA256SUMS`, `SHA256SUMS.asc`, `bitcoin-core-node-v1.0.4-core32.2-amd64.iso.asc` | Publisher public key, SHA-256 manifest, and verified detached OpenPGP signatures |

Download page: https://btcpavao.com/bitcoin-core/debian-images/
