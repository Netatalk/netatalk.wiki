# Recommended packages
When compiling Netatalk from scratch, you will need to install a number of required and optional packages to get a fully functional installation.

This page is intended to serve as a companion to the [Installation chapter](https://netatalk.sourceforge.io/3.1/htmldocs/installation.html) ([2.2](https://netatalk.sourceforge.io/2.2/htmldocs/installation.html)) of the Netatalk manual. Distros come and go and package names change, so this kind of fluid documentation is more suited for a wiki.

## Debian Linux
**For Debian Linux (and derivates), there is an [automated installation script](https://github.com/rdmark/Netatalk-2.x/blob/branch-netatalk-2-x/contrib/shell_utils/debian_install.sh) that configures and installs the universal Netatalk setup described below.**

```
$ apt install libssl-dev libdb-dev autotools-dev automake libtool libtool-bin pkg-config libevent-dev
```

For *papd* printer server support, install CUPS packages. (netatalk2 only)
```
$ apt install libcups2-dev cups
```

For Zeroconf (Bonjour) service discovery in Mac OS X 10.2 or later, install Avahi packages.
```
$ apt install libavahi-client-dev
```

For DHX2 authentication support, required for Mac OS X 10.2 or later, install libgcrypt.
```
$ apt install libgcrypt20-dev
```

To use the TCP wrapper install tcpd.
```
$ apt install tcpd
```

To enable afpstats support, install libdbus. (netatalk3 only)
```
$ apt install libdbus-1-dev libdbus-glib-1-dev
```

To enable Spotlight, install tracker and libdbus (above). (netatalk3 only)
```
$ apt install tracker libtracker-sparql-X.Y-dev
```

## Fedora Server
```
$ dnf install openssl-devel libgcrypt-devel libdb-devel automake libtool avahi-devel cups-devel
```

For the asip-status.pl script
```
$ dnf install perl-IO-Socket-IP perl-IO-Socket-INET6
```

## OmniOSce
**Note:** These packages may apply also to other OpenSolaris / Illumos distros.

```
$ pkg install git libtool automake gcc7 bdb
```

To bootstrap:

```
$ pkg install pkg-config
```

## FreeBSD

To bootstrap:
```
$ pkg install pkgconf autoconf libtool automake
```

To build:
```
$ pkg install libgcrypt db5 libevent
```

Zeroconf support:
```
$ pkg install avahi
```