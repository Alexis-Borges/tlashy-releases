# Tlashy

Client torrent pour Windows : moteur en Rust, chiffrement des échanges, suivi du ratio, file d'attente, lecture pendant le téléchargement.

## Installer

1. Ouvre `latest.json` pour connaître la version à jour, puis télécharge `TlashySetup.exe` dans le dossier de cette version.
2. Lance-le. Windows peut afficher « Windows a protégé votre ordinateur », parce que l'installeur n'est pas signé : clique sur « Informations complémentaires », puis « Exécuter quand même ».

Pas besoin d'être administrateur. Il faut Windows 10 ou 11, 64 bits.

Pour vérifier le fichier avant de le lancer, compare son empreinte avec le `sha256` de `latest.json` :

```powershell
Get-FileHash .\TlashySetup.exe
```

Ensuite, Tlashy se met à jour tout seul depuis ce dépôt. Ça se coupe dans Paramètres, Version.

## Sources

Tlashy est livré sans aucune source de recherche. Les liens magnet et les fichiers `.torrent` marchent tout de suite. Pour chercher depuis l'appli, branche ton propre indexeur Torznab (Prowlarr, Jackett, ton tracker) dans les paramètres.

Télécharge et partage seulement ce que tu as le droit de partager.

## Données

Tes réglages, tes clés et ton historique restent sur ton PC. Tlashy n'envoie aucune statistique.

## Un souci ?

Paramètres, Version, « Copier le rapport » : version, réglages et journal, sans titre de torrent ni clé.

## Licence

MIT. Dérivé de [torlink](https://github.com/baairon/torlink). Les licences des composants sont installées avec l'appli, dans `LICENCES.txt`.
