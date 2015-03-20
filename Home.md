# {{{ DRAFT }}}

This is a modded version of Asuswrt-Merlin for Broadcom MIPS RT-N series.  For wiki on features of Asuswrt-Merlin which are also imported in this project see the [GitHub Asuswrt-Merlin wiki](https://github.com/RMerl/asuswrt-merlin/wiki).  The wiki page here for this project will focus on features that are unique on AsusWRT-Merlin-RT-N.

* [Download and Install](https://github.com/AndreyPopovNew/asuswrt-merlin-rt-n/wiki/Download-and-Install)
* [Supported Device List](https://github.com/AndreyPopovNew/asuswrt-merlin-rt-n/wiki/Supported-Device-List)


### Features in AsusWRT-Merlin-RT-N which are not present in AsusWRT-Merlin
* **RT-N Devices** are supported.  See the supported device list page for more details.
* **OpenVPN** is enabled. If JFFS is also enable, then the router will store the OpenVPN keys and certificates in JFFS. The configuration is limited the router storing only one set of server configs and if the router is to be configured as a OpenVPN client to connect to another VPN server, it can only store one set of client keys/certificates.
* **SSH keys storage** in JFFS if JFFS is enabled
* **Swap file management** if JFFS is enabled
* **Cron table support** in JFFS and its exposure in the Administration page.
* **Detection of other ports** in Tools Sysinfo

## Support Forum
http://www.snbforums.com/threads/fork-asuswrt-merlin-on-broadcom-mips-rt-n-series.18624