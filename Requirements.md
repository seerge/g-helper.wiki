### How to Start

1. Download [**latest release**](https://github.com/seerge/g-helper/releases/latest/download/GHelper.zip)
2. Unzip to a folder of your choice _(don't run exe from zip directly, as windows will put it into temp folder and delete after)_
3. Run **GHelper.exe**

- If you get a warning from Windows on launch (Windows Protected your PC). 
Click ``More Info`` -> ``Run anyway``.

- If you get dialog to ``Search for app in the Store``, it's a bug of Windows Defender. 
Right click on GHelper.exe -> select ``Properties`` -> select ``Unblock checkbox``

### Requirements (mandatory)

- [Microsoft .NET 8](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-desktop-8.0.14-windows-x64-installer)
- [Asus System Control Interface](https://dlcdnets.asus.com/pub/ASUS/nb/Image/CustomComponent/ASUSSystemControlInterfaceV3/ASUSSystemControlInterfaceV3.exe) (most probably you have it already)

### Recommendations (optional)

- It's **not recommended** to use the app in combination with Armoury Crate services, because they adjust the same settings. You can [uninstall it using AC own uninstall tool](https://dlcdnets.asus.com/pub/ASUS/mb/14Utilities/Armoury_Crate_Uninstall_Tool.zip?model=armoury%20crate). Just in case, you can always install it back later.

- It's **not recommended** to have "ASUS Smart Display Control" app running, as it will try to change refresh rates and fight with g-helper for the same function. You can safely uninstall it.

- If you don't plan to use MyASUS you can stop / disable unnecessary services: Go to **Extra** in the app, and press ``Stop`` in Asus Services section. To start / enable services back - click ``Start`` instead.