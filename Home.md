Welcome to the **Netatalk** wiki.

Netatalk is an open source implementation of AFP (Apple Filing
Protocol), the protocol used for file sharing on Apple II, Classic Mac
OS, and Mac OS X 10.0 \~ 10.8. With Mac OS X 10.9 onward, Apple made SMB
the preferred file sharing protocol, but macOS Sonoma still ships with
an AFP client.

Netatalk supports "AFP over TCP", and if you use the legacy Netatalk v2
also "AFP over AppleTalk". AppleTalk is required for file sharing with
very old Macs as well as Apple IIe and IIGS computers, that don't
support AFP over TCP. Additionally, AppleTalk support brings the
convenience of automatic service discovery, a printer server (*papd*)
which can act as a two-way bridge for using modern printers on old Macs,
a time server (*timelord*), and an Apple II netboot server (*a2boot*.)

You will see a mix of documentation for Netatalk v3 and v2 on this wiki.

## Resources

-   [FAQ](FAQ "wikilink")
-   [Troubleshooting](Troubleshooting "wikilink")
-   [Developer Notes](Developer_Notes "wikilink")
-   [Connect to AFP Server from Mac
    clients](Connect_to_AFP_Server_from_Mac_clients "wikilink")

### Installation Guides

-   [Installation Notes](Installation_Notes "wikilink")
-   [Installing Netatalk 3 on Debian and
    Ubuntu](Installing_Netatalk_3_on_Debian_and_Ubuntu "wikilink")
-   [Installing Netatalk 3 on
    Fedora](Installing_Netatalk_3_on_Fedora "wikilink")
-   [Installing Netatalk 3 on
    macOS](Installing_Netatalk_3_on_macOS "wikilink")
-   [Installing Netatalk 3 on Solaris
    10](Installing_Netatalk_3_on_Solaris_10 "wikilink")
-   [Installing Netatalk 3.1 on
    OpenIndiana](Installing_Netatalk_3.1_on_OpenIndiana "wikilink")
-   [Installing Netatalk 3.1 on
    OpenSUSE](Installing_Netatalk_3.1_on_OpenSUSE "wikilink")
-   [Installing Netatalk 2 on
    Debian](Installing_Netatalk_2_on_Debian "wikilink")
-   [Installing Netatalk 2.2 on
    Fedora](Installing_Netatalk_2.2_on_Fedora "wikilink")
-   [Installing Netatalk 2.2 on
    macOS](Installing_Netatalk_2.2_on_macOS "wikilink")
-   [Installing Netatalk 2.2 on
    OmniOS](Installing_Netatalk_2.2_on_OmniOS "wikilink")

### Netatalk 2 Specific

-   [AppleTalk Kernel Module](AppleTalk_Kernel_Module "wikilink")
-   [Print Server](Print_Server "wikilink")

### Technical Docs

-   [CatalogSearch](CatalogSearch "wikilink")
-   [Kerberos](Kerberos "wikilink")
-   [Special Files and Folders](Special_Files_and_Folders "wikilink")
-   [Spotlight](Spotlight "wikilink")
-   [Using GDB to Analyze a
    Crash](Using_GDB_to_Analyze_a_Crash "wikilink")

## External Links

-   [Netatalk Home Page](https://netatalk.sourceforge.io)
-   [Release archive on
    SourceForge](https://sourceforge.net/projects/netatalk/files/)
-   [Netatalk 3.1 Manual](http://netatalk.sourceforge.net/3.1/htmldocs/)
-   [Netatalk 2.3 Manual](https://netatalk.sourceforge.io/2.3/htmldocs/)
-   [Netatalk mailing list
    archives](https://sourceforge.net/p/netatalk/mailman/)
-   [Netatalk home page from
    1996](https://web.archive.org/web/19961220161411/http://www.umich.edu/~rsug/netatalk/)
    (via archive.org)

### Old Manuals

-   [Netatalk 3.0 Manual](http://netatalk.sourceforge.net/3.0/htmldocs/)
-   [Netatalk 2.2 Manual](https://netatalk.sourceforge.io/2.2/htmldocs/)
-   [Netatalk 2.1 Manual](http://netatalk.sourceforge.net/2.1/htmldocs/)
-   [Netatalk 2.0 Manual](http://netatalk.sourceforge.net/2.0/htmldocs/)

## Familiar Projects

This is a list of projects that either rely on Netatalk for some of its
functionality, or can be used alongside Netatalk.

-   [macipgw](https://macipgw.sourceforge.io/)
-   [macipgw (Linux port)](https://github.com/jasonking3/macipgw)
-   [A2SERVER](https://appleii.ivanx.com/a2server/)
-   [RetroNAS](https://github.com/danmons/retronas)
-   [PiSCSI](https://www.piscsi.com/)
-   [Columbia AppleTalk Package](https://github.com/mabam/CAP)
-   [afpfs-ng](https://sourceforge.net/projects/afpfs-ng/),
    cross-platform AFP client

## Apple II Software

-   [MG's davex utils](https://github.com/mgcaret/davex-mg-utils) –
    contains a *tardis* client for ProDOS which can be used with
    netatalk's *timelord* daemon

## Classic Mac Software

-   [PGPuam](https://macintoshgarden.org/apps/pgpuam) – the Classic Mac
    OS UAM for which netatalk's uams_pgp.so was built
-   [Multicast DNS & DNS-SD
    extension](https://github.com/dgsga/netatalk/blob/macos/extension/Multicast%20DNS%20%26%20DNS-SD.sit)
    for Rendezvous / Bonjour support on Classic Mac OS
-   [Tardis Chooser
    extension](http://macintoshgarden.org/apps/tardis-and-timelord) for
    use with the *timelord* daemon
