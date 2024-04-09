Welcome to the Netatalk wiki - Open Source file sharing for the Apple Macintosh since 1990!
Here you can find and contribute to collaborative articles covering topics regarding Netatalk features as well as Mac and Apple II file sharing and networking.

# What is Netatalk?

Netatalk is a cross-platform open source implementation of AFP (Apple Filing
Protocol), the protocol used for file sharing on Apple II, Classic Mac
OS, and Mac OS X. At the time of writing, AFP is one of several file sharing protocols with client support in macOS.

Netatalk supports "AFP over TCP", and if you use the old stable Netatalk v2 release series
also "AFP over AppleTalk". AppleTalk is required for file sharing with
very old Macs as well as Apple IIe and IIGS computers, that don't
support AFP over TCP natively. Additionally, AppleTalk support brings the
convenience of automatic service discovery, a print server (*papd*)
which can act as a two-way bridge for using modern printers on old Macs,
a time server (*timelord*), and an Apple II netboot server (*a2boot*.)

You will see a mix of documentation for Netatalk v3 and v2 on this wiki.

## Netatalk Logo

The Netatalk logo depicts a stylized [BSD Daemon](https://en.wikipedia.org/wiki/BSD_Daemon) on top of an [AppleShare](https://en.wikipedia.org/wiki/AppleShare) serving tray, hooked up to a daisy-chained [LocalTalk](https://en.wikipedia.org/wiki/LocalTalk) network.

<img src="https://netatalk.io/gfx/afpd-icon.gif" alt="Netatalk Logo" width="128px" height="auto">

It evolved from an early Netatalk AFP volume icon [encoded in the project's source code](https://github.com/Netatalk/netatalk/blob/main/etc/afpd/icon.h).

<img src="https://netatalk.io/gfx/daemon.gif" alt="Netatalk Logo">

By the early 2000s, a colorized version was featured on the [project website](http://web.archive.org/web/20030207075049/http://rsug.itd.umich.edu/software/netatalk.html).

<img src="https://netatalk.io/gfx/logo.png" alt="Netatalk Logo" width="140px" height="auto">

The present design was [introduced in 2005](https://netatalk.io/2.0/Netatalk-Manual.pdf) following the release of Netatalk 2.0.

# External Links

See [Netatalk Links](https://netatalk.io/links)