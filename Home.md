# Netatalk Wiki

Here in the Netatalk Wiki, you can find and contribute to collaborative articles covering topics regarding Netatalk features as well as Mac and Apple II file sharing and networking.

Editing is open to all GitHub account holders. We're looking forward to your contributions!

## What is Netatalk?

Netatalk is a cross-platform open source implementation of AFP (Apple Filing
Protocol), the protocol used for file sharing on Apple II, Classic Mac
OS, and Mac OS X. At the time of writing, AFP is one of several file sharing protocols with client support in macOS.

The Netatalk software runs on a *NIX host machine (Linux distro, *BSD distro, Solaris, or macOS) while a Mac client would connect to the file server via the Network drawer / Locations (on macOS) or the Chooser (on Classic Mac OS.)

<img src="https://netatalk.io/gfx/network-drawer-macos15.png" alt="macOS Network Drawer screenshot" width="400" height="auto">

_macOS 15.1 Network Drawer Example_

Examples of clients that Netatalk has been tested with:

* AppleShare Workstation 1.1 (AFP1.1)
* Apple IIgs GS/OS System 6.0.1 (AFP2.0)
* Apple IIgs GS/OS System 6.0.1 using AFPBridge to connect via TCP/IP (AFP2.0)
* Apple IIgs ProDOS 8 2.0.3 client bundled with the above (AFP2.0)
* Macintosh System 7.1 with the stock AppleShare Client 3.5 (AFP2.1)
* Mac OS 8.1 with the stock AppleShare Client 3.7.4 via both AppleTalk and TCP/IP (AFP2.2)
* Mac OS 9.0.4 with the stock AppleShare Client 3.8.6 via TCP/IP (AFP2.2)
* Mac OS X 10.1 via TCP/IP (AFP3.0)
* Mac OS X 10.4 via TCP/IP (AFP3.2)
* macOS 15.1 via TCP/IP (AFP3.4)

## Architecture

*Netatalk* implements **AFP over TCP**.
The session layer used to carry AFP over TCP is called **DSI**.
The complete stack looks like this:

```
          AFP
           |
          DSI
           |
           | (port:548)
           |
   -+---------------------------+- (kernel boundary)
    |         Socket            |
    +------------+--------------+
    |     TCP    |    UDP       |
    +------------+--------------+
    |       IP v4 or v6         |
    +---------------------------+
    |     Network Interface     |
    +---------------------------+
```

When Netatalk is built with **AFP over AppleTalk** for very old Macs, the complete network stack looks like this on a *BSD system:

```
    AFP                          AFP
     |                            |
    ASP    PAP                   DSI
      \   /                       |
       ATP RTMP NBP ZIP AEP       | (port:548)
        |    |   |   |   |        |
   -+---------------------------------------------------+- (kernel boundary)
    |                    Socket                         |
    +-----------------------+------------+--------------+
    |                       |     TCP    |    UDP       |
    |          DDP          +------------+--------------+
    |                       |       IP v4 or v6         |
    +-----------------------+---------------------------+
    |                Network Interface                  |
    +---------------------------------------------------+
```

See the [developer readme](https://netatalk.io/developer) for descriptions of the AppleTalk family of protocols.

# External Links

- [netatalk.org](https://www.netatalk.org/) (original UMich homepage, still online as of Nov 2024)
- [Netatalk 1.3.3 era FAQ](https://websites.umich.edu/~rsug/netatalk/faq.html)
- [sunsite.org.uk mirror with netatalk-admins ML 1992-2001 archive](http://web.archive.org/web/20010702130020/http://sunsite.org.uk/packages/netatalk/)
- [Linux Netatalk-HOWTO ca. 1999](https://web.archive.org/web/19990203173815/http://www.thehamptons.com/anders/netatalk/)
- [Exploiting an 18 Year Old Bug](https://medium.com/tenable-techblog/exploiting-an-18-year-old-bug-b47afe54172)

See also [Netatalk Links](https://netatalk.io/links)