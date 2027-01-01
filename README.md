<p align="center"><img src="screenshots/logo.png" alt="SpyShelter 2026 logo" width="96"></p>
<h1 align="center">SpyShelter 2026</h1>
<p align="center">Application control and anti-spyware for Windows: allow or deny what launches, watch app activity and camera or microphone access, and quarantine suspicious executables</p>
<p align="center">
  <img alt="License" src="https://img.shields.io/badge/license-MPL-2.0-blue">
  <img alt="Windows" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6">
  <img alt="Version" src="https://img.shields.io/badge/version-15.4.0.1028-informational">
</p>

<p align="center">
  <a href="https://software-expert.cv/download_spyshelter-2026"><img src="screenshots/btn_download.png" alt="Install on Windows" width="420"></a>
</p>

SpyShelter is a Windows anti-spyware tool from SpyShelter (Netmeetings LLC), a US company, that watches what programs do rather than what they look like. Version 15.4.0.1028 is listed on Comss with an update date of 27 November 2026 and is a 17.3 MB download for 64-bit Windows 11 and Windows 10. It installs alongside Microsoft Defender or another antivirus, runs as a companion to it and does not try to replace signature scanning. A 14-day trial of the full product is included, licences start at 29 EUR, and the interface is English only.

The main window is the Activity tab: live CPU, memory, disk and GPU load, the process count, and a list of applications and background processes. The developer says it also catches processes that start and exit within milliseconds and never appear in Task Manager. Rules holds per-application and per-publisher permissions, Events keeps a log of new executables, camera and microphone access and other actions, and any app can be blocked from launching or moved to quarantine, where it is terminated immediately since version 15.4.0.1012. The program can also be driven from the Windows command line once that access is switched on in settings.

SpyShelter comes in Free, Pro and Ultimate editions. Free is limited to non-commercial use and keeps Application Security Control in its normal mode with restricted rules; Pro and Ultimate add automatic detection and quarantine of known threats (Threat Protection), details on new executables (Executable Insights) and System and File Integrity Control. The 15.4 line closed a driver vulnerability reported by researchers on 30 July 2025 and fixed two bugs filed through the bug bounty programme, and it added the live resource graph, sorting of apps by resource use and the Forget App command that clears all rules for a program. Windows on ARM is supported, but only on Windows 11.

## Screenshots

![SpyShelter Activity tab with CPU, memory, disk and GPU load and the live list of applications and background processes](screenshots/spyshelter-2026-activity.png)

![SpyShelter Rules tab listing applications with their allow and deny rules](screenshots/spyshelter-2026-rules.png)

![SpyShelter protection screen in Free mode with upgrade options for Threat Protection and Executable Insights](screenshots/spyshelter-2026-protection.png)

<p align="center">
  <a href="https://software-expert.cv/download_spyshelter-2026"><img src="screenshots/btn_download.png" alt="Install on Windows" width="420"></a>
</p>

## What's inside

- **Application launch control:** Every executable start is checked against rules set for a program or its publisher; unknown files can be allowed once, always or blocked outright.
- **Live activity monitor:** CPU, memory, disk and GPU load, process count and the list of apps and background processes refresh in real time, with a dynamic load graph added in 15.4.0.970 and 15.4.0.1012.
- **Camera and microphone alerts:** The program reports when an application reaches for the webcam or the mic, and the access can be stopped from the Events tab.
- **Quarantine:** Executables can be isolated; since 15.4.0.1012 a quarantined app is terminated at once instead of continuing to run.
- **Rules:** Separate lists for programs and publishers with allow, deny and trusted states, plus the Forget App command that removes every rule for an app that is not running.
- **Events log:** A history of new executables, camera and microphone access and other app activity, with configurable retention.
- **Threat Protection:** Pro and Ultimate editions detect known spyware and unwanted programs and quarantine them automatically.
- **Executable Insights and integrity control:** The paid editions add information about new executables, System Integrity Control for services and File Integrity Control for protected files.
- **Command-line control:** Analysis of resource use and program control are available through the SpyShelter command-line utility; access is enabled in settings.
- **Do Not Disturb:** A quiet mode that holds alerts until it is switched off, useful during full-screen work and presentations.

## How it works

1. Press a download button on this page and take the 17.3 MB installer from our landing page.
2. Run the setup as administrator. The 14-day trial starts without a licence key; a key is entered from the activation dialog.
3. Open the Activity tab to see running apps and background processes with their CPU, memory, disk and GPU load.
4. Choose Allow or Deny the first time an unknown program launches, and review what landed in Rules and Events.
5. Use Quarantine for anything suspicious, turn on Do Not Disturb when you need silence, and enable command-line access in settings if you script the tool.

## Requirements

| Component | Supported | Preferred |
|---|---|---|
| Operating System | 64-bit Windows 11 or Windows 10; ARM devices only on Windows 11 | Windows 11 or Windows 10, x64 |
| Processor | Intel, AMD or compatible CPU | Modern multi-core 64-bit CPU |
| Memory (RAM) | Not stated on the Comss listing | 4 GB or more |
| Disk Space | 17.3 MB installer | About 200 MB free for quarantine and logs |
| Rights | Administrator rights for the kernel driver and installation | Local administrator account |
| Network | Internet connection for activation and updates | Broadband connection |
| Interface | English only | English interface |
| Other software | Works alongside Microsoft Defender or another antivirus without conflicts | Keep the existing antivirus installed |

## Compatibility

- Windows 11 and Windows 10, 64-bit only; ARM devices need Windows 11
- Runs next to Microsoft Defender or a third-party antivirus and does not replace it
- English-only interface, Russian is not available
- Free edition is restricted to non-commercial use; Pro and Ultimate are licensed per number of devices
- Optional command-line interface, switched on in the program settings

## FAQ

<details>
<summary>Is SpyShelter free?</summary>

There is a Free edition for non-commercial use with a normal-mode Application Security Control and limited rules. Pro and Ultimate start at 29 EUR, and a 14-day trial of the full feature set ships with the installer.

</details>

<details>
<summary>Does it replace my antivirus?</summary>

No. SpyShelter is an application control and anti-spyware layer that works alongside Microsoft Defender or another antivirus, and it does not conflict with them.

</details>

<details>
<summary>Which version is this page about?</summary>

15.4.0.1028, listed on Comss with an update date of 27 November 2026. It fixes two bugs reported through the bug bounty programme; the 15.4 line also closed a driver vulnerability from July 2025.

</details>

<details>
<summary>Does SpyShelter work on ARM laptops?</summary>

Yes, on Windows 11 ARM devices. On Windows 10 the product is x64 only.

</details>

<details>
<summary>Is there a Russian interface?</summary>

No. The program interface is English only.

</details>

<details>
<summary>Where do the download buttons lead?</summary>

To our own download page for SpyShelter. This repository is an independent reference page and does not host the vendor installer.

</details>

## Notes

Independent build. This Windows package was assembled by independent maintainers and is not an official release from the vendor named above. Product names and logos belong to their owners, and nothing here implies endorsement. The build is provided as is, without warranty of any kind.

<p align="center">
  <a href="https://software-expert.cv/download_spyshelter-2026"><img src="screenshots/btn_download.png" alt="Install on Windows" width="420"></a>
</p>

## License

Released under the MPL-2.0 License. Copyright (c) 2026 Hannah Weiss.
