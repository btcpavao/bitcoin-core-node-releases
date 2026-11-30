# Third-party notices

Bitcoin Core Node is an independent BTC Pavao image combining separately licensed software, including Debian GNU/Linux, Bitcoin Core, Calamares, KeePassXC, GnuPG, Qt, Xfce/Thunar, LightDM and its GTK greeter, NetworkManager, systemd, Openbox and other packages.

Each package retains its upstream authors and applicable licenses. Debian package license metadata is available in the installed image under `/usr/share/doc/<package>/copyright`; see the release's `filesystem.packages` for the installed package list. Bitcoin Core is distributed under its upstream MIT license. The source archive, individual source headers and package copyright files describe the applicable terms for other components.

## Calamares installer source for RC5

The image contains `calamares 3.3.14-1+corenode7focusfix1`. The carried Calamares installer modifications include GPL-3.0-or-later source headers; the source tree and Debian copyright file retain the applicable notices and license terms for the covered files.

The release asset `calamares-3.3.14-1+corenode7focusfix1-source.tar.gz` contains the original published RC4 Debian source package, the full applied source tree used for the native-module correction, the exact focus patch and the native configure/build/ABI records. The original Debian source includes its `.dsc`, upstream source archive and Debian packaging archive. The derivative bundle describes a targeted native-module rebuild and package derivation; it does not represent a newly produced `corenode7focusfix1` Debian `.dsc` or a full `dpkg-buildpackage` build.

The Node source asset `bitcoin-core-node-v0.1.0-rc.5-source.tar.gz` also contains the installer sources, build scripts and regression tests. The recipe and validation archive preserves the package, rootfs and ISO derivation scripts and their verification records. See [the RC5 source and evidence record](https://github.com/btcpavao/bitcoin-core-node-releases/blob/v0.1.0-rc.5/docs/RELEASE-v0.1.0-rc.5.md#source-and-evidence) for the identities of these materials and the limits of the demonstrated build.

## Project-local materials

These notices do not relicense third-party code or its covered modifications. Their existing licenses continue to apply. A separate single project-wide license has not been specified for all remaining Node-specific files. Publication of the source snapshot does not itself create new blanket licensing terms; review the applicable file and package notices.
