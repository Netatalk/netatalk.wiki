Tested on [Solaris 10 (1/13)](https://www.oracle.com/solaris/solaris10/downloads/solaris10-get-jsp-downloads.html)

# Prep work

Install the [OpenCSW](https://www.opencsw.org/manual/for-administrators/getting-started.html) repository and package manager.

Add `/opt/csw/bin` to the PATH variable, e.g. by adding this line to .profile

```
PATH=$PATH:/opt/csw/bin
```

# Install required packages

```
pkgutil -y -i git libtool automake autoconf pkgconfig gcc5core berkeleydb48_devel
```

# Configure and compile

```
./bootstrap
./configure --with-init-style=solaris
make
```