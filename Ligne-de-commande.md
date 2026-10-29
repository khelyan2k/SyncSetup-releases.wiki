# ⌨️ Ligne de commande

Pour les utilisateurs avancés : lister les logiciels, rechercher des mises à jour, installer ou mettre à jour, exporter et importer un profil ou une liste. Les opérations passent par la même file que l'application (vérification sur le PC, explication en cas d'échec).

## Lancer

`syncsetup.cmd` est installé à côté de `SyncSetup.exe` (par défaut `%LOCALAPPDATA%\Programs\SyncSetup`). Depuis une invite de commandes ou PowerShell :

```bat
"%LOCALAPPDATA%\Programs\SyncSetup\syncsetup.cmd" help
```

Le dossier n'est pas ajouté au `PATH` (aucune modification de Windows) ; pour taper simplement `syncsetup`, ajoutez-le vous-même au `PATH` de votre compte.

## Commandes

| Commande | Rôle |
|---|---|
| `syncsetup list [--installed] [--json]` | Logiciels du catalogue (ou installés seulement), avec la version installée |
| `syncsetup search <texte> [--json]` | Recherche par nom, éditeur, identifiant ou identifiant winget |
| `syncsetup updates [--json]` | Analyse le PC et liste les mises à jour disponibles |
| `syncsetup install <id> [<id>…]` | Installe des logiciels du catalogue (identifiants de `list` / `search`) |
| `syncsetup update <id> [<id>…]` ou `--all` | Met à jour |
| `syncsetup export-profile <nom> <fichier>` | Exporte un profil (`.syncsetup`) |
| `syncsetup import-profile <fichier> [--install]` | Importe un profil ; `--install` installe les logiciels manquants |
| `syncsetup import-list <fichier> [--install]` | Importe un `winget export` (JSON) ou un bundle UniGetUI (`.ubundle` / JSON), crée un profil ; `--install` installe ce qui manque |

Options : `--json` (sortie JSON), `--quiet` (n'affiche que les erreurs), `help`. Les messages suivent la langue choisie dans SyncSetup.

## Codes de retour

| Code | Sens |
|---|---|
| 0 | Succès |
| 1 | Erreur (fichier illisible…) |
| 2 | Commande incorrecte |
| 3 | Logiciel ou profil inconnu, ou recherche sans résultat |
| 4 | Au moins une installation ou mise à jour a échoué (détail affiché) |
| 5 | SyncSetup est ouvert : les commandes qui modifient (`install`, `update`, `import-…`) sont refusées |

## Règles

- Les commandes qui modifient sont refusées tant que SyncSetup est ouvert (zone de notification comprise) : jamais deux files d'opérations en même temps.
- Aucun droit administrateur n'est demandé ; un installateur qui en a besoin affiche lui-même l'invite de Windows.
- `import-…` ne désinstalle ni ne rétrograde jamais rien.

## Exemples

```bat
syncsetup search vlc
syncsetup install vlc 7zip
syncsetup updates --json > mises-a-jour.json
syncsetup update --all --quiet
syncsetup import-list "%USERPROFILE%\Desktop\winget-export.json" --install
```

---

Suite : **[[Confidentialité et sécurité|Confidentialité-et-sécurité]] →**
