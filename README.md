# Vélin

Lecteur et éditeur PDF pour Windows.

Ce dépôt ne contient que les versions publiées de Vélin : l'installateur, l'exécutable portable et les sommes de
contrôle. Le code source est privé.

## Installer

1. Ouvrez la page [Releases](https://github.com/Ickyro/velin-versions/releases/latest).
2. Téléchargez `Velin-Setup-<version>.exe` et lancez-le. Windows peut afficher « Windows a protégé votre ordinateur » :
   l'installateur n'a pas de certificat de signature de code. Cliquez sur « Informations complémentaires », puis
   « Exécuter quand même ».

Vélin vérifie ensuite lui-même les nouvelles versions (une fois par jour, désactivable dans Préférences) et ne
propose que celles signées avec sa clé de mise à jour.

## Vérifier un fichier

`SHA256SUMS.txt` donne l'empreinte de chaque fichier. Dans PowerShell :

```
Get-FileHash .\Velin-Setup-<version>.exe
```

L'empreinte affichée doit être celle du fichier `SHA256SUMS.txt` de la même version.
