After testing several Browsers (Safari on OSX, Chrome, Firefox, Edge, Opera etc.) over the last Years.
ATM im stuck on Brave Browser on my Mobile Phone/Desktop PC/Macbook.

Sources:

[Bufferbloat Check](https://www.dslreports.com/speedtest)

[Gaming with Full Cone vs Symmetric NAT Routers](http://badmodems.com/Forum/viewtopic.php?f=6&t=21)

[Cloudflare ESNI Checker](https://www.cloudflare.com/ssl/encrypted-sni/)


Notes

* Brave Browser gives Rewards for Surfing the Net as BAT Token
* The Brave Reward System (integrated BAT-Wallet) can sync with Uphold. With Uphold u can cashout the BAT-Token to real Money.
* Important: At end of 2019 (06.11.2019) the Desktop and Mobile Brave Browser BAT-Wallet are not Synced. You earn your Tokens on different Wallets.
* Can use the Plugins from the Chrome Webstore
* Has integrated Adblock/Tracking Block/Script Block/Automatic HTTPS Upgrade/Cookie Blocking/Device Fingerprint Block

***

* Download Brave Browser [Source](https://brave.com/de/)
* Download Plugins -> ClearURLs, Cookie AutoDelete, Dashlane, h264ify, I don't care about cookies, Infinity Tab, MyJDownloader Browser Erweiterung, Social Fixer for Facebook, Speed-Up Browsing
* Brave Browser Configuration Screenshot's -> [Mega.nz](https://mega.nz/#F!r483mKTC!3r8Pag2rspMHzPyzH3mTyQ)

***

* Router: Asus RT-AC86U

* Firmware: Asuswrt-Merlin 384.13 (31-July-2019) Custom Firmware [Source](https://www.asuswrt-merlin.net/)

* Router Configuration Screenshot's -> [Mega.nz](https://mega.nz/#F!L1MW3A7A!qyQqtI-S3wsGmBjypjK4FA)

* Note: Set the "Unsplitted" Wifi Settings first and save the Changes. After the Wifi is working just activate the Smart Connect feature.

***

Upgrade some Stuff via JFFS Scripts and Configs:

* Grab an USB Stick (at least USB 3.0) and Format it with Ext4 in Windows via AOMEI Partition Assistant [Source](https://www.aomeitech.com/aomei-partition-assistant.html)

* Connect it to the USB 3.0 Interface of the Router and Reboot the Router

* Login to the Router -> Administration -> System and tick Format JFFS partition at next boot -> YES (dont forget to confirm at the bottom)

* Reboot the Router

* Connect to the Router via SSH or Terminal/Putty -> ssh LOGINNAME@IPOFTHEROUTER (Login using the Router Credentials = mostly Admin and the Router IP)

* Install amtm [SNBForum Asuswrt-Merlin Terminal Menu](https://www.snbforums.com/threads/amtm-the-snbforum-asuswrt-merlin-terminal-menu.42415/) or check out [amtm step-by-step install guide - L&LD](https://www.snbforums.com/threads/amtm-step-by-step-install-guide-l-ld.56237/)

* After Installation: type "amtm" and if not everything shows up type "i"

Decide now what u want:

* At the moment im just using: Entware packages, Disk check script, Swap file (256MB), [FreshJR Adaptive QOS](https://www.snbforums.com/threads/release-freshjr-adaptive-qos-improvements-custom-rules-and-inner-workings.36836/)

* I can also recommend using [Diversion](https://www.snbforums.com/threads/diversion-the-router-ad-blocker.48538/) and [Skynet](https://www.snbforums.com/threads/release-skynet-router-firewall-security-enhancements.16798/) too 

* This tools work like a charm in blocking Ads and other Stuff too, if u have 1-5 Clients in the Network, everything is fine but i dont recommend it with more Clients. In the moment, im not using Diversion/Skynet.

***

I can recommend installing [FreshJR Adaptive QOS](https://www.snbforums.com/threads/release-freshjr-adaptive-qos-improvements-custom-rules-and-inner-workings.36836/) via SSH/Terminal on the Router.

* Please use my Router Screenshots above to check out the Settings or please use the recommendation from FreshJR
and try his QOS traffic priority list.

* 1. VoIP

* 2. Gaming

* 3. Others

* 4. Web Surfing

* 5. Video and Audio Streaming

* 6. File Transfers

* Keep in mind that "Unidentified traffic" will flow into "Others" with this script.
