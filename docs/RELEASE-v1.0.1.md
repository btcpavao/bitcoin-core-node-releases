# Bitcoin Core Node v1.0.1

Release · Debian 13 · Bitcoin Core 32.1 · amd64

**PGP signatures are published and verified.** Both detached signatures (`SHA256SUMS.asc` and `bitcoin-core-node-v1.0.1-core32.1-amd64.iso.asc`) are signed with publisher key fingerprint `787A 2AAF B0D1 19CA 0522 B2A5 B9C9 9AF8 5788 96D0`.

## What is new in v1.0.1

- **Legacy and raw blockchain folder restore (`76423bf`)**: Unified **Settings → Backup and Restore → Restore** now detects and restores both legacy `chain-backup.json` backups and raw external `blocks/` + `chainstate/` folders created by earlier Bitcoin Core Node versions. Restores preserve `O_NOFOLLOW`/external-mount safety checks, run isolated offline `bitcoind` chain probe validation before activation, handle older Core minor `chain-backup.json` versions, and automatically restart Bitcoin Core after a chain-only restore when Core was previously running. Verified on physical hardware with a full mainnet blockchain restore.
- **Passphrase-free restore of unencrypted backups & installer layout alignment (`acbe1c8`)**: Restoring older unencrypted Node configuration backups no longer prompts for a passphrase unless the backup is encrypted, and Calamares multi-disk selection and Advanced partitioning button/frame geometry are aligned and tested.
- **Crisp high-DPI SVG logos, Settings hover help & refreshed Debian 13 packages (`5ae6a5e`)**: Desktop Bitcoin and Debian logos render cleanly via crisp SVG/DPR scaling, Settings launcher cards display descriptive hover tooltips explaining what each setting configures, and Debian 13 packages are rebuilt against fresh pinned snapshots (`debian/20261218T082744Z`, `debian-security/20261217T215932Z`).

## Download

Download: [bitcoin-core-node-v1.0.1-core32.1-amd64.iso](https://github.com/btcpavao/bitcoin-core-node-releases/releases/download/v1.0.1/bitcoin-core-node-v1.0.1-core32.1-amd64.iso)

- Size: **1,812,643,840 bytes (1.81 GB)**.
- SHA-256: `aa43279da20707a28778e34aed5a97b60e0fd9db4cc392b3806532d2340f1d55`.
- Installer package: `calamares 3.3.14-1+corenode8luks2`.
- Source commit: `76423bf40a58b000c39d66a9d22b2bdd55159b54`.

## Verification and PGP status

Download `SHA256SUMS`, `SHA256SUMS.asc`, and `btcpavao-pgp.asc` from this release beside the ISO, confirm the full publisher fingerprint independently, and verify both the manifest signature and your download:

Expected publisher fingerprint: `787A 2AAF B0D1 19CA 0522 B2A5 B9C9 9AF8 5788 96D0`.

```sh
gpg --import btcpavao-pgp.asc
gpg --fingerprint 787A2AAFB0D119CA0522B2A5B9C99AF8578896D0
gpg --verify SHA256SUMS.asc SHA256SUMS
sha256sum --check --ignore-missing SHA256SUMS
```

You can also verify the detached signature directly on the ISO (`bitcoin-core-node-v1.0.1-core32.1-amd64.iso.asc`):

```sh
gpg --verify bitcoin-core-node-v1.0.1-core32.1-amd64.iso.asc bitcoin-core-node-v1.0.1-core32.1-amd64.iso
```

## Validation and test limits

- **Final commit (`76423bf`) host and Build 14 ISO checks**: `bash -n build-iso.sh`, `sh -n prepare-image.sh`, `python3 tools/generate-guide.py --check`, and `QT_QPA_PLATFORM=offscreen python3 -m unittest discover -s tests -p 'test_*.py'` passed (**759 ran, 0 failures, 0 errors, 20 skipped**). Build 14 ISO checks passed (`check_ownership.py` 82 paths, `check_iso_boot_paths.py` 6 references, `check_iso_hardware.py` 42 packages).
- **Hardware acceptance (Build 14)**: Verified by the publisher on physical hardware including a full mainnet blockchain restore.
- **Explicit limits**: The earlier 5-scenario QEMU/KVM installation suite passed on Build 7 (`f137a92`) and was not re-run in full on Build 14. Physical T2 Macs, real APFS/macOS preservation, partition resize/move, Secure Boot, and an independent byte-identical rebuild are outside the demonstrated test scope. Apple Silicon / M-series Macs are unsupported. This ISO release does not automatically update existing installed Nodes; back up your wallet/config/chain state before reinstalling.

## Source and evidence

| Asset | Contents |
| --- | --- |
| `bitcoin-core-node-v1.0.1-core32.1-amd64.iso` | Bootable Debian 13 amd64 live + installer ISO (Build 14) |
| `bitcoin-core-node-v1.0.1-source.tar.gz` | Clean deterministic tracked source archive at commit `76423bf40a58b000c39d66a9d22b2bdd55159b54` |
| `calamares-3.3.14-1+corenode8luks2-source.tar.gz` | Full Debian source package and native build outputs for Calamares `3.3.14-1+corenode8luks2` |
| `SOURCE-COMMIT.txt`, `SOURCE-PROVENANCE.json`, `BUILD-INFO.json` | Source commit, provenance, and clean Build 14 records |
| `ACCEPTANCE.json`, `TEST-SCOPE-LIMITS.json` | Exact host/hardware test records and explicit scope limits |
| `filesystem.packages`, `NODE-GUIDE.html`, `THIRD_PARTY_NOTICES.md` | Package inventory, bundled Node Guide HTML, and license notices |
| `btcpavao-pgp.asc`, `SHA256SUMS`, `SHA256SUMS.asc`, `bitcoin-core-node-v1.0.1-core32.1-amd64.iso.asc` | Publisher public key, SHA-256 manifest, and verified detached OpenPGP signatures |

Download page: https://btcpavao.com/bitcoin-core/debian-images/
