_NOTE: This section is not related to G-Helper anyhow, but since people often come to this repository asking about general problems with their laptops I have listed the most frequent troubleshooting advice that I can give._

## Make sure to turn OFF windows Energy Saver for gaming or heavy use
Click on windows tray icon (next to clock), set `Energy Saver` to `OFF`

## Hard reset / Embedded Controller (EC) reset
Most of Asus laptops have an option to do a hard reset that can be handy sometimes. It doesn't touch your data, but resets all main hardware-related things (enables your dGPU, wakes up wifi/bt adapter if it has hanged for some reason, etc.). 

1. Turn OFF laptop and unplug it from charger
2. Press and hold the "power" button for 30-40 seconds
3. Then boot normally (it will take a bit longer to boot)

https://www.asus.com/support/faq/1050239/

## Reinstalling Asus System Control Interface
This "driver" is needed for both G-Helper and Armoury to work. If it's installation is damaged by some reason, you can try to reinstall it.

1. Open Windows Device Manager
2. Right click on ``System Devices`` -> ``ASUS System Control Interface v3``
3. Click ``Uninstall Device`` and check ``Attempt to remove driver``
4. Download latest [Asus System Control Interface](https://href.li/?https://dlcdnets.asus.com/pub/ASUS/nb/Image/CustomComponent/ASUSSystemControlInterfaceV3/ASUSSystemControlInterfaceV3.exe) from Asus website, and install normally 

https://www.asus.com/support/faq/1044851/

## Resetting windows power plan to defaults

Copy and paste the command below into Windows Terminal or Powershell as Admininstrator. 
**Avoid adding extra spaces in the end!**

```powercfg -restoredefaultschemes```

## Reinstalling GPU drivers
- For AMD devices (including ones who use integrated graphics) you can use [AMD official cleanup utility](https://www.amd.com/en/resources/support-articles/faqs/GPU-601.html) to completely uninstall existing drivers from safe mode. After that you can download and install latest official drivers from [AMD website](https://www.amd.com/en/support/download/drivers.html)

- For NVidia / Intel devices you can use the [Display Driver Uninstaller](https://www.guru3d.com/download/display-driver-uninstaller-download/) app to completely uninstall existing drivers. After that you can download and install latest official drivers from [Nvidia website](https://www.nvidia.com/download/index.aspx)

>[!NOTE]
>It's better to use DDU in windows safe mode, and disable windows Drive Encryption prior to rebooting into safe mode, to avoid resetting windows PIN_

## Disable Link State Power Management
This can help if NVidia GPU acts strange after going into sleep or waking up
<img width="762" src="https://github.com/user-attachments/assets/dbf40d28-c7c4-4a66-8e32-47f50b182465" />



## Repair corrupted system files
Run following commands in Windows Terminal or Powershell as Admininstrator
```
DISM.exe /Online /Cleanup-image /Restorehealth
sfc /scannow
```

## Rebuilding WMI repository

If application refuses to run at all, it could be that you have corrupt WMI in Windows. You may do following steps in order to rebuild it.

1. Click Start -> Type CMD -> Right click on CMD from the result -> Click Run as Administrator
2. Type the command ‘net stop winmgmt’ and press enter
3. Leave the command prompt open and click Start and type system32 -> Open the folder system32 from the result pane
4. From the system32 folder open Wbem and look for the folder Repository
5. Right click on Repository and click rename
6. Change the folder name from Repository to Repository.old
7. Switch back to command prompt and type net start winmgmt and hit enter to execute
8. Close all the windows and reboot the computer and now try opening the system information