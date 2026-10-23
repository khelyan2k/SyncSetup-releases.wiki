# 💾 Sauvegardes et transfert

![Sauvegardes](https://raw.githubusercontent.com/khelyan2k/SyncSetup-releases/main/assets/screenshots/fr/08-backups.png)

## Ce qui peut être sauvegardé

**76 navigateurs, applications et jeux**, en quatre groupes :

| Groupe | Exemples |
|---|---|
| **Navigateurs** | Chrome, Edge, Brave, Firefox, Opera… — favoris, préférences, liste et réglages des extensions, moteurs de recherche, page Nouvel onglet |
| **Applications** | Discord (et Canary, PTB, Vencord, Equicord, BetterDiscord, Vesktop), Spotify et Spicetify, OBS Studio, Notepad++, ShareX, PowerToys, Thunderbird… |
| **Développement** | VS Code, IDE JetBrains, Terminal Windows, Git, Sublime Text, Zed… |
| **Jeux** | Mondes Minecraft, collections Steam, réglages de VALORANT, League of Legends, Rocket League, Fortnite, Roblox… |

Les logiciels absents de votre PC sont grisés, pour que vous sachiez ce qui est couvert.

> [!IMPORTANT]
> Les sauvegardes ne contiennent **jamais** de mot de passe, de cookie, de données de paiement ni de session de connexion. Les éléments qui peuvent contenir des données privées (autorisations des sites, onglets ouverts) sont marqués **privé** et décochés par défaut.

## Faire une sauvegarde

1. **Sauvegardes › Nouvelle sauvegarde**.
2. Utilisez une sélection rapide (**Recommandée**, Tout, Navigateurs, Applications, Développement, Jeux) ou cochez ce que vous voulez, logiciel par logiciel.
3. Donnez-lui un nom si vous voulez (par exemple « Avant réinstallation »), puis **Sauvegarder la sélection**.

Chaque sauvegarde a son **intégrité vérifiée** (SHA-256).

## Restaurer

**Sauvegardes › Mes sauvegardes** → choisissez une sauvegarde → **Restaurer**. Vous pouvez tout restaurer ou seulement certains éléments. Si un logiciel est ouvert, SyncSetup le ferme d'abord puis le rouvre après. La restauration fonctionne sur le même PC ou sur **un autre**.

## Où sont rangées les sauvegardes

Par défaut dans `%APPDATA%\syncsetup\Sauvegardes`. Vous pouvez choisir un autre dossier — un dossier **OneDrive** (ou autre dossier synchronisé) est un moyen simple de retrouver vos sauvegardes sur un autre PC.

## Passer à un nouveau PC

| Étape | Sur l'ancien PC | Sur le nouveau PC |
|---|---|---|
| 1 | **Paramètres › Import / export › Exporter toutes les données de SyncSetup** — un `.zip` avec vos paramètres, profils et sauvegardes de logiciels | Installez SyncSetup |
| 2 | Copiez le `.zip` (clé USB, cloud…) | **Importez-le** et choisissez ce que vous récupérez |
| 3 | | Ouvrez votre profil → **Installer les manquants** |
| 4 | | **Sauvegardes › Mes sauvegardes** → **Restaurer** |

## Sauvegarde en ligne (facultative)

Désactivée par défaut. Dans **Compte**, vous pouvez activer :

- un **Gist GitHub secret** — vos logiciels, paquets et, si vous voulez, profils et paramètres (un fichier par PC). Connexion par le navigateur, par code, ou par un jeton limité au droit *gist* ;
- votre **compte SyncSetup**, pour synchroniser les profils entre vos PC.

---

Suite : **[[Optimisation]] →**
