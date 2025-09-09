# Install Netatalk

At the time of writing, there are experimental [netatalk](https://software.opensuse.org/package/netatalk) packages available for openSUSE that can be sideloaded.

## Build from source

For building and installing from source yourself, for instance to get a newer version, follow the guide below.

### Install dependencies

```shell
zypper in -y bison cracklib-devel dbus-1-devel file flex gawk gcc libacl-devel libavahi-devel libdb-4_8-devel libevent-devel libgcrypt-devel libmariadb-devel libtalloc-devel libtdb-devel libtracker-sparql-3_0-0 meson ninja openldap2-devel pam-devel perl pkg-config systemd systemtap-sdt-devel tcpd-devel tracker
```

### Configure

```shell
meson setup build -Dbuildtype=release -Dwith-appletalk=true -Dwith-dbus-sysconf-path=/usr/share/dbus-1/system.d -Dwith-tests=true
```

### Build

```shell
meson compile -C build
```

### Run integration tests

```shell
meson test -C build
```

### Install

```shell
meson install -C build
```

### Check netatalk capabilities

```shell
netatalk -V
afpd -V
```

### Uninstall

```shell
ninja -C build uninstall
```

## Enabling and Starting

You must run Avahi ahead of Netatalk.

```shell
# systemctl enable avahi-daemon
# systemctl enable netatalk
# systemctl start avahi-daemon
# systemctl start netatalk
```
