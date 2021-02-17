# Client installation for Vault and Inventor

## Prerequisites

+ Operating system: Windows 7, Windows 8.1, Windows 10
+ .Net Framework 4.7 or higher
+ Autodesk Vault Professional `YEAR`
+ Autodesk Inventor Professional `YEAR`
+ [powerEvents `VERSION` for Vault `YEAR`](http://download.coolorange.com/)
  + [Installation Guide](https://www.coolorange.com/wiki/doku.php?id=powerevents:installation)
+ [powerVault `VERSION` for Vault 2020](http://download.coolorange.com/) _(automatically installed with powerEvents)_
  + [Installation Guide](https://www.coolorange.com/wiki/doku.php?id=powervault:installation)
+ [qJob](https://apps.autodesk.com/VLTC/en/Detail/Index?id=5159126042722483562&appLang=en&os=Win32_64)

## Installing the customization

### Download

The latest version of the installer _([MSI file](https://docs.microsoft.com/en-us/windows/desktop/msi/windows-installer-portal))_ can be found under the [Releases on Github.](https://github.com/coolOrangeProjects/`REPO_NAME`/releases)

### Install

1. download the installer _"`INSTALLER_NAME`"_ as described above
1. execute the currently downloaded setup
1. **Important:** Restart Vault / Inventor

PowerShell and XML files are installed here:
+ `C:\ProgramData\Autodesk\ApplicationPlugins\coolOrange.qJob.bundle\Contents\2020`
+ `C:\ProgramData\coolOrange\powerEvents`

### Updates

To install a newer version, you can run the setup again and it will automatically update the files from the existing installation.

### Uninstall

There are 2 ways to uninstall:
+ Run the same setup and select the "Remove" option in the window.
+ In the _Control Panel -> Programs and Features_ find the software **"coolOrange Client Integration for Vault 2020"** and press "Uninstall