Tweak Multimedia Class Scheduler” service (MMCSS)

* Run regedit and find: HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Multimedia\SystemProfile.
Create a new DWORD and name it to “SystemResponsiveness” set its hexadecimal value to 00000000 for pure gaming/streaming.

* Find  HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Multimedia\SystemProfile\Tasks\Games
Change the following registry values:
“GPU Priority” change its value to 8
“Priority” set to 6
“Scheduling Category” set to “High”


Power Options
* Control Panel\All Control Panel Items\Power Options -> change to High Performance.

Disable Mouse Acceleration
* Control Panel -> Mouse -> Pointer Options
Untick Enhance Pointer Precision (this is mouse acceleration)
Also try adjusting the Pointer Speed slider here.

Unpark Your Core & Threads
* Use The CPU Unparking Utility
Run The EXE as an Administrator
Change The Slider to 100%
Apply & Close

Disable Network Throttling
* Regedit ->
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Multimedia\SystemProfile.
In SystemProfile, create a DWORD value and name it to “NetworkThrottlingIndex”
Set it’s Hexadecimal value to ffffffff for gaming and max throughput.

Use TCP Otimizer
* Right Click TCPOptimizer & Run as Admin
Set Your Connection Speed & choose Optimal -> Apply changes.

Disable Windows Update Delivery Optimization
* Go to Settings in the Start menu
Search for Update & Security
Under Windows Update, open Advanced Options
Click Choose How Updates are Installed, select Choose how updates are delivered
Disable the toggle under Updated from More than One Place

Disable Hibernate
* To do this, simply open your CMD command
Search for CMD in the start menu search bar
Right click CMD and Run as Admin & Type,
powercfg -h off
Press Enter

Setting your Page File
* Press Windows Key
Click In the Search Box
Search for “Control” then Click on it,
Click System
Click Advanced System Settings
Click the Advanced Tab
Under Performance, Click Settings
Under the Advanced tab Click Change
Uncheck Auto manage
Disable Page File (None)
Set


Visual Effects and Performance
* Control Panel
System
Advanced System Settings
Performance Options
Visual Effects
Uncheck everything but leave this enabled ->>
Show thumbnails instead of icons,
Show window contents while dragging,
Smooth edges of screen fonts.

Turning off Indexing on SSDs
* Press Windows Key + E
Click on your SSD and right click on it.
Click properties then uncheck “Allow files on this drive to have contents indexed in addition to file properties“
Click apply then click OK

Removing the pre-installed apps
* Press the windows key
Search for Powershell
Right Click Run as Admin
powershell “Get-AppxPackage *BingFinance* | Remove-AppxPackage”

powershell “Get-AppxPackage *BingNews* | Remove-AppxPackage”

powershell “Get-AppxPackage *BingSports* | Remove-AppxPackage”
powershell “Get-AppxPackage *BingWeather* | Remove-AppxPackage”
powershell “Get-AppxPackage *Getstarted* | Remove-AppxPackage”
powershell “Get-AppxPackage *MicrosoftOfficeHub* | Remove-AppxPackage”
powershell “Get-AppxPackage *MicrosoftSolitaireCollection* | Remove-AppxPackage”
powershell “Get-AppxPackage *Office.OneNote* | Remove-AppxPackage”
powershell “Get-AppxPackage *People* | Remove-AppxPackage”
powershell “Get-AppxPackage *SkypeApp* | Remove-AppxPackage”
powershell “Get-AppxPackage *Windows.Photos* | Remove-AppxPackage”
powershell “Get-AppxPackage *WindowsAlarms* | Remove-AppxPackage”
powershell “Get-AppxPackage *WindowsCalculator* | Remove-AppxPackage”
powershell “Get-AppxPackage *WindowsCamera* | Remove-AppxPackage”
powershell “Get-AppxPackage *windowscommunicationsapps* | Remove-AppxPackage”
powershell “Get-AppxPackage *WindowsMaps* | Remove-AppxPackage”
powershell “Get-AppxPackage *WindowsPhone* | Remove-AppxPackage”
powershell “Get-AppxPackage *WindowsSoundRecorder* | Remove-AppxPackage”
powershell “Get-AppxPackage *XboxApp* | Remove-AppxPackage”
powershell “Get-AppxPackage *ZuneMusic* | Remove-AppxPackage”
powershell “Get-AppxPackage *ZuneVideo* | Remove-AppxPackage”
powershell “Get-AppxPackage *3DBuilder* | Remove-AppxPackage”
