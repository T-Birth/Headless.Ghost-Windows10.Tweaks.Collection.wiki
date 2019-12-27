NVidia Profiling and Nvidia Inspector
***

Notes:

* Activate MSI mode and restart your PC. MSI Mode needs to be set again after each new driver change!

* Configure via nVidia Inspector e.g. 3D Global settings (keep in mind you can import/export those settings!), 
* MAXPRERENDER FPS = 1
* Anisotropic Filtering Sample Optimization ON
* Texture filtering Quality = High Performance 
* Power management mode = Prefer Max Performance (Adaptive?)

* Configure 3D Game profile settings according to your own needs. E.g. Fast sync on for R6 Siege with an 120fps/90fps limiter for consistent and tear free gameplay. Using RivaTuner Statistics Server (RTSS) provided along with MSI Afterburner according to your systems GFX and CPU power. RTSS Rivatuner Statistics Server is more accurate than most (not all) in-game FPS limiter, the nVidia own limiter adds some delay to it and is not recommend to use!
Evaluate your settings per game by testing each title you play so you can make further adjustments in case something is not working properly!

* Use Purge Memory Cache Service by mbk1969 [Source](https://forums.guru3d.com/threads/fix-game-stutter-on-win-10-1703-1809.420251/), Timer Resolution or Timer Tool and set the value to 0.499ms (0.50ms) in order to reduce the overall latency.

* Set SILK Smoothness to OFF for multiplayer FPS Shooters only, which might improve it's responsiveness.
[Source](https://github.com/CHEF-KOCH/regtweaks/tree/master/OS%20independent/External%20Software/nVidia)

* Install custom Based Tearing Profile for Nvidia Inspector and Backup the old ones
[Source](https://forums.guru3d.com/threads/better-tear-control-policies-game-capture-and-gpu-improvements.425331/)

***

Disable Ansel

* The default keybind to activate/disable Ansel is Alt+F2 which disables Ansel globally.

* Alternative manually open the file NvCameraConfiguration.exe under C:\Program Files\NVIDIA Corporation\Ansel\Tools.

* Per Game via nVidia Inspector: Scroll down in nVidia Inspector until you see the GLOBAL_DRIVER_PROFILE option you will see in this category an flag ENABLE_ANSEL_ON which you can toggle off. If there is no such entry it means that the installed driver doesn't support/include Ansel or that the Game itself doesn't use Ansel.

***

Fix Dithering

* Geforce GPU + Calibration + Windows + Any Monitor

* It happens on any Monitor after calibrating and changing Gamma on Software Level such as sliding Gamma in Nvidia Control Panel or applying ICC Profile from Colorimeter

* By adjusting Gamma on Hardware Level via OSD, you are immune to Color Branding

[Source 1](https://www.youtube.com/watch?v=DOGVm1tjsT4&t=1s)

* DitherRegistryKey fix ?

[Source 1](https://github.com/CHEF-KOCH/regtweaks/tree/master/Win%2010/All%20Versions/Display/Dithering)

[Source 2](https://hub.displaycal.net/forums/topic/how-to-enable-dithering-on-nvidia-geforce-with-windows-os/)

***

ICC Profile 

* Make sure you install a correct ICC Color profile. 
You can right-click on it and install it or place it manually under \System32\Spool\Drivers\Color. You should work with two profiles, one for applications such as Office and one for Gaming (if you have a separate monitor for gaming only you can skip this part and only apply the gaming color profile.

* Test your Monitor with Screen-Testing Software Pictures
