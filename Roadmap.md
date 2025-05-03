# Netatalk Roadmap

| Feature | Discussion | Release Version |
| -------- | ------- | ------- |
| [Future-proof search backend](https://github.com/Netatalk/netatalk/issues/1224) | For the Spotlight-compatible search backend, we currently use GNOME Tracker (TinySPARQL) which is designed for a desktop environment, and has weak support outside of the Linux ecosystem. | *TBD* |
| [Future-proof CNID backend](https://github.com/Netatalk/netatalk/issues/1177) | Current default CNID backend is built on Berkeley DB. The open source version is long-unmaintained, and the commercial version is long-unsupported. It is effectively obsoleted technology. | *TBD* |
| [Future-proof documentation format](https://github.com/Netatalk/netatalk/issues/1588) | Documentation (manual, man pages) is kept in and older DocBook XSL format, which is practically deprecated, as well as rigid and labor intensive to maintain. | 4.2.0 |
| [Native metadata storage for macOS hosts](https://github.com/Netatalk/netatalk/pull/1813) | Store resource forks natively in the macOS file system as opposed to using "._" AppleDouble files. | 4.1.0 |
| [Integrate the AFP test suite](https://github.com/Netatalk/netatalk/issues/1633) | The AFP test suite has been maintained as a separate project by Netatalk developers since 2002. This is to integrate it with the Netatalk codebase, and get it running in the CI system. | 4.0.2 |
| [Future-proof D-Bus backend](https://github.com/Netatalk/netatalk/issues/666) | We use the dbus-glib library for sending messages from netatalk to D-Bus. This library is long-deprecated, so we need to move to a supported solution. | 4.0.0 |
| [Bring back AppleTalk](https://github.com/Netatalk/netatalk/issues/220) | The AppleTalk transport layer and suite of daemons and tools were removed in 3.0, which caused Netatalk 2.2 to effectively fork off. This is to consolidate Netatalk 3.x and 2.x again. | 4.0.0 |
| [Integrate macipgw](https://github.com/Netatalk/netatalk/issues/1204) | The macipgw MacIP gateway daemon depends on Netatalk's libatalk shared library. The project has been long-unmaintained. Bundling with Netatalk makes a lot of sense. | 4.0.0 |
| [New cryptographic library for DHCAST128](https://github.com/Netatalk/netatalk/issues/358) | OpenSSL 3.x dropped support for 128 modulo size DHCAST keys. We need to find a new library for the DHX UAM (important for pre-OSX clients). | 3.2.0 |
| [Move to a modern build system](https://github.com/Netatalk/netatalk/issues/707) | The Autotools build system is slow, rigid and has proven detrimental to rapid iteration, in particular for trying out new dependent libraries. We have chosen to adopt the Meson build system to address these constraints. | 3.2.0 |
| [Support for macOS hosts](https://github.com/Netatalk/netatalk/issues/281) | The ability to run an Netatalk AFP server on macOS 11 Big Sur and later, Intel and Apple Silicon. | 3.1.15 |

# Earlier Release History

Pre-GitHub era Netatalk timeline of features. (1990 - 2013)

| Feature | Release Version |
| -------- | ------- |
| Spotlight-compatible indexed search | 3.1 |
| MySQL CNID backend | 3.1 |
| AFP 3.4 compliance | 3.1 |
| Samba interoperability | 3.1 |
| Extended Attributes AppleDouble backend | 3.0 |
| Unified afp.conf configuration file | 3.0 |
| `netatalk` service controller daemon | 3.0 |
| AFP 3.3 compliance | 2.2 |
| Filesystem Change Events (FCE) API | 2.2 |
| AFP 3.2 compliance | 2.1 |
| IPv6 support | 2.1 |
| `ad` toolsuite | 2.1 |
| `dbd` CNID backend as default | 2.1 |
| Time Machine-compatible backups | 2.0 |
| AFP 3.0/3.1 compliance | 2.0 |
| `dbd` CNID backend controller daemons | 2.0 |
| CUPS backend for `papd` | 2.0 |
| AppleDouble v2 metadata support | 2.0 |
| UTF-8 filename support | 2.0 |
| Large file support | 2.0 |
| DHX2 UAM | 2.0 |
| Kerberos V UAM | 2.0 |
| Long filename mangling | 1.6 |
| CatalogSearch support | 1.6 |
| `cdb` CNID backend as default | 1.6 |
| Printer authentication in `papd` | 1.5 |
| NetBSD host support | 1.5 |
| AFP 2.2 compliance | ASUN* |
| TCP/IP (AppleShare IP) transport layer | ASUN* |
| Large volume support | ASUN* |
| TCP Wrapper support | ASUN* |
| PAM authentication backend | ASUN* |
| DHX (DHCAST128) UAM | ASUN* |
| RandNum UAMs | ASUN* |
| Apple II ProDOS support | ASUN* |
| FreeBSD host support | 1.4 |
| Solaris host support | 1.4 |
| Linux host support | 1.3 |
| AppleTalk phase 2 support | 1.3 |

\* Constitutes Adrian Sun's fork of Netatalk 1.4 which was merged into mainline Netatalk with v1.5