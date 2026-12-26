<div align="center">
  <img src="docs/brand/exadious.png" width="136" alt="Exadious">
  <h1>Citrix Session Log</h1>
  <hr width="85%">
  <p>Create a Windows support report from the affected session.</p>
  <p>
    <img alt="Script 1.0.1" src="https://img.shields.io/badge/Script-1.0.1-E8212B?style=for-the-badge&amp;labelColor=1B191A">
    <img alt="Shell PowerShell" src="https://img.shields.io/badge/Shell-PowerShell-242122?style=for-the-badge&amp;labelColor=B81721">
  </p>
  <p><a href="sessionlog.ps1">Script</a> · <a href="#quick-start">Setup</a></p>
  <p><strong>English</strong> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.ru.md">Русский</a></p>
</div>

## About the project

Help desk staff can use a single text file to compare a reported problem with the environment in which it occurred. For example, the drive section shows the mapped location and available space when a user cannot save a file.

## Features

<p align="left">
  <img width="367" src="docs/features/en/screen.svg" alt="System inventory — Check hardware, Windows build and peripherals.">&nbsp;&nbsp; <img width="367" src="docs/features/en/list.svg" alt="Session details — Review network settings, drives and ticket metadata."></p>

## Quick start

1. Save [sessionlog.ps1](sessionlog.ps1) on the affected Windows machine. Use Windows PowerShell with the networking, CIM and device cmdlets and `klist` available.
2. For sessions whose name starts with `ICA`, replace the literal `PROFILEPATH\DESKTOP\SupportInfo.txt` in your local copy with a writable destination. Other sessions use `$env:USERPROFILE\Desktop\SupportInfo.txt`. Check redirected desktops and save any previous report first.
3. From the script directory, run the following command.

```powershell
.\sessionlog.ps1
```

Open the UTF-8 report and verify its timestamp. A missing cmdlet or insufficient permissions can leave sections blank even if the script prints a success message. Check the file itself before sending it.

**Share only through an approved support channel.** Review usernames, network addresses, software, mapped paths and Kerberos ticket details before sharing.

## Contributors

Exadious

<div align="center">

EXADIOUS

BUILDING TOOLS. CREATING EXPERIENCES.

Made with passion by Exadious.

</div>
