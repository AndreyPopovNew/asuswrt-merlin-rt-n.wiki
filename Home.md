# {{{ DRAFT }}}

This is a modded version of Asuswrt-Merlin for Broadcom MIPS RT-N series.  For wiki on features of Asuswrt-Merlin which are also imported in this project see the [GitHub Asuswrt-Merlin wiki](https://github.com/RMerl/asuswrt-merlin/wiki).  The wiki page here for this project will focus on features that are unique on AsusWRT-Merlin-RT-N.

## Firmware Image Binaries (and Mirrors)
Look for the latest stable "mod" at one of the following locations.  See the changelog and feedback on stability in the support forum.

1. ftp://78.25.8.242/pub/ASUS/ASUSWRT_MODDED/
2. ftp://85.198.188.40/pub/ASUS/ASUSWRT_MODDED/
3. ftp://82.207.89.70/pub/ASUS/ASUSWRT_MODDED/
4. ftp://134.249.139.43/pub/ASUS/ASUSWRT_MODDED/

#### Supported Device List
##### 4MB flash routers:
- RT-N12 (not yet tested, no equipment)
- RT-N10D1 (not yet tested, no equipment)
+ RT-N10PV2 (tested)

##### 8MB flash routers:
+ RT-N10P (tested)
+ RT-N10U, RT-N10U B1 (tested)
+ RT-N12B1 (tested)
- RT-N12C1 (not yet tested, no equipment)
- RT-N12D1 (tested, with some wifi problems?)
- RT-N12HP (not yet tested, no equipment)
- RT-N12HP_B1 (not yet tested, no equipment)
- RT-N12_VP (not yet tested, no equipment)
+ RT-N15U (tested)
+ RT-N53 (tested)

##### 16MB flash routers:
+ RT-N14UHP (tested, with some wifi problems?)

##### 32MB flash routers:
+ RT-N16 (tested)

## Features in AsusWRT-Merlin-RT-N which are not present in AsusWRT-Merlin
* **RT-N Devices** are supported.  See the above device list.
* **OpenVPN** is enabled. If JFFS is also enable, then the router will store the OpenVPN keys and certificates in JFFS. The configuration is limited the router storing only one set of server configs and if the router is to be configured as a OpenVPN client to connect to another VPN server, it can only store one set of client keys/certificates.
* **SSH keys storage** in JFFS if JFFS is enabled
* **Swap file management** if JFFS is enabled

## Support Forum
http://www.snbforums.com/threads/fork-asuswrt-merlin-on-broadcom-mips-rt-n-series.18624