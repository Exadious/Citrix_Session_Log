<div align="center">
  <img src="docs/brand/exadious.png" width="136" alt="Exadious">
  <h1>Citrix Session Log</h1>
  <hr width="85%">
  <p>Créez un rapport Windows depuis la session concernée.</p>
  <p>
    <img alt="Script 1.0.1" src="https://img.shields.io/badge/Script-1.0.1-E8212B?style=for-the-badge&amp;labelColor=1B191A">
    <img alt="Shell PowerShell" src="https://img.shields.io/badge/Shell-PowerShell-242122?style=for-the-badge&amp;labelColor=B81721">
  </p>
  <p><a href="sessionlog.ps1">Script</a></p>
  <p><a href="README.md">English</a> · <a href="README.de.md">Deutsch</a> · <strong>Français</strong> · <a href="README.ru.md">Русский</a></p>
</div>

## À propos du projet

Le support peut rapprocher une panne des données de la session. En cas d’échec de l’enregistrement, le rapport indique par exemple les lecteurs réseau et l’espace disponible.

## Fonctionnalités

<p align="left">
  <img width="367" src="docs/features/fr/screen.svg" alt="Inventaire système — Consultez le matériel et la version de Windows.">&nbsp;&nbsp; <img width="367" src="docs/features/fr/list.svg" alt="Données de session — Vérifiez le réseau, les lecteurs et les tickets."></p>

## Démarrage rapide

Enregistrez `sessionlog.ps1` sur le poste concerné. Utilisez Windows PowerShell avec les commandes réseau, CIM et de gestion des périphériques ainsi que `klist`.

Si le nom de session commence par `ICA`, remplacez `PROFILEPATH\DESKTOP\SupportInfo.txt` par un chemin accessible en écriture. Sinon, le script utilise `$env:USERPROFILE\Desktop\SupportInfo.txt`. Vérifiez la redirection du Bureau et sauvegardez le rapport précédent avant de lancer le script depuis son dossier.

~~~powershell
.\sessionlog.ps1
~~~

Vérifiez la date et le contenu du fichier UTF-8. Malgré le message de réussite, des droits ou commandes manquants peuvent laisser des sections vides. Contrôlez les noms, adresses, logiciels, chemins et données Kerberos avant tout envoi par un canal approuvé.

## Contributeurs

Exadious

<div align="center">

EXADIOUS

BUILDING TOOLS. CREATING EXPERIENCES.

Made with passion by Exadious.

</div>
