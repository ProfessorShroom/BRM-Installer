<p align="center"> 
  <img alt="Chocolatey" src="https://img.shields.io/badge/Powered%20by-Chocolatey-brown?style=for-the-badge"> 
  <img alt="Arch" src="https://img.shields.io/badge/Arch-x86/x64-blue?style=for-the-badge"> 
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%207%2F8%2F8.1%2F10-0078D4?style=for-the-badge&logo=windows&logoColor=white"> 
  <a href="https://github.com/ProfessorShroom/PlutoPoint-Installer/blob/main/LICENSE.md"><img alt="License" src="https://img.shields.io/badge/license-Proprietary-red?style=for-the-badge"></a> 
</p>

__DEPRECATED__

[CRC Installer PowerShell has been replaced by PlutoPoint Installer](https://github.com/ProfessorShroom/PlutoPoint-Installer)

## BRM Installer

**_Copyright © Charlie Howard 2016-2022 All rights reserved_**

To the run the install download and run the applicable exe for your operating systems architecture.

When run you will get a choice that allows you to skip installing Kaspersky Internet Security and/or LibreOffice, if left for 120 seconds it will continue and install all programs.

Installs the BRM OEM information, 7zip, Adobe Flash Player, Adobe Reader, Google Chrome, Java, Kaspersky Internet Security 2017, LibreOffice, Microsoft .NET 4.5, Mozilla Firefox, TeamViewer, VLC Media Player.

If run on Windows 7 it disables a number of unnecessary services, sets the default taskbar and installs 3 Windows updates that fix the Windows update service.

If run on Windows 8, 8.1 it changes the default Explorer page to "This PC" and sets the default taskbar.

If run on Windows 10 it disables Windows 10 hibernation mode, changes the default Explorer page to "This PC" and sets the default taskbar.

### Changelog

#### Latest Update

**Version 2.6.0**

- Now unistalls Kaspersky Secure Connection after installing Kaspersky Internet Security 2019.

#### Older Updates

<details markdown="1">
<summary><strong>Version 2.x - The Windows Defender Fix</strong></summary>

**Version 2.5.2 / 2.5.1 / 2.5.0**

- **_2.5.2_** Fixed IP issue with Chandlers Ford.
- **_2.5.1_** LibreOffice will be checked if run from Romsey and unchecked if run from Chandlers Ford.
- **_2.5.0_** Added Mozilla Thunderbird and iTunes. Set LibreOffice to be ticked by default.

**Version 2.4.2 / 2.4.1 / 2.4.0**

- **_2.4.2_** Updated Kaspersky Internet Security to 2019.
- **_2.4.1_** Will now auto-arranges Desktop icons after the installer has finished.
- **_2.4.0_** Deletes "Microsoft Edge" icon from the Desktop in the new April 2018 update of Windows 10.

**Version 2.3.1 / 2.3.0**

- **_2.3.1_** Now disables standby and monitor timeout when plugged in.
- **_2.3.0_** Added "close.ps1" to remove all unnecessary files after installation is complete.

**Version 2.2.4 / 2.2.3 / 2.2.2 / 2.2.1 / 2.2.0**

- **_2.2.4_** Fixed issue with wallpapers hanging if folder already exists.
- **_2.2.3_** Cleaned up spacing in code.
- **_2.2.2_** Fixed birthday Easter egg.
- **_2.2.1_** Removed orphan code.
- **_2.2.0_** Cleaned up code, changed requisites and added more wallpapers.

**Version 2.1.2 / 2.1.1 / 2.1.0**

- **_2.1.2_** Added random wallpaper to checkboxes so you now have choice.
- **_2.1.1_** Added "close.ps1" script that forces a restart of the computer.
- **_2.1.0_** Added feature that sets random wallpaper per machine.

**Version 2.0.3 / 2.0.2 / 2.0.1 / 2.0.0**

- **_2.0.3_** Fixed problem with execution policy not changing.
- **_2.0.2_** Executable now sets execution policy and fixed issue with Kaspersky Internet Kaspersky.
- **_2.0.1_** Added Kaspersky Internet Security 2018 & changed spacing for icons.
- **_2.0.0_** Rewritten executable to work with Windows Defender and download quicker. Removed log file, Apache OpenOffice & WPSOffice.

</details>

<details markdown="1">
<summary><strong>Version 1.x - The Original Release (BRM / CRC Installer)</strong></summary>

**Version 1.12.1 / 1.12.0**

- **_1.12.1_** Fixed crashing issue.
- **_1.12.0_** Added a lot more Windows 10 Tweaks.

**Version 1.11.4 / 1.11.3 / 1.11.2 / 1.11.1 / 1.11.0**

- **_1.11.4_** No longer installs LibreOffice by defualt and added the new Mozilla Firefox Quantum.
- **_1.11.3_** Removed the moving of Windows.Old folders due to permissions issue.
- **_1.11.2_** Added sleep after moving previous "Users" folder.
- **_1.11.1_** Fixed previous "Users" folder not being renamed.
- **_1.11.0_** Installer will check if the programs have installed successfully and notify you of any failures.

**Version 1.10.1 / 1.10.0**

- **_1.10.1_** Now checks for up to 5 previous Windows installations instead of 1.
- **_1.10.0_** Checks for previous Windows installation and then moves old documents to the desktop if it finds any.

**Version 1.9.1 / 1.9.0**

- **_1.9.1_** Installer now tells you local info in text box.
- **_1.9.0_** Added Apache OpenOffice and WPS Office as install options.

**Version 1.8.7 / 1.8.6 / 1.8.5 / 1.8.4 / 1.8.3 / 1.8.2 / 1.8.1 / 1.8.0**

- **_1.8.7_** Fixed an issue where it should be checking IP instead of SSID.
- **_1.8.6_** Replaced SSID check with public IP check so it now works on towers as well as laptops and rearranged installation process.
- **_1.8.5_** Moved location check to run immediately after "Install" is pressed.
- **_1.8.4_** Added form that lets you select your location if it can't find it.
- **_1.8.3_** Added feature to find IP and then install the correct OEM information if Wi-Fi is nto available.
- **_1.8.2_** Fixed crashing issue with Wi-Fi searching.
- **_1.8.1_** Improved taskbar pinning on Windows 7, 8, and 8.1. Reintroduced taskbar pinning for Windows 10.
- **_1.8.0_** Added feature that auto detects current Wi-Fi network, eliminating the need for multiple installers.

**Version 1.7.5 / 1.7.4 / 1.7.3 / 1.7.2 / 1.7.1 / 1.7.0**

- **_1.7.5_** Removed commands that disable some telememtary and Cortana.
- **_1.7.4_** Fixed incorrect wording when installing Mozilla Firefox.
- **_1.7.3_** Fixed command prompt not going invisible on Romsey installer and changed wording for installation.
- **_1.7.2_** Changed directory for icon file.
- **_1.7.1_** Updated exe to include icon and loading animation.
- **_1.7.0_** Added loading form so you know the program is loading.

**Version 1.6.0**

- Made command line invisible for sleaker look.

**Version 1.5.6 / 1.5.5 / 1.5.4 / 1.5.3 / 1.5.2 / 1.5.1 / 1.5.0**

- **_1.5.6_** Fixed crashing issue on Windows 7.
- **_1.5.5_** Fixed problem with Kaspersky and TeamViewer not installing.
- **_1.5.4_** Fixed crashing problem.
- **_1.5.3_** Fixed issue with Documents folder.
- **_1.5.2_** Fixed file cleanup on completion.
- **_1.5.1_** Removed extra lines for downloading files.
- **_1.5.0_** Temporarily removed automatically setting taskbar icons in Windows 10 due to issue and added KIS Chocolatey package.

**Version 1.4.1 / 1.4.0**

- **_1.4.1_** Fixed OEM website HTTPS information.
- **_1.4.0_** Added autoscrolling feature to list box and reduced size of install window.

**Version 1.3.0**

- Renamed to CRC Installer and added new Romsey version.

**Version 1.2.1 / 1.2.0**

- **_1.2.1_** Fixed issue with Google Chrome checksums.
- **_1.2.0_** Replaced text with icon of program for cleaner look.

**Version 1.1.3 / 1.1.2 / 1.1.1 / 1.1.0**

- **_1.1.3_** Fixed crashing issue with icon file.
- **_1.1.2_** Removed exit button and will now close 15 seconds after the install has finished.
- **_1.1.1_** Fixed issue with downloading CleanCF.ps1.
- **_1.1.0_** Programs now install in alphabetical order and added an exit button than cleans up temporary files.

</details>

