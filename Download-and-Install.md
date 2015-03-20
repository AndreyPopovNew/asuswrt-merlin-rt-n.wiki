#### What to Download?
There are typically two versions of the firmware for each supported model.  One firmware image with External Webkit support and on without the support for the External Webkit.  The external Webkit was developed to allow feature expansion on routers with limited configuration memory.  If you don't have a need for the additional/expanded features, you can just download the firmware version without the external Webkit.  Note that you only need to download the .trx file (ignore the -ext.tgz as this file is downloaded by _prep-ext-kit.sh_ at a later point).

Look for the latest stable "mod" in one of the download mirrors.  For production environments it is highly suggested to review the changelog as well as the community feedback (Support Forum) on stability of the version you are downloading.

##### Features that require the external webkit:
* RT-N10U - All USB features: Samba, FTP, NFS, AiCloud, OpenVPN, TOR
* RT-N14UHP - AiCloud , OpenVPN , TOR
* RT-N15U - All USB features: Samba, FTP, NFS, AiCloud, OpenVPN, TOR
* RT-N16 - No features require the external webkit at this time. Download master webui may become part of the external webkit in the future.

#### Where to Download?
The following are the current download repositories.  They are mirrors and contain the same files:

1. ftp://78.25.8.242/pub/ASUS/ASUSWRT_MODDED/
2. ftp://85.198.188.40/pub/ASUS/ASUSWRT_MODDED/
3. ftp://82.207.89.70/pub/ASUS/ASUSWRT_MODDED/
4. ftp://134.249.139.43/pub/ASUS/ASUSWRT_MODDED/

#### How to Install this firmware?
1. Read and follow the installation instructions and troubleshooting steps for Asuswrt-Merlin.  If this is the first time that you are switching to Asuswrt-Merlin-RT-N, a factory reset after the firmware installation is recommended.
2. If using a version that requires the external webkit, you would need to login to the router (SSH) and execute _prep-ext-kit.sh_ before using any of the extended features.  This script will setup and install the required external webkit.
