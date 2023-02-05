This page contains notes on configuring and installing Netatalk on [OmniOS Community Edition](https://omnios.org). 

They may apply on other OpenSolaris derivatives, or even on Solaris itself.

# Prepare environment
A git client as well as the autotools, gcc compiler and Berkeley DB are needed.

```
pkg install git libtool automake gcc7 bdb
```

# Configure and compile
Here we assume a bootstrapped tarball release is used, so we skip the bootstrap step

```
./configure --with-bdb=/opt/ooce
make all
```

# PAM support
TODO: Configuration in `/etc/pam.conf` is required

# [2.2] AppleTalk kernel module
TODO: Build the module in `sys/solaris`