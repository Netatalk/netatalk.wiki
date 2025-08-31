# Install Netatalk

The unofficial OpenCSW package repository for Solaris distributes a [netatalk](https://www.opencsw.org/packages/CSWnetatalk/) binary package that can be installed through their package manager.
This repo is useful in particular for older versions of Solaris, for instance Solaris 10.

For building and installing from source yourself, for instance to get a newer version, follow the guides linked here.

- **[Installation Quick Start](https://netatalk.io/install)**
- **[Compile Netatalk from Source](https://netatalk.io/compilation)**

## Prep work

The Solaris system will need to get the very latest package updates from Oracle in order to build contemporary Netatalk.

First, run a full system update.

```shell
pkg update --accept
```

If needed, manually install the latest SRU for Solaris 11.

If you're running something earlier than 11.4.81 CBE, you may need to [configure mDNS](https://docs.oracle.com/cd/E23824_01/html/821-1455/dnsref-51.html) in order for Zeroconf to work properly. As of 11.4.81 CBE, Solaris has discarded mDNS in favor of Avahi.

## Meson build system

The base image of Solaris 11.4 comes with Meson v0.59.2 which is too old for Netatalk.
If you upgrade to [Oracle Solaris 11.4.81 CBE](https://blogs.oracle.com/solaris/post/whats-new-in-the-oracle-solaris-11481-cbe-release)
you will get a recent enough version of Meson.

However, if you're stuck on an older Solaris system that cannot be upgraded, uninstall the stock Meson and install the one distributed by Python pip instead.

```shell
# pkg uninstall meson
# pkg update --accept
# pip install meson
```

# Solaris 10

Tested on [Solaris 10 (1/13)](https://www.oracle.com/solaris/solaris10/downloads/solaris10-get-jsp-downloads.html)

Note that the [last version known to work well on Solaris 10](https://github.com/Netatalk/netatalk/discussions/629) is 3.1.8. You can get a pre-built package of this version from [OpenCSW](https://www.opencsw.org/packages/netatalk/).

Below follows instructions for building the software from scratch, if you so prefer.

## Prep work

Install the [OpenCSW](https://www.opencsw.org/manual/for-administrators/getting-started.html) repository and package manager.

Add paths to development tool dirs to the PATH variable, e.g. by adding this line to .profile

```shell
PATH=$PATH:/usr/ccs/bin:/usr/sfw/bin:/opt/csw/bin
```

## Install netatalk package

To install the prebuilt binary package for netatalk, do:

```shell
pkgutil -y -i netatalk
```

## Build from source

These instructions are for building netatalk from scratch.

### Install required packages

```shell
pkgutil -y -i git libtool automake autoconf pkgconfig gcc5core berkeleydb48_devel libgcrypt_dev libevent_dev
```

### Configure and build

```shell
./bootstrap
env PKG_CONFIG_PATH=/opt/csw/lib/pkgconfig ./configure \
	--with-init-style=solaris \
	--with-libgcrypt-dir=/opt/csw \
	--with-pam-confdir=/etc/pam.d \
	--with-bdb=/opt/csw/bdb48 \
	--with-mysql-config=no
make
make install
```

## Starting and stopping

Start Netatalk.

```shell
svcadm enable svc:/network/netatalk:default
```

Stop Netatalk.

```
svcadm disable svc:/network/netatalk:default
```
