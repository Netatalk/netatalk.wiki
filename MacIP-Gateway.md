As of Netatalk 4.0.0, we bundle Stefan Bethke's `macipgw` daemon in our tarball, enabling you to build and launch it as any other Netatalk daemon.

The `macipgw` daemon provides a [MacIP](https://en.wikipedia.org/wiki/MacIP) gateway that allow old Macs to use the MacIP network stack to access TCP/IP resources from a LocalTalk network.

Previously, `macipgw` was a stand-alone daemon that linked against Netatalk's libatalk shared library to access the AppleTalk stack and `atalkd` network management daemon.

In order to use the Mac IP gateway, you need to configure a network tunnel and IPv4 packet forwarding.

On Linux, this can be done with f.e. iptables or nft. On *BSD you can use pf or npf. You may need to set up NAT (Network Address Translation) .

When launching `macipgw`, choose a subnet address and mask that doesn't conflict with the rest of your network. For the nameserver, you can use your own or a public DNS server such as Google's (`8.8.8.8` and `8.8.4.4`).

# Mac client

Make sure your Mac has MacTCP or Open Transport installed. From for instance the TCP/IP control panel, choose the "MacIP" network stack. Let the server assign the IP address. Pick the correct AppleTalk zone if the server is defining one.

# See also

- [macipgw manual page](https://netatalk.io/stable/htmldocs/macipgw.8)
- [Example of NAT configuration on Linux](https://github.com/NJRoadfan/a2server/blob/currentdev/files/macipgw-start.sh.txt), from A2SERVER