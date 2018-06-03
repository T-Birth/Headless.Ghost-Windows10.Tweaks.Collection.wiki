1. Install Windows 10 x64 LTSB (Example via Rufus from USB-Stick)

2. Prepare an USB-Stick with all/most of the Tools provided on Page 1 AND the latest Display Driver AMD/NVIDIA + latest Network Ethernet/Wifi Driver from your Mainboard Vendor

3. Disable UAC (User Account Control) during configuration 
(maybe reactivate it later /but I leave it always disabled [HowTo](https://winaero.com/blog/how-to-turn-off-and-disable-uac-in-windows-10/)

4. Install latest Display Driver (try to avoid unneeded stuff during the installation: Demos or stuff like that)
If you have an Nvidia Card (Use this trick)

Extract the installer with 7-zip, then delete all folders except Display.Driver, NV12, and PhysX. 
HOWEVER, if you don't use any games that specifically use Nvidia PhysX, you should delete the PhysX folder too as you will have zero use for it and it WILL increase DPC latency by a small amount.
And run the Installer/Setup.

5. Install the latest Network Ethernet/Wifi Driver from your Mainboard Vendor