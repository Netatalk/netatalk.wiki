## What is Netatalk for? What can I do with it?

Netatalk is an Open Source software package, that can be used to turn an
inexpensive \*NIX machine into an extremely performant and reliable file
and print server for Macintosh computers and cross-platform AFP clients.

Using Netatalk's AFP 3 compliant file-server leads to significantly
higher transmissions speeds for older Macs compared with accessing a
server via Samba/NFS while providing clients with the best user
experience (full support for Macintosh metadata, flawlessly supporting
mixed environments of classic Mac OS and Mac OS X / macOS clients).

## What changed between Netatalk 3.x and 4.x?

Netatalk v4 brings back AFP-over-AppleTalk support, as well as essential AppleTalk networking and PAP printing utilities.

It also bundles Stefan Bethke's `macipgw` MacIP Gateway daemon, which enables networking for Macs without direct access to a TCP/IP network.

In addition, the previously separately distributed Webmin module and AFP test-suite are bundled as of v4.0.

In v4.3, a SQLite CNID backend was added, in v4.5 the SRP UAM as well as ARC cache.

See the [release notes for Netatalk 4.0.0](https://netatalk.io/4.0/ReleaseNotes4.0.0).

## What changed between Netatalk 2.x and 3.x?

Netatalk v3 supports Mac OS X / macOS style filesystem metadata, while providing seamless
interoperability with Samba. It is compliant with AFP 3.4, which was the final revision of the
protocol, and supports Spotlight in version 3.1 and later.

However, it is less useful for Classic Mac OS or Apple II clients,
because AppleTalk support was removed, and with it the ability to connect with
AFP 2.1 clients or earlier.

See the [release notes for Netatalk 3.0.0](https://netatalk.io/3.0/ReleaseNotes3.0).

## What changed between Netatalk 1.x and 2.x?

Let's have a look at what has changed compared to 1.6.4:

1. Netatalk's file server, afpd, now speaking AFP 3.1 allows long
    filenames, UTF-8 names, large file support and full Mac OS X
    compatibility
1. The print server task, papd, can directly interact with CUPS,
    automagically sharing all CUPS queues
1. Kerberos V support, allowing true "Single Sign On"
1. Whole rework of the CNID subsystem, providing reliable and
    persistent storage of file and directory IDs
1. Huge improvements regarding product documentation making Netatalk's
    features accessible more easily
1. Tons of bugs fixed compared to all previous versions

To make a long story short, everyone not using symlinks inside Netatalk
shares (this violation of AFP specs is not supported any longer) and
willing to complete the sometimes extensive upgrade process should
switch to 2.0. But be sure to read carefully the chapter about upgrading
in the docs first.

See the [release notes for Netatalk 2.0.0](https://netatalk.io/2.0/ReleaseNotes2.0.0).

## I think I found a bug in Netatalk. Where should I report it?

First of all, try to isolate the problem and see whether it's not a
feature instead (some of the underlying Mac-related basics like
file/folder IDs and the like, look irritating for people newly entering
the world of cross-platform networking)

Then have a look in the [Netatalk issue tracker](https://github.com/Netatalk/netatalk/issues)
whether it's a known bug that is already being worked on.

If that doesn't help, consider asking at the Netatalk mailing lists or an online forum whether others
might have an idea what's going on.

Before asking, try to understand and accept the basic
principles for reporting bugs and asking for help. If you're finally sure
you found a bug, then please report it at the issue tracker.

In case, the developers want you to provide more details about crashing
processes, have a look at [[Using GDB to Analyze a Crash]].

## Which CNID scheme should I choose for my volumes?

If you are running Netatalk 4.4 or later, use `sqlite`, which is the default.

The `mysql` backend is useful for very large deployments with hundreds of
thousands or millions of files shared, where performance and reliability
is of utmost importance. The drawback is that you have to configure
and operate a separate MySQL database instance by yourself.

For users who are stuck with Netatalk 4.3 or earlier, the `dbd` backend
based on Berkeley DB is the stable and recommended one.

## I want to create a new volume to share via Netatalk. How should I start?

Always follow these steps unless you know exactly what you do:

-   Create the sharepoint on the Unix side with appropriate permissions.
    This means setting the SGID bit as well, so the old AppleShare
    semantics (always treating files/folders with the permissions that
    apply to the surrounding folder) will work flawlessly. So do not use
    chmod 775 but chmod 2775 instead.
-   Then decide which volume charset to use (it is strongly recommended
    to use the default UTF8 volcharset but in some special cases it
    might make sense to use another encoding like ISO-8859-15, instead.)
-   Choose a CNID backend, in general this means "dbd" (see the chapter
    about CNID backends in the manual)
-   Finally add an entry in your configuration file and connect from a
    Mac to the volume, to see if things work.

## How does Netatalk integrate with Samba?

It depends. If you are running Netatalk 4.6 or later, enable `multi protocol = yes`
and `ea = samba` for seamless and optimized interoperability with Samba.

Netatalk 3.x also integrates almost flawlessly with Samba,
but there are a couple of problems when using Netatalk 2.x and earlier:

-   Filename/foldername encoding: By default both Netatalk 2.x and Samba
    3.0 use UTF-8 precomposed on the server side. So at a first look,
    this problem is solved.
-   "Illegal" names, that make Windows choke, are still a problem. There
    exists an
    [AppleVolumes](http://netatalk.sourceforge.net/oldstable/htmldocs/AppleVolumes.default.5.html)
    option called `mswindows`, which will prevent Mac clients from
    saving such names (Netatalk v2 only.) But this leads to Netatalk's afpd breaking the
    AFP specifications and is no real solution (like a working Samba VFS
    module, that mangles such names on demand in a sane way, would be).
    Additionally, this option breaks saving to Netatalk volumes for
    several applications, i.e. OfficeX.
-   Hiding the metadata stuff from the other platform: You might want to
    hide all the directories and files described in the [[Special Files and Folders]] entry by using
    Samba's veto option. You can do the same for Mac clients too using
    Netatalk's veto option. For samba:

```ini
veto files = /:2eFBCLockFolder/.FBCLockFolder/:2eFBCIndex/.FBCIndex/TheVolumeSettingsFolder/TheFindByContentFolder/Temporary Items/\
             Network Trash Folder/.AppleDB/:2eVolumeIcon.icns/.VolumeIcon.icns/Icon/.AppleDouble/.AppleDesktop/desktop.ini/RECYCLER/
delete veto files = Yes
```

-   File locking: partially working as Netatalk is using POSIX locks and SAMBA uses them too. But SAMBA usually also uses oplocks which should be disabled for interoperating with Netatalk. More importantly, open modes are not synchronized. Thus Samba will now nothing of a deny read/write open [AFP mode](http://developer.apple.com/library/mac/#documentation/Networking/Conceptual/AFP/FileSharingModes/FileSharingModes.html%23//apple_ref/doc/uid/TP40000854-CH233-CHBDEIJE) from an AFP client and vice versa.

## What are the .AppleDouble and .AppleDB? directories and .Parent files which are created in the Netatalk Shares?

These are described at the [[Special Files and Folders]] page.

## Why can't I mount more than one server?

When trying to mount multiple independent servers running Netatalk, you
might run into a problem where the workstation thinks that the second
server is the same as the first one that was mounted. This problem is
often due to what the /etc/hosts file looks like.

"Out of the box" /etc/hosts often looks like:

```
127.0.0.1 localhost.localdomain localhost
<some ip addr> hostname.domainname hostname
```

Netatalk will look at the first line to find out what server it's
running on. If both servers you're trying to mount have identical first
lines in /etc/hosts, Netatalk will think it's trying to access the first
server you mounted.

The solution, in my hands and as suggested by several members of the
Netatalk mailing list, is to change the order of entries in /etc/hosts.
In the example given above, this could be done simply by changing it to:

```
<some ip addr> hostname.domainname hostname
127.0.0.1 localhost.localdomain localhost
```

That is, reversing the order.

## How can I check the consistency of the CNID databases?

Starting with Netatalk 2.1 there's a dedicated and versatile utility
exactly for this purpose:
[dbd](https://netatalk.io/stable/htmldocs/dbd.1.html).

## How do I pronouce netatalk?

Ah, good question! The unenlightened often mispronounce this word \'net-'a-to.k\. The correct pronunciation is \'ned-*-to.k\ (the 't' is soft, like d, and the first 'a' is a schwa).

![Netatalk pronunciation guide](https://netatalk.io/gfx/nedetok.gif)

## What is the Netatalk logo?

The Netatalk logo depicts stylized interlocking chain links,
symbolizing a secure and reliable file transfer protocol.

Historically, the Netatalk used the head of a [BSD Daemon](https://en.wikipedia.org/wiki/BSD_Daemon)
on top of an [AppleShare](https://en.wikipedia.org/wiki/AppleShare) serving tray as its logo.

| Logo | Description |
| --- | --- |
| ![Netatalk Logo](https://netatalk.io/gfx/logo-mark.svg) | Secure Links, introduced with Netatalk 4.6 in September 2026 |
| <img src="https://netatalk.io/gfx/logo-new.png" alt="Netatalk Logo" width="128"> | The previous design was [introduced in 2005](https://netatalk.io/2.0/Netatalk-Manual.pdf) with Netatalk 2.0: the silhouette of a BSD daemon overlaid with twisted network cables |
| <img src="https://netatalk.io/gfx/daemon.gif" alt="Netatalk Logo"> | While a research project at the [University of Michigan](http://web.archive.org/web/20030207075049/http://rsug.itd.umich.edu/software/netatalk.html), a more comic book character looking BSD daemon on a tray was used (1990s until early 2000s) |