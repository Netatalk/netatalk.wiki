Welcome to the Netatalk wiki! Here you can find and contribute to collaborative articles covering topics regarding Netatalk features as well as Mac file sharing and networking.

# What is Netatalk?

Netatalk is a cross-platform open source implementation of AFP (Apple Filing
Protocol), the protocol used for file sharing on Apple II, Classic Mac
OS, and Mac OS X. At the time of writing, AFP is one of several file sharing protocols supported by macOS .

Netatalk supports "AFP over TCP", and if you use the old stable Netatalk v2 release series
also "AFP over AppleTalk". AppleTalk is required for file sharing with
very old Macs as well as Apple IIe and IIGS computers, that don't
support AFP over TCP natively. Additionally, AppleTalk support brings the
convenience of automatic service discovery, a print server (*papd*)
which can act as a two-way bridge for using modern printers on old Macs,
a time server (*timelord*), and an Apple II netboot server (*a2boot*.)

You will see a mix of documentation for Netatalk v3 and v2 on this wiki.

# External Links

## Apple II Software

-   [MG's davex utils](https://github.com/mgcaret/davex-mg-utils) –
    contains a *tardis* client for ProDOS which can be used with
    netatalk's *timelord* daemon

## Classic Mac Software

-   [PGPuam](http://web.archive.org/web/20130518225412/http://www.vmeng.com/vinnie/papers/pgpuam.html) – the Classic Mac
    OS UAM for which netatalk's uams_pgp.so was built
-   [Multicast DNS & DNS-SD
    extension](https://github.com/dgsga/netatalk/blob/macos/extension/Multicast%20DNS%20%26%20DNS-SD.sit)
    for Rendezvous / Bonjour support on Classic Mac OS
-   [Tardis Chooser
    extension](https://web.archive.org/web/20010303220117/http://www.cs.mu.oz.au/appletalk/readmes/TMLD.README.html) for
    use with the *timelord* daemon
