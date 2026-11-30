# Bitcoin Core Node v0.1.0-rc.5

Release candidate · Debian 13 · Bitcoin Core 32.1 · amd64

**PGP signatures are pending owner signing.** `SHA256SUMS` records the exact release files. The detached signatures for the checksum list and ISO will be added after they have been signed and verified.

## Installer keyboard-focus correction

This release fixes an Advanced partitioning interaction that could display a whole-disk erase warning after editing just one partition. During the previous refresh, the selected row could be cleared and keyboard focus could move from the disabled Edit control to Erase selected disk. Pressing Space could then activate that separate erase action while the table still correctly showed only the selected root partition for formatting.

The corrected editor retains a surviving partition by its device, path and sector boundaries. After the Edit dialog closes, focus returns to the partition list. A subsequent Space does not accidentally open the whole-disk erase warning. The explicit Erase action remains keyboard-accessible and its warning still defaults to Cancel.

Partition formatting, EFI reuse, Review and the independent checks before disk writes retain their existing behavior. Advanced installation uses an existing selected root partition or suitable unallocated space. It does not shrink or move existing partitions. Install to disk remains an explicit whole-disk erase operation.

## Download

Download: [bitcoin-core-node-v0.1.0-rc.5-core32.1-amd64.iso](https://github.com/btcpavao/bitcoin-core-node-releases/releases/download/v0.1.0-rc.5/bitcoin-core-node-v0.1.0-rc.5-core32.1-amd64.iso)

- Size: **1,800,142,848 bytes**.
- SHA-256: `57986619b80e490311e770a23fe761f8193f41fafc2a8f875620c2b826804f58`.
- Installer package: `calamares 3.3.14-1+corenode7focusfix1`.
- Embedded build ID: `20261129T163418Z-focusfix-test1`.

RC5 promotes the exact approved `focusfix-test.1` image without rebuilding it. The download filename has the RC5 release name; its existing embedded local-test build identity and dated provenance remain intact. `SOURCE-PROVENANCE.json` records this promotion separately from the original build.

## Verification and PGP status

**Owner signing is pending.** `SHA256SUMS.asc` and the direct ISO signature will be added after signing and verification. Until then, comparing checksums establishes agreement with the published manifest, without OpenPGP authentication.

Expected publisher fingerprint: `787A 2AAF B0D1 19CA 0522 B2A5 B9C9 9AF8 5788 96D0`.

Download `SHA256SUMS` beside the ISO and run:

```sh
sha256sum --check --ignore-missing SHA256SUMS
```

After the signatures are available and the fingerprint has been confirmed independently, download `SHA256SUMS.asc` and `btcpavao-pgp.asc` from the same release and run:

```sh
gpg --import btcpavao-pgp.asc
gpg --fingerprint 787A2AAFB0D119CA0522B2A5B9C99AF8578896D0
gpg --verify SHA256SUMS.asc SHA256SUMS
sha256sum --check --ignore-missing SHA256SUMS
```

The planned separate ISO signature is `bitcoin-core-node-v0.1.0-rc.5-core32.1-amd64.iso.asc`. It is verified with:

```sh
gpg --verify bitcoin-core-node-v0.1.0-rc.5-core32.1-amd64.iso.asc bitcoin-core-node-v0.1.0-rc.5-core32.1-amd64.iso
```

## Validation of these exact ISO bytes

On 30 November 2026, the image completed a full Advanced installation in a disposable QEMU/KVM UEFI VM on ThinkCentre. The VM used an existing 512 MiB EFI partition, a real 2 GiB ext4 TEST-DATA partition and an existing approximately 61.5 GiB BTCNODE root partition.

The observed Edit → Format → OK → Space sequence retained BTCNODE and opened no erase warning. Review showed EFI reuse without formatting, TEST-DATA unchanged, and only BTCNODE formatted for installation. The installation completed successfully. A separate VM start with the ISO detached booted the installed Node desktop, and the mounted root and EFI identities matched the intended partitions.

After clean shutdown, all 11 stopped-disk verification checks passed. The complete 2 GiB TEST-DATA partition retained its original SHA-256, and all three test files retained their contents. GPT geometry and partition identities were unchanged. The original EFI file and filesystem identity were preserved while the Node bootloader and guarded installation record were added.

Retained earlier checks include nine native focus-regression cases, the original RC4 negative control, native UI/Review checks, 43 install-plan policy tests, native compilation/ABI checks, full rootfs content/metadata comparison and ISO boot/checksum checks. The earlier focus-only VM test recorded zero disk writes. Its APFS-labelled fixture used a synthetic probe header. Each record retains its own date and test scope.

## Source and evidence

The frozen release source is commit `f6d66307bbe46a95886168f6e1c636d3fcbb1d97`, recorded in `SOURCE-COMMIT.txt`. Its archive, `bitcoin-core-node-v0.1.0-rc.5-source.tar.gz`, is 2,174,193 bytes with SHA-256 `18e6226a76a4d52f5a0b0c5468023fbfced6c300479fbb7aadeff0a6a08bc721`.

This release snapshot follows the tested build. Its seven focus-fix code/test/documentation paths match the tested source, and its current-history records describe the later test and release preparation. The original fix commit `2deba81c9749a1a12b9fa63f95d1ad6ea40883a4` and original archived source snapshot `9e48f03c1e80cd6b6eeaa2c4c902ec406ed4bc08` remain separate build-provenance identities in the retained records.

| Asset | Contents |
| --- | --- |
| `bitcoin-core-node-v0.1.0-rc.5-source.tar.gz` | Frozen tracked Node source, installer correction and tests, with the updated development history. |
| `calamares-3.3.14-1+corenode7focusfix1-source.tar.gz` | Original RC4 Debian source package, exact applied native source tree, focus patch, build configuration and native ABI records. |
| `bitcoin-core-node-v0.1.0-rc.5-recipe-and-validation.tar.gz` | Actual package/rootfs/ISO derivation scripts, original build and focus-only evidence, and the later ThinkCentre full-installation records, screenshots and verifier scripts. |
| `SOURCE-PROVENANCE.json`, `BUILD-INFO.json`, `ACCEPTANCE.json`, `TEST-SCOPE-LIMITS.json` | Build, release and test identities and their separate scopes. |
| `filesystem.packages`, `THIRD_PARTY_NOTICES.md`, `NODE-GUIDE.html` | Installed package inventory, notices and the bundled guide. |

The recipe and validation archive has SHA-256 `b04b50241a7ca3611540171c548c5d832833bc60dafc5d76ad1680fde00d892f` and is 7,897,721 bytes. Its per-file manifest identifies the original evidence members; retained test records and screenshots are unchanged. The Calamares bundle supplies the original RC4 Debian `.dsc` and source inputs plus the actual applied tree. It does not claim a new derivative `.dsc` was produced.

The partition module was rebuilt from the corresponding source with matching Debian compiler configuration and checked against the original RC4 Calamares core libraries. The derivative `.deb` retained the other verified RC4 package files. A real `dpkg` installation in a disposable guest supplied the package database changes; a metadata-preserving SquashFS update and hybrid ISO replay produced the image.

This was a targeted native-module rebuild and package derivation, not a full Debian `dpkg-buildpackage` rebuild. An independent byte-identical rebuild of the final ISO has not been demonstrated. Normal and T2 kernel/initrd/EFI payloads were preserved from RC4; this correction introduces no new hardware-acceptance claim.

Release assets include the Node source snapshot, original and applied native source with build records, recipe and validation archive, package inventory, source/build provenance, acceptance and test-limit records, notices, public signing key and checksums. Original build records remain unchanged, including their historical LOCAL TEST ONLY/publication-none labels; the new promotion and acceptance records provide the current release status.

## Test limits

Physical T2 Macs and preservation of real APFS/macOS data still require testing on that hardware. This release's new validation does not cover partition shrinking or moving, Secure Boot, BIOS installation, networking or blockchain synchronization. This ISO replacement does not update existing installed Nodes automatically.

[Download page](https://btcpavao.com/en/bitcoin-core/debian-images/) · [Previous signed RC4 release](https://github.com/btcpavao/bitcoin-core-node-releases/releases/tag/v0.1.0-rc.4)
