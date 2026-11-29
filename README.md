![BLACKARCH OPS | BlackArch Installation Guide](file_00000000674881f5bdb2daeab6e9f347.png)

<h1 align="center">BlackArch Installation Guide</h1>

<p align="center"><strong>BLACKARCH OPS | Research &amp; Investigation</strong></p>

<p align="center">
<img alt="Linux" src="https://img.shields.io/badge/Linux-101015?style=for-the-badge&amp;logo=linux&amp;logoColor=E82127">
<img alt="BlackArch" src="https://img.shields.io/badge/BlackArch-101015?style=for-the-badge&amp;logo=archlinux&amp;logoColor=E82127">
<img alt="Arch Linux" src="https://img.shields.io/badge/Arch_Linux-101015?style=for-the-badge&amp;logo=archlinux&amp;logoColor=E82127">
<img alt="XFCE" src="https://img.shields.io/badge/XFCE-101015?style=for-the-badge&amp;logo=xfce&amp;logoColor=E82127">
<img alt="UEFI" src="https://img.shields.io/badge/UEFI-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiBmaWxsPSJub25lIiBzdHJva2U9IiNFODIxMjciIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cmVjdCB4PSI0IiB5PSIzIiB3aWR0aD0iMTYiIGhlaWdodD0iMTgiIHJ4PSIyIi8%2BPHBhdGggZD0ibTggMTIgMyAzIDUtNk04IDZoOCIvPjwvc3ZnPg%3D%3D">
<img alt="LUKS" src="https://img.shields.io/badge/LUKS-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiBmaWxsPSJub25lIiBzdHJva2U9IiNFODIxMjciIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cmVjdCB4PSI1IiB5PSIxMCIgd2lkdGg9IjE0IiBoZWlnaHQ9IjExIiByeD0iMiIvPjxwYXRoIGQ9Ik04IDEwVjZhNCA0IDAgMCAxIDggMHY0TTEyIDE0djMiLz48L3N2Zz4%3D">
<img alt="NVMe" src="https://img.shields.io/badge/NVMe-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiBmaWxsPSJub25lIiBzdHJva2U9IiNFODIxMjciIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cmVjdCB4PSIzIiB5PSI1IiB3aWR0aD0iMTgiIGhlaWdodD0iMTQiIHJ4PSIzIi8%2BPHBhdGggZD0iTTMgMTNoMThtLTEzIDNoMW0zIDBoMSIvPjwvc3ZnPg%3D%3D">
<img alt="Security" src="https://img.shields.io/badge/Security-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiBmaWxsPSJub25lIiBzdHJva2U9IiNFODIxMjciIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cGF0aCBkPSJNMTIgMmw5IDR2NmMwIDUtNCA4LTkgMTAtNS0yLTktNS05LTEwVjZ6TTggMTJsMyAzIDUtNiIvPjwvc3ZnPg%3D%3D">
</p>

[Español](README.es.md) · [Official BlackArch guide](https://blackarch.org/guide.html)

Independent native BlackArch Linux installation documentation, based on historical workstation observations and a separately labeled proposed installation workflow.

## Historical reference workstation

| Component | Recorded configuration |
|:---| --- |
| Device | ThinkPad X1 Carbon Gen 10 |
| Boot | UEFI |
| Storage | NVMe, LUKS encrypted root, ext4 |
| Desktop | XFCE |
| Kernel | Linux Hardened (September 18, 2026 record) |

The complete original installation transcript is unavailable. No fresh installation has been performed for this publication.

## Documentation

- [Historical installation record](docs/historical-installation.md)
- [New installation planning](docs/installation.md)
- [Read-only verification](docs/verification.md)
- [Security policy](SECURITY.md)

**Warning:** partitioning and formatting can permanently erase data. Follow current upstream instructions and verify backups before installation.

## BLACKARCH OPS portfolio

[Main profile](https://github.com/Sylviomanuel-netizen) · [BlackArch-Android](https://github.com/Sylviomanuel-netizen/BlackArch-Android) · [RestlessOS-Moto-G-2025](https://github.com/Sylviomanuel-netizen/RestlessOS-Moto-G-2025) · [BlackArch-OPS-Dotfiles](https://github.com/Sylviomanuel-netizen/BlackArch-OPS-Dotfiles) · [GrapheneOS-Installation-Guide](https://github.com/Sylviomanuel-netizen/GrapheneOS-Installation-Guide) · [GrapheneOS-Privacy-Guide](https://github.com/Sylviomanuel-netizen/GrapheneOS-Privacy-Guide.) · [Whonix-Installation-Guide](https://github.com/Sylviomanuel-netizen/Whonix-Installation-Guide) · [BlackArch-LUKS-Encryption](https://github.com/Sylviomanuel-netizen/BlackArch-LUKS-Encryption)

Independent educational project, not affiliated with BlackArch or Arch Linux.
