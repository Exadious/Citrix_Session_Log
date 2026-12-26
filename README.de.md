<div align="center">
  <img src="docs/brand/exadious.png" width="136" alt="Exadious">
  <h1>Citrix Session Log</h1>
  <hr width="85%">
  <p>Erstelle einen Windows-Supportbericht direkt in der betroffenen Sitzung.</p>
  <p>
    <img alt="Script 1.0.1" src="https://img.shields.io/badge/Script-1.0.1-E8212B?style=for-the-badge&amp;labelColor=1B191A">
    <img alt="Shell PowerShell" src="https://img.shields.io/badge/Shell-PowerShell-242122?style=for-the-badge&amp;labelColor=B81721">
  </p>
  <p><a href="sessionlog.ps1">Skript</a></p>
  <p><a href="README.md">English</a> · <strong>Deutsch</strong> · <a href="README.fr.md">Français</a> · <a href="README.ru.md">Русский</a></p>
</div>

## Über das Projekt

Der Support kann die gemeldete Störung mit den Systemdaten zum Zeitpunkt des Problems vergleichen. Wenn das Speichern fehlschlägt, zeigt der Bericht beispielsweise Laufwerkszuordnungen und freien Speicherplatz.

## Funktionen

<p align="left">
  <img width="367" src="docs/features/de/screen.svg" alt="Systemübersicht — Prüfe Hardware, Windows-Build und Peripherie.">&nbsp;&nbsp; <img width="367" src="docs/features/de/list.svg" alt="Sitzungsdaten — Prüfe Netzwerk, Laufwerke und Ticketdaten."></p>

## Schnellstart

Speichere `sessionlog.ps1` auf dem betroffenen Windows-Rechner. Verwende Windows PowerShell mit Netzwerk-, CIM- und Geräte-Cmdlets sowie `klist`.

Beginnt der Sitzungsname mit `ICA`, ersetze `PROFILEPATH\DESKTOP\SupportInfo.txt` lokal durch einen beschreibbaren Pfad. Sonst gilt `$env:USERPROFILE\Desktop\SupportInfo.txt`. Prüfe umgeleitete Desktops und sichere vorhandene Berichte vor dem Aufruf im Skriptordner.

~~~powershell
.\sessionlog.ps1
~~~

Prüfe Zeitstempel und Inhalt der UTF-8-Datei. Trotz Erfolgsmeldung können bei fehlenden Rechten oder Cmdlets Abschnitte leer bleiben. Prüfe Benutzernamen, Adressen, Software, Pfade und Kerberos-Daten vor der Weitergabe über einen freigegebenen Supportkanal.

## Mitwirkende

Exadious

<div align="center">

EXADIOUS

BUILDING TOOLS. CREATING EXPERIENCES.

Made with passion by Exadious.

</div>
