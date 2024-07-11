# See Also

- **[Compile Netatalk from Source: NetBSD](https://netatalk.io/oldstable/htmldocs/compile#build-netbsd)** in the Manual
- **[INSTALL.md](https://github.com/Netatalk/netatalk/blob/branch-netatalk-2-4/INSTALL.md)** in the source tree

# Introduction

NetBSD is one out of a handful of distributions that still actively maintain an AppleTalk kernel module.

Additionally, it has an up-to-date [Netatalk 2.x package](https://pkgsrc.se/net/netatalk22) in the pkgsrc repository that works out of the box.

# Required packages

Before starting, make sure you have a [working pkgsrc environment](http://www.netbsd.org/docs/misc/index.html#package-management). 

Install the packages that netatalk22 depends on:

```
pkg_add \
  git \
  mozilla-rootcerts-openssl \
  gcc13 \
  autoconf \
  libtool \
  pkg-config \
  db5 \
  libgcrypt \
  libressl \
  gmake \
  cups \
  cracklib
```

Install netatalk22 itself:

```
pkg_add netatalk22
```

# Configuration

When building netatalk from source code, make sure to enable the NetBSD init script with `--enable-netbsd` or equivalent.

Once installed, you can control the netatalk service as [any other NetBSD service](https://www.netbsd.org/docs/guide/en/chap-rc.html).

If needed, copy the installed netatalk initscripts to the `/etc/rc.d` directory.