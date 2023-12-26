Tested on [Solaris 10 (1/13)](https://www.oracle.com/solaris/solaris10/downloads/solaris10-get-jsp-downloads.html)

# Prep work

Install the [OpenCSW](https://www.opencsw.org/manual/for-administrators/getting-started.html) repository and package manager.

Add paths to development tool dirs to the PATH variable, e.g. by adding this line to .profile

```
PATH=$PATH:/usr/ccs/bin:/usr/sfw/bin:/opt/csw/bin
```

# Install required packages

```
pkgutil -y -i git libtool automake autoconf pkgconfig gcc5core berkeleydb48_devel libgcrypt_dev libevent_dev
```

# Configure and compile

```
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


== Starting ==

Start Netatalk.
```
# svcadm enable svc:/network/netatalk:default
```
