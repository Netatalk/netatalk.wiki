# AppleTalk Networking

This document describes using Netatalk with [AppleTalk](https://en.wikipedia.org/wiki/AppleTalk) networking.

Netatalk supplies two different types of AFP servers and both can run at the same time.
Classic AFP requires running both **afpd** and **atalkd**, while AFP over TCP only requires running **afpd**.

Classic AFP (or AFP over DDP) depends on an AppleTalk network stack, typically provided by the host OS kernel.

A userland AppleTalk network stack is considered feasible and is known to have been prototyped,
but no complete implementation is known to the netatalk project at the time of writing.

# AppleTalk Kernel Module

Netatalk relies on AppleTalk support in the kernel to make use of the DDP transport layer.
The ```atalkd``` daemon will attempt to dynamically load the kernel module if not detected,
and errors out with the following message if all attempts fail:

```
Address family not supported by protocol
```

At the time of writing, Linux and NetBSD are known to have actively maintained AppleTalk kernel modules.
Many major Linux distros, such as Alpine, Debian, and Ubuntu, ship with the AppleTalk module enabled out of the box.

Other distros, notably Fedora and other Red Hat derivatives, ship it as an optional kernel module,
and may have an active blacklisting in the default configuration that needs to be disabled first.
See the [[Installing Netatalk on Fedora Linux]] guide for more info.

## Linux

To check if your kernel has AppleTalk support, first start the ```atalkd``` daemon, then issue this command and inspect the output:

```
$ lsmod | grep appletalk
```

If no ```appletalk``` module is detected, you have the option of compiling a new kernel with AppleTalk networking enabled.

In the *menuconfig* structure, you can find the module under:

```
Networking support ---> Networking options ---> Appletalk protocol support
```

Some default distribution kernels have already compiled Appletalk DDP
as a module, you may have to edit your /etc/modules.conf to include:
"alias net-pf-5 appletalk ".

Note: check your distribution documentation about editing
/etc/modules.conf.

For more complete information about the Linux kernel see the
[Kernel-HOWTO](http://www.linuxdoc.org/HOWTO/Kernel-HOWTO.html).

A note for Red Hat users: You may need to install the glibc-devel
package to be able to compile Netatalk correctly.

### Broadcast packets handling issue

The module in Linux kernel v6.8 and earlier has a known bug with multi-interface routing. In short, the bug will cause `atalkd` to send responses on the first socket listening on port 6 that it finds, regardless of which interface packets originated from. This may lead to devices on the network not consistently showing up in the Chooser on Mac clients on the same network. E.g. appearing and then disappearing. 

There is a [patch](https://gist.github.com/VinDuv/4db433b6dce39d51a5b7847ee749b2a4) for this bug available that you can apply if this affects you. The patch has been [accepted into the Linux kernel](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=2e82a58d6c0797092eabe7ba66a532c11548047f) and is included as of v6.9.

## NetBSD

Kernel support for AppleTalk appeared in NetBSD 1.3 in April 1997.
See the [NetBSD 1.3 release notes](http://www.netbsd.org/changes/changes-1.3.html)

The NetBSD kernel comes with an AppleTalk kernel module, confusingly named *netatalk*, located under *sys/netatalk* in the kernel source tree.

The AppleTalk kernel module is available in NetBSD's default configuration, and should work with *atalkd* out of the box.

## Other BSDs

Kernel support for AppleTalk appears in FreeBSD 2.2-current
dated after 12 September 1996, as well as OpenBSD 2.2,
or openbsd-current dated after Aug 1, 1997.

However, both distributions deprecated AppleTalk in the 2010s.
You can still run Netatalk as an AFP over TCP server on any
BSD-derived operating system.

## Solaris

Older versions of Netatalk (until v2.3) distributed code for a Solaris STREAMS module that implemented AppleTalk,
located under `sys/solaris` in the netatalk source tree.
It was written for the SPARC architecture only.

## Generic

If you would like AppleTalk support on another operating system,
you will need either need a kernel module for your operating system,
or a userland AppleTalk stack.

Look at the above Solaris STREAMS module if your operating system supports
that framework.

Otherwise, look at the ddp code in NetBSD if your operating system
is BSDish in nature.

If your operating system looks different than these two cases,
you'll have to roll your own implementation.
