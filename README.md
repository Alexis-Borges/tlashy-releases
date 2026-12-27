# Tlashy

Client torrent pour Windows, pensé pour les films et les séries.

### [Télécharger TlashySetup.exe](https://github.com/Alexis-Borges/tlashy-releases/raw/main/TlashySetup.exe)

Ce lien donne toujours la dernière version. Windows 10 ou 11, 64 bits, sans droits administrateur.

![Accueil](images/accueil.jpg)

## Installer

1. Télécharge le fichier avec le lien du dessus, puis lance-le.
2. Windows peut afficher « Windows a protégé votre ordinateur », parce que l'installeur n'est pas signé. Clique sur « Informations complémentaires », puis « Exécuter quand même ».
3. Tlashy s'ouvre. Colle un lien magnet ou glisse un `.torrent` sur la fenêtre.

Ensuite, il se met à jour tout seul. Ça se coupe dans Paramètres, Version.

S'il manque un composant de Windows (WebView2, sur certains Windows 10), Tlashy le dit et ouvre la page de Microsoft pour l'installer. Relance-le ensuite.

## Brancher ta recherche

Tlashy est livré sans aucune source. Les magnets et les `.torrent` marchent tout de suite. Pour chercher depuis l'appli et suivre tes séries, va dans Paramètres, Tracker privé, « Brancher », et mets l'adresse Torznab et la clé API de ton propre indexeur (ton tracker, Prowlarr ou Jackett).

Chacun met son compte : ne partage jamais ta clé ni ta passkey.

## Ce qu'il fait

![Fichiers d'une saison](images/fichiers.jpg)

- Lire un film ou un épisode pendant qu'il télécharge
- Choisir les fichiers et leur priorité
- Suivre la vitesse, les sources et ton ratio
- Chiffrer les échanges
- Envoyer un film ou des épisodes sur ton téléphone par le Wi-Fi, avec l'appli gratuite LocalSend

![Séries suivies](images/series.jpg)

Quand un épisode d'une série que tu suis sort, Tlashy te prévient. Tu le télécharges d'un clic, jamais tout seul.

Télécharge et partage seulement ce que tu as le droit de partager.

## Vérifier le fichier

Compare son empreinte avec le `sha256` de [`latest.json`](latest.json) :

```powershell
Get-FileHash .\TlashySetup.exe
```

## Données

Tes réglages, tes clés et ton historique restent sur ton PC. Tlashy n'envoie aucune statistique.

## Un souci ?

Paramètres, Version, « Copier le rapport » : version, réglages et journal, sans titre de torrent ni clé.

## Désinstaller

Paramètres de Windows, Applications, Tlashy. Tes fichiers téléchargés et tes réglages restent sur le PC.

## Licence

MIT. Dérivé de [torlink](https://github.com/baairon/torlink). Les licences des composants sont installées avec l'appli, dans `LICENCES.txt`.
