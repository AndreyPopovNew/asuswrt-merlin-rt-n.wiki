AsusWRT-Merlin-RT-N is a modded version of Asuswrt-Merlin for Broadcom MIPS RT-N series.  For wiki on features of Asuswrt-Merlin which are also imported in this project see the [GitHub Asuswrt-Merlin wiki](https://github.com/RMerl/asuswrt-merlin/wiki).  The wiki here for this project will focus on features that are unique on AsusWRT-Merlin-RT-N.

* [Download and Install](https://github.com/AndreyPopovNew/asuswrt-merlin-rt-n/wiki/Download-and-Install)
* [Supported Device List](https://github.com/AndreyPopovNew/asuswrt-merlin-rt-n/wiki/Supported-Device-List)


### Features in AsusWRT-Merlin-RT-N which are not present in AsusWRT-Merlin
* **RT-N Devices** are supported.  See the supported device list page for more details.
* **OpenVPN** is enabled. If JFFS is also enable, then the router will store the OpenVPN keys and certificates in JFFS. The configuration is limited the router storing only one set of server configs and if the router is to be configured as a OpenVPN client to connect to another VPN server, it can only store one set of client keys/certificates.
* **SSH keys storage** in JFFS if JFFS is enabled
* **Swap file management** if JFFS is enabled
* **Cron table support** in JFFS and its exposure in the Administration page.
* **Detection of other ports** in Tools Sysinfo
* **PPTP Remote Gateway Default** option when the router is configured as a PPTP VPN Client. With Asuswrt-merlin router as a PPTP VPN client will have all of its requests from systems on the local network routed to the external PPTP VPN server. The routed requests to the external vpn server include requests for the internet. In the Asuswrt-Merlin-RT-N, when the router is configured as a PPTP VPN client, you have the option to set the remote gateway as the default or not.  If the remote gateway is not set as the default internet requests will not be sent to the external PPTP VPN server, instead the router will continue to route the local internet requests to the local ISP. The benefit of this feature is that you can securely link multiple LANs over PPTP VPN for the local network requests without degrading the performance of general internet requests.

## Support Forum
http://www.snbforums.com/threads/fork-asuswrt-merlin-on-broadcom-mips-rt-n-series.18624