Netatalk roadmap, and past version history.

$${\color{green} Green}$$ version number indicates delivered feature, while $${\color{yellow} yellow}$$ means planned feature.

| Feature | Discussion | Release Version |
| -------- | ------- | ------- |
| [Future-proof search backend](https://github.com/Netatalk/netatalk/issues/1224) | For the Spotlight-compatible search backend, we currently use GNOME Tracker (TinySPARQL) which is designed for a desktop environment, and has weak support outside of the Linux ecosystem. | $${\color{yellow} 4.2}$$ |
| [Future-proof CNID backend](https://github.com/Netatalk/netatalk/issues/1177) | Current default CNID backend is built on Berkeley DB. The open source version is long-unmaintained, and the commercial version is long-unsupported. | $${\color{yellow} 4.1}$$ |
| [Future-proof D-Bus backend](https://github.com/Netatalk/netatalk/issues/666) | We use the dbus-glib library for sending messages from netatalk to D-Bus. This library is long-deprecated, so we need to move to a supported solution. | $${\color{green} 4.0}$$ |
| [Bring back AppleTalk](https://github.com/Netatalk/netatalk/issues/220) | The AppleTalk transport layer and suite of daemons and tools were removed in 3.0, which caused Netatalk 2.2 to effectively fork off. This is to consolidate Netatalk 3.x and 2.x again. | $${\color{green} 4.0}$$ |
| [Integrate macipgw](https://github.com/Netatalk/netatalk/issues/1204) | The macipgw MacIP gateway daemon depends on Netatalk's libatalk shared library. The project has been long-unmaintained. Bundling with Netatalk makes a lot of sense. | $${\color{green} 4.0}$$ |
| [New cryptographic library for DHCAST128](https://github.com/Netatalk/netatalk/issues/358) | OpenSSL 3.x dropped support for 128 modulo size DHCAST keys. We need to find a new library for the DHX UAM (important for pre-OSX clients). | $${\color{green} 3.2}$$ |
| [Move to a modern build system](https://github.com/Netatalk/netatalk/issues/707) | The Autotools build system is slow, rigid and has proven detrimental to rapid iteration, in particular for trying out new dependent libraries. We have chosen to adopt the Meson build system. | $${\color{green} 3.2}$$ |

# Earlier release history

SourceForge era Netatalk timeline of features.

| Feature | Release Version |
| -------- | ------- |
| Spotlight-compatible search | $${\color{green} 3.1}$$ |
| MySQL CNID backend | $${\color{green} 3.1}$$ |
| AFP 3.4 compliance | $${\color{green} 3.1}$$ |
| Extended Attributes AppleDouble backend | $${\color{green} 3.0}$$ |
| Unified afp.conf configuration file | $${\color{green} 3.0}$$ |
| `netatalk` service controller daemon | $${\color{green} 3.0}$$ |
| AFP 3.3 compliance | $${\color{green} 2.2}$$ |
| FCE events | $${\color{green} 2.2}$$ |
| AFP 3.2 compliance | $${\color{green} 2.1}$$ |
| IPv6 support | $${\color{green} 2.1}$$ |
| `ad` toolsuite | $${\color{green} 2.1}$$ |
| `dbd` CNID backend as default | $${\color{green} 2.1}$$ |
| Time Machine-compatible backups | $${\color{green} 2.0}$$ |
| AFP 3.0/3.1 compliance | $${\color{green} 2.0}$$ |
| `dbd` CNID backend controller daemons | $${\color{green} 2.0}$$ |
| CUPS backend for `papd` | $${\color{green} 2.0}$$ |
| AppleDouble v2 metadata support | $${\color{green} 2.0}$$ |
| UTF-8 filename support | $${\color{green} 2.0}$$ |
| Large file support | $${\color{green} 2.0}$$ |
| Kerberos V UAM | $${\color{green} 2.0}$$ |
| Long filename mangling | $${\color{green} 1.6}$$ |
| CatalogSearch support | $${\color{green} 1.6}$$ |
| `cdb` CNID backend as default | $${\color{green} 1.6}$$ |
| AppleShare IP (DSI) transport layer | $${\color{green} 1.5}$$ |