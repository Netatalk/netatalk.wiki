# Netatalk Roadmap

| Feature | Discussion | Release Version |
| -------- | ------- | ------- |
| [UAM with strong cryptography](https://github.com/Netatalk/netatalk/issues/2475) | The strongest AFP UAM, DHX2, was introduced in 2002 and uses CAST128 cryptography that can no longer be considered secure. This is to propose and design a new secure UAM for AFP. | *TBD* |
| [Future-proof search backend](https://github.com/Netatalk/netatalk/issues/1224) | For the Spotlight-compatible search backend, we currently use GNOME Localsearch (TinySPARQL) which is designed for a desktop environment with heavy dependencies not really appropriate for a server application. It also has weak support outside of the Linux ecosystem. | *TBD* |
| [ARC cache](https://github.com/Netatalk/netatalk/issues/2642) | afpd is currently using LRU cache which is stable but conservative; ARC cache has a proven performance boost albeit at a memory cost | 4.5.0 | 
| [Directory cache optimization](https://github.com/Netatalk/netatalk/pull/2447) | Add probabilistic validation for dramatic I/O reduction | 4.4.0 |
| [SQLite CNID backend](https://github.com/Netatalk/netatalk/issues/1177) | The long-time primary CNID backend *dbd* (*Database Daemon*) is built on Berkeley DB. The open source version of this database software is long-unmaintained, and the commercial version is long-unsupported. SQLite is a performant and reliable embedded database technology that would offer equal speed and ease of use. | 4.3.0 |
| [Future-proof documentation format](https://github.com/Netatalk/netatalk/issues/1588) | Documentation (manual, man pages) were kept in an older deprecated DocBook XSL format, as well as rigid and labor intensive to maintain. We moved to Markdown (CommonMark) as the source format of our documentation. | 4.2.0 |
| [Native metadata storage for macOS hosts](https://github.com/Netatalk/netatalk/pull/1813) | Store resource forks natively in the macOS file system as opposed to using "._" AppleDouble files. | 4.1.0 |
| [Integrate the AFP test suite](https://github.com/Netatalk/netatalk/issues/1633) | The AFP test suite has been maintained as a separate project by Netatalk developers since 2002. This is to integrate it with the Netatalk codebase, and get it running in the CI system. | 4.0.2 |
| [Future-proof D-Bus backend](https://github.com/Netatalk/netatalk/issues/666) | We use the dbus-glib library for sending messages from netatalk to D-Bus. This library is long-deprecated, so we moved to GLib GIO. | 4.0.0 |
| [Bring back AppleTalk](https://github.com/Netatalk/netatalk/issues/220) | The AppleTalk transport layer and suite of daemons and tools were removed in 3.0, which caused Netatalk 2.2 to effectively fork off. This is to consolidate Netatalk 3.x and 2.x again. | 4.0.0 |
| [Integrate macipgw](https://github.com/Netatalk/netatalk/issues/1204) | The macipgw MacIP gateway daemon depends on Netatalk's libatalk shared library. The project has been long-unmaintained. Bundling with Netatalk makes a lot of sense. | 4.0.0 |
| [New cryptographic library for DHCAST128](https://github.com/Netatalk/netatalk/issues/358) | OpenSSL 3.x dropped support for 128 modulo size DHCAST keys. We need to find a new library for the DHX UAM (important for pre-OSX clients). | 3.2.0 |
| [Move to a modern build system](https://github.com/Netatalk/netatalk/issues/707) | The Autotools build system is slow, rigid and has proven detrimental to rapid iteration, in particular for trying out new dependent libraries. We have chosen to adopt the Meson build system to address these constraints. | 3.2.0 |
| [Support for macOS hosts](https://github.com/Netatalk/netatalk/issues/281) | The ability to run an Netatalk AFP server on macOS 11 Big Sur and later, Intel and Apple Silicon. | 3.1.15 |

# Earlier Release History

Pre-GitHub era Netatalk timeline of features. (1990 - 2013)

3.1

* Spotlight-compatible indexed search
* MySQL CNID backend
* AFP 3.4 compliance
* Samba interoperability

3.0

* Filesystem Extended Attributes metadata backend
* Unified afp.conf configuration file
* **netatalk** service controller daemon
* **afpstats** utility

2.2

* AFP 3.3 compliance
* Filesystem Change Events (FCE) API
* Zeroconf service discovery

2.1

* AFP 3.2 compliance
* IPv6 support
* **ad** toolsuite
* **dbd** CNID backend as default

2.0

* Time Machine-compatible backups
* AFP 3.0/3.1 compliance
* **dbd** CNID backend controller daemons
* CUPS backend for **papd**
* AppleDouble v2 metadata support
* UTF-8 filename support
* Large file support
* DHX2 UAM
* Kerberos V UAM

1.6

* Long filename mangling
* CatalogSearch support
* **cdb** CNID backend as default

1.5

* Printer authentication in **papd**
* NetBSD host support

1.4b2+asun*

* AFP 2.2 compliance
* TCP/IP (AppleShare IP) transport layer
* Large volume support
* TCP Wrapper support
* PAM authentication backend
* DHX (DHCAST128) UAM
* RandNum UAMs
* Apple II ProDOS support

1.4

* FreeBSD host support
* Solaris host support

1.3

* Linux host support
* AppleTalk phase 2 support
* ClearTxt UAM

\* Adrian Sun's fork of Netatalk which was merged into mainline Netatalk with v1.5