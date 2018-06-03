Tweak Multimedia Class Scheduler” service (MMCSS)

* Run regedit and find: HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Multimedia\SystemProfile.
Create a new DWORD and name it to “SystemResponsiveness” set its hexadecimal value to 00000000 for pure gaming/streaming.

* Find  HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Multimedia\SystemProfile\Tasks\Games
Change the following registry values:
“GPU Priority” change its value to 8
“Priority” set to 6
“Scheduling Category” set to “High”


Power Options
* Control Panel\All Control Panel Items\Power Options -> change to High Performance

Disable Mouse Acceleration
* Mouse acceleration needs to be turned off for gaming otherwise you are aiming.
Control Panel
Mouse
Pointer Options
Untick Enhance Pointer Precision (this is mouse acceleration)
Also try adjusting the Pointer Speed slider here till you are happy