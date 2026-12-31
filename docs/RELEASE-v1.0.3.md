# Bitcoin Core Node v1.0.3

Release · Debian 13 · Bitcoin Core 32.1 · amd64

**PGP signatures are published and verified.** Both detached signatures (`SHA256SUMS.asc` and `bitcoin-core-node-v1.0.3-core32.1-amd64.iso.asc`) are signed with publisher key fingerprint `787A 2AAF B0D1 19CA 0522 B2A5 B9C9 9AF8 5788 96D0`.

## What is new in v1.0.3

- **Clean in-dialog Network & Privacy apply flow & non-overlapping Home status (`81031d0`)**: **Settings → Bitcoin Core Network & Privacy** (`PrivacyDialog`) now applies WireGuard/Tor/Clearnet profile changes directly inside the dialog, scrubs WireGuard key text on completion, reports whether Bitcoin Core is restarting with the new profile, and refreshes Home activity immediately instead of leaving a stale `"Profile applied. Refresh status to see synchronization."` banner on the desktop. Home desktop activity, private-key wallet warnings, and status messages now stack cleanly in `position_activity()` with dynamic vertical reservation so desktop messages can no longer overlap at any supported resolution (`800×600` through `1920×1080`).
- **Polished Node Restore UI & confirmation checkbox fixes (`cb760e1`)**: In **Settings → Backup and Restore → Restore**, the confirmation checkbox (`I trust this backup and confirm restoring the items shown above.`) no longer unchecks when typing the passphrase before previewing (still resetting cleanly if a different backup path is chosen or if the passphrase changes after a verified preview). Global Dark and Light theme rules now include explicit `QCheckBox::indicator:checked:disabled` styling with crisp bundled SVG checkmarks so the confirmation checkbox remains visibly checked and locked while restore progress runs. The Restore dialog (`760×588`) adds clearer spacing, section headers, a single-row footer divider, and an expanded `Backup contents` box that fits all 7 preview summary lines (`Type`, `Network`, `Settings`, `Watch-only wallets`, `Blockchain`, `Transfer profile`, `SHA-256 fingerprint`) without scrolling.
- **Immutable T2 kernel release URL & refreshed Debian 13 security snapshots (`77765b2`, Build 21)**: Pinned Apple T2 kernel `6.18.64-1-t2-trixie` now fetches from its immutable versioned GitHub release tag (`v6.18.64-1`, identical size and SHA-256) rather than a rolling tag. Debian 13 packages are rebuilt against fresh pinned snapshots (`debian/20261229T083517Z`, `debian-security/20261228T211859Z`), including the Debian security update `sudo` `1.9.16p2-3+deb13u8 → 1.9.16p2-3+deb13u9`.

## Download

Download: [bitcoin-core-node-v1.0.3-core32.1-amd64.iso](https://github.com/btcpavao/bitcoin-core-node-releases/releases/download/v1.0.3/bitcoin-core-node-v1.0.3-core32.1-amd64.iso)

- Size: **1,812,643,840 bytes (1.81 GB)**.
- SHA-256: `2e30cdd4d545cca5dd8f38e5fb2cc497962e87122f7663e9b6e6486a73268bd4`.
- Installer package: `calamares 3.3.14-1+corenode8luks2`.
- Source commit: `cb760e1344949b4451fe916293be639a32a6909f`.

## Verification and PGP status

Download `SHA256SUMS`, `SHA256SUMS.asc`, and `btcpavao-pgp.asc` from this release beside the ISO, confirm the full publisher fingerprint independently, and verify both the manifest signature and your download:

Expected publisher fingerprint: `787A 2AAF B0D1 19CA 0522 B2A5 B9C9 9AF8 5788 96D0`.

```sh
gpg --import btcpavao-pgp.asc
gpg --fingerprint 787A2AAFB0D119CA0522B2A5B9C99AF8578896D0
gpg --verify SHA256SUMS.asc SHA256SUMS
sha256sum --check --ignore-missing SHA256SUMS
```

You can also verify the detached signature directly on the ISO (`bitcoin-core-node-v1.0.3-core32.1-amd64.iso.asc`):

```sh
gpg --verify bitcoin-core-node-v1.0.3-core32.1-amd64.iso.asc bitcoin-core-node-v1.0.3-core32.1-amd64.iso
```

## Validation and test limits

- **Final commit (`cb760e1`) host and Build 21 ISO checks**: `bash -n build-iso.sh`, `sh -n prepare-image.sh`, `python3 tools/generate-guide.py --check`, `python3 tests/check_core_release.py`, and `QT_QPA_PLATFORM=offscreen python3 -m unittest discover -s tests -p 'test_*.py'` passed (**774 ran, 0 failures, 0 errors, 20 skipped**). Build 21 ISO checks passed (`check_ownership.py` 82 paths, `check_iso_boot_paths.py` 6 references, `check_iso_hardware.py` 42 packages).
- **Hardware acceptance (Build 21)**: Verified by the publisher on physical hardware including WireGuard VPN configuration import without Home status overlap and the polished Node Restore UI and confirmation checkbox flow.
- **Explicit limits**: The earlier 5-scenario QEMU/KVM installation suite passed on Build 7 (`f137a92`) and was not re-run in full on Build 21. Physical T2 Macs, real APFS/macOS preservation, partition resize/move, Secure Boot, and an independent byte-identical rebuild are outside the demonstrated test scope. Apple Silicon / M-series Macs are unsupported. This ISO release does not automatically update existing installed Nodes; back up your wallet/config/chain state before reinstalling.

## Source and evidence

| Asset | Contents |
| --- | --- |
| `bitcoin-core-node-v1.0.3-core32.1-amd64.iso` | Bootable Debian 13 amd64 live + installer ISO (Build 21) |
| `bitcoin-core-node-v1.0.3-source.tar.gz` | Clean deterministic tracked source archive at commit `cb760e1344949b4451fe916293be639a32a6909f` |
| `calamares-3.3.14-1+corenode8luks2-source.tar.gz` | Full Debian source package and native build outputs for Calamares `3.3.14-1+corenode8luks2` |
| `SOURCE-COMMIT.txt`, `SOURCE-PROVENANCE.json`, `BUILD-INFO.json` | Source commit, provenance, and clean Build 21 records |
| `ACCEPTANCE.json`, `TEST-SCOPE-LIMITS.json` | Exact host/hardware test records and explicit scope limits |
| `filesystem.packages`, `NODE-GUIDE.html`, `THIRD_PARTY_NOTICES.md` | Package inventory, bundled Node Guide HTML, and license notices |
| `btcpavao-pgp.asc`, `SHA256SUMS`, `SHA256SUMS.asc`, `bitcoin-core-node-v1.0.3-core32.1-amd64.iso.asc` | Publisher public key, SHA-256 manifest, and verified detached OpenPGP signatures |

Download page: https://btcpavao.com/bitcoin-core/debian-images/
