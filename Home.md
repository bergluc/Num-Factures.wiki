# Documentation de la solution

## Script Powershell
### Configuration du serveur
`PS> Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope LocalMachine`
### Script de numérisation et copie de fichiers
### Script de nettoyage de l'historique
## Tâches planifiées
## Configuration des imprimantes
### Configuration pour Toshiba e-Studio 357
1. Aller sur la page de configuration
1. Cliquer sur connexion
1. Entrer le code administrateur
1. Cliquer sur l'onglet enregistrement
1. Choisir un groupe non utilisé (non défini) --> 002
1. Saisir **Facturation** comme nom et cliquer sur le bouton **Enregistrer**
1. Cliquer sur le lien du groupe nouvellement créé, **Facturation**
1. Créer un modèle en cliquant sur une case grise
1. Cocher les cases **Scanner** et **Enreg. comme fichier** et cliquer sur le bouton **Agent sélectionné**
1. Ajuster la configuration par les valeurs surlignées sur la capture d'écran en cliquant sur les boutons **Paramètres du panneau**, **Configurer Enreg. comme fichier** puis **Configurer la numérisation**
1. Cliquer sur **Enregistrer** pour sauvegarder le modèle

[Capture de l'écran de configuration du Toshiba e-Studio 357](https://github.com/bergluc/Num-Factures/blob/master/Capture%20%C3%A9cran%20Toshiba%20e-Studio%20357.png)

## Nomenclature et indexation du dossier de recherche
### Indexation des fichiers
1. Clic droit sur le dossier à indexer, puis Propriété
1. Sélectionner Onglet général, puis cliquer sur le bouton Avancé
1. Cocher la case Autoriser l'indexation du contenu de ce fichier en plus des propriété de fichier
1. Sélectionner pour le dossier et les sous-dossiers
1. Cliquer sur Appliquer et OK
## Logiciel de numérisation - Tesseract
### Version installée

    tesseract-ocr-w64-setup-v5.0.0-alpha.20200328.exe (64 bit)

**Note de l'éditeur pour l'installateur Windows :**

`We don't provide an installer for Tesseract 4.1.0 because we think that the latest version 5.0.0-alpha is better for most Windows users in many aspects (functionality, speed, stability). Version 4.1 is only needed for people who develop software based on the Tesseract API and who need 100 % API compatibility with version 4.0.`

