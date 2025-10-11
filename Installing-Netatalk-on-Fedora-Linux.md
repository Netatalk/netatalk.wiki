# Install the latest Netatalk

The easiest way to get Netatalk on Fedora is to install the [netatalk](https://src.fedoraproject.org/rpms/netatalk) RPM package with `dnf`.

```shell
sudo dnf install --assumeyes netatalk
```

For building and installing from source yourself, for instance to get a newer version, follow the guides linked here.

- **[Installation Quick Start](https://netatalk.io/install)**
- **[Compile Netatalk from Source](https://netatalk.io/compilation)**

## AppleTalk

If you want to use Netatalk as an AppleTalk server, you may need to install the *kernel-modules-extra* subpackage if not already present on your system.

Then you need to remove Fedora's default blacklist of the *appletalk* kernel module.
This can be achieved by editing the following file and commenting out the line that says "blacklist appletalk".

```
/etc/modprobe.d/appletalk-blacklist.conf
```

This will allow Fedora to load the *appletalk* kernel module.

Note: Do *not* delete this file. The system will simply recreate it at a later point.

## Known issues

If you did an in-place upgrade from Fedora 40 to 41, you may have to update your PAM configuration to avoid an authentication error. See [issue#1807](https://github.com/Netatalk/netatalk/issues/1807) for further details.

On older versions of Red Hat, you may also need to install the glibc-devel
package to be able to compile Netatalk correctly.

## Enabling and Starting

```shell
# systemctl enable netatalk
# systemctl start netatalk
```
