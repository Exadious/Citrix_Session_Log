<div align="center">
  <img src="docs/brand/exadious.png" width="136" alt="Exadious">
  <h1>Citrix Session Log</h1>
  <hr width="85%">
  <p>Создайте отчёт для поддержки Windows в проблемном сеансе.</p>
  <p>
    <img alt="Script 1.0.1" src="https://img.shields.io/badge/Script-1.0.1-E8212B?style=for-the-badge&amp;labelColor=1B191A">
    <img alt="Shell PowerShell" src="https://img.shields.io/badge/Shell-PowerShell-242122?style=for-the-badge&amp;labelColor=B81721">
  </p>
  <p><a href="sessionlog.ps1">Скрипт</a></p>
  <p><a href="README.md">English</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <strong>Русский</strong></p>
</div>

## О проекте

Служба поддержки может сопоставить сбой с параметрами сеанса. Например, при ошибке сохранения в отчёте можно проверить подключённые диски и свободное место.

## Возможности

<p align="left">
  <img width="367" src="docs/features/ru/screen.svg" alt="Сведения о системе — Проверьте оборудование и сборку Windows.">&nbsp;&nbsp; <img width="367" src="docs/features/ru/list.svg" alt="Параметры сеанса — Проверьте сеть, диски и данные билетов Kerberos."></p>

## Быстрый старт

Сохраните `sessionlog.ps1` на нужном компьютере. В Windows PowerShell понадобятся командлеты для работы с сетью, CIM и устройствами, а также `klist`.

Если имя сеанса начинается с `ICA`, замените `PROFILEPATH\DESKTOP\SupportInfo.txt` на доступный для записи путь. Иначе используется `$env:USERPROFILE\Desktop\SupportInfo.txt`. Проверьте перенаправление рабочего стола и сохраните старый отчёт перед запуском из папки скрипта.

~~~powershell
.\sessionlog.ps1
~~~

Проверьте дату и содержимое файла UTF-8. Даже при сообщении об успехе разделы могут быть пустыми из-за отсутствия прав или командлетов. Проверьте имена, адреса, программы, пути и данные Kerberos перед передачей по разрешённому каналу поддержки.

## Участники

Exadious

<div align="center">

EXADIOUS

BUILDING TOOLS. CREATING EXPERIENCES.

Made with passion by Exadious.

</div>
