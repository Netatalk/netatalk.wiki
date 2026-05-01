# Install Netatalk

[netatalk](https://launchpad.net/ubuntu/+source/netatalk) is distributed as a binary package in Ubuntu. You can use `apt` to install it.

Ex. (with root privileges)

```shell
apt install netatalk
```

For building and installing from source yourself, for instance to get a newer version, follow the guides linked here.

- **[Installation Quick Start](https://netatalk.io/install)**
- **[Compile Netatalk from Source](https://netatalk.io/compilation)**

## Enabling and Starting

The systemd unit file is `/lib/systemd/system/netatalk.service`.

To get Zeroconf service discovery functionality, you must run Avahi ahead of Netatalk, if not started on boot by default.

```shell
$ sudo systemctl enable avahi-daemon
$ sudo systemctl enable netatalk
$ sudo systemctl start avahi-daemon
$ sudo systemctl start netatalk
```

To get AppleTalk transport layer functionality, you must run atalkd ahead of Netatalk.


```shell
$ sudo systemctl enable atalkd
$ sudo systemctl enable netatalk
$ sudo systemctl start atalkd
$ sudo systemctl start netatalk
```
