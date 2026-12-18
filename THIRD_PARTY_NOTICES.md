# Third-party notices

Bitcoin Core Node is an independent BTC Pavao image combining separately licensed software, including Debian GNU/Linux, Bitcoin Core, Calamares, KeePassXC, GnuPG, Qt, Xfce/Thunar, LightDM and its GTK greeter, NetworkManager, systemd, Openbox and other packages.

Each package retains its upstream authors and applicable licenses. Debian package license metadata is available in the installed image under `/usr/share/doc/<package>/copyright`; see the release's `filesystem.packages` for the installed package list. Bitcoin Core is distributed under its upstream MIT license. The source archive, individual source headers and package copyright files describe the applicable terms for other components.

## Calamares installer source for v1.0.0

The image contains `calamares 3.3.14-1+corenode8luks2`. The carried Calamares installer modifications include GPL-3.0-or-later source headers; the source tree and Debian copyright file retain the applicable notices and license terms for the covered files.

The release asset `calamares-3.3.14-1+corenode8luks2-source.tar.gz` contains the original Debian source package (`calamares_3.3.14-1`), the full `calamares_3.3.14-1+corenode8luks2` Debian source package produced via `dpkg-buildpackage` inside the clean chroot builder, and its native UI/build artifacts.

The Node source asset `bitcoin-core-node-v1.0.0-source.tar.gz` also contains the installer sources, build scripts and regression tests. See [the v1.0.0 source and evidence record](https://github.com/btcpavao/bitcoin-core-node-releases/blob/v1.0.0/docs/RELEASE-v1.0.0.md#source-and-evidence) for the identities of these materials and the limits of the demonstrated build.

## Project-local materials

These notices do not relicense third-party code or its covered modifications. Their existing licenses continue to apply. Original Bitcoin Core Node integration code, build configuration, tools, tests and documentation authored for this project are licensed under the MIT License with the scope-of-grant preamble in the source repository's root `LICENSE` file; file-level and upstream GPL-3.0-or-later / MIT notices take precedence over that general grant.
