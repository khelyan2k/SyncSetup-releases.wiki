# 📥 Installer SyncSetup

## Configuration requise

| | |
|---|---|
| **Système** | Windows 10 ou Windows 11, 64 bits |
| **winget** | Inclus dans Windows 11 et dans Windows 10 à jour (c'est le *Programme d'installation d'application* du Microsoft Store) |
| **Droits** | Un compte Windows normal suffit — aucun droit administrateur pour installer SyncSetup |
| **Prix** | Gratuit, sans compte |

## Installer en 3 étapes

1. Ouvrez la **[dernière version](https://github.com/khelyan2k/SyncSetup-releases/releases/latest)** et téléchargez **`SyncSetup-Setup-x.y.z.exe`** (dans *Assets*).
2. Lancez-le et suivez l'installateur. SyncSetup s'installe pour votre compte Windows uniquement.
3. Ouvrez SyncSetup. Au premier lancement, il vous demande votre **profil de performances**, puis propose un court **tutoriel** (voir [[Premiers pas|Premiers-pas]]).

Ensuite, SyncSetup **se met à jour tout seul** — plus besoin de le retélécharger.

## Ce que demande l'installateur

| Page | Rôle |
|---|---|
| **Langue** | Français ou anglais. Mémorisée : le prochain installateur, le désinstallateur et SyncSetup utilisent la même. |
| **Conditions d'utilisation** | Les [conditions](https://github.com/khelyan2k/SyncSetup-releases/blob/main/CONDITIONS_UTILISATION.md) (aussi dans SyncSetup › À propos). |
| **Dossier** | Où installer (votre dossier utilisateur par défaut). |
| **Droits administrateur** (facultatif, décoché) | Permet à SyncSetup de lancer les installateurs sans invite Windows à chaque fois. Sans eux, Windows ne demande que quand un installateur en a besoin. |
| **Fin** | Cochés par défaut : lancer SyncSetup, lancer au démarrage de Windows, raccourci Bureau, raccourci menu Démarrer. Décochez ce que vous ne voulez pas — modifiable ensuite dans **Paramètres › Démarrage et raccourcis** ; un raccourci retiré ne revient pas avec les mises à jour. |

Pour les administrateurs : installation silencieuse avec `/S --ss-desktop=0|1 --ss-startmenu=0|1 --ss-startup=0|1`.

## Déjà installé ?

Relancer l'installateur affiche la version installée et propose de :

- **Mettre à niveau** (ou réinstaller / installer une version plus ancienne, selon le fichier lancé),
- **Réparer** : recopie tous les fichiers de l'application, restaure les raccourcis choisis, puis SyncSetup répare ses données, ses paramètres, ses tâches planifiées et son intégration à Windows — **rien n'est effacé**,
- **Rechercher une mise à jour** (ouvre SyncSetup, qui la cherche),
- **Désinstaller** (voir plus bas).

## Vérifier le téléchargement

Chaque version indique l'empreinte **SHA256** de chaque fichier, dans `SHA256SUMS.txt` et dans la section « Vérification d'intégrité » de ses notes. Pour vérifier votre fichier, dans PowerShell :

```powershell
Get-FileHash .\SyncSetup-Setup-x.y.z.exe -Algorithm SHA256
```

ou dans l'invite de commandes :

```bat
certutil -hashfile SyncSetup-Setup-x.y.z.exe SHA256
```

Les deux empreintes doivent être identiques. Les mises à jour automatiques de SyncSetup font ce contrôle toutes seules (SHA-512).

## « Windows a protégé votre ordinateur »

L'installateur n'est pas encore signé (un certificat de signature coûte cher pour un projet gratuit) : Microsoft SmartScreen peut afficher une fenêtre bleue la première fois.

1. Cliquez sur **Informations complémentaires**.
2. Vérifiez qu'il s'agit bien de l'installateur SyncSetup que vous venez de télécharger.
3. Cliquez sur **Exécuter quand même**.

Cet avertissement ne concerne que l'installateur. Il ne veut pas dire qu'un problème a été trouvé dans le fichier : SmartScreen ne connaît simplement pas encore les programmes récents non signés.

## Mon antivirus détecte SyncSetup

Certains antivirus utilisent des *heuristiques* (des suppositions) plutôt que de vraies signatures. La fonction de sauvegarde de SyncSetup lit les dossiers où les navigateurs rangent leurs réglages — exactement ceux que regarderait un voleur de mots de passe — et une heuristique peut donc le confondre avec l'un d'eux. C'est un **faux positif** : SyncSetup ne copie jamais de mots de passe, de cookies ni de sessions de connexion (voir [[Confidentialité et sécurité|Confidentialité-et-sécurité]]).

Ce que vous pouvez faire :

- Téléchargez SyncSetup **uniquement** depuis cette page GitHub.
- Signalez le faux positif à l'éditeur de votre antivirus (la plupart ont un formulaire gratuit — Kaspersky : [opentip.kaspersky.com](https://opentip.kaspersky.com)).
- [Ouvrez un ticket](https://github.com/khelyan2k/SyncSetup-releases/issues) avec le nom de la détection pour qu'elle soit suivie.

## Mettre à jour SyncSetup

SyncSetup vérifie ses propres mises à jour. Dans **Paramètres › Mises à jour de SyncSetup**, vous choisissez si elles s'installent automatiquement, sont seulement proposées, ou sont désactivées. Chaque téléchargement est vérifié (SHA-512) avant d'être installé, et vous pouvez revenir à n'importe quelle version précédente depuis la même page.

Après une mise à jour, une fenêtre **Quoi de neuf** présente les changements de la nouvelle version, **une seule fois**, au premier lancement (jamais après une première installation). Toutes les notes restent sur la page **Nouveautés**.

## Désinstaller

**Paramètres Windows › Applications › Applications installées › SyncSetup › Désinstaller** (ou relancez l'installateur). Vous choisissez :

- **Conserver mes données** (par défaut) : l'application, ses raccourcis, son lancement au démarrage et ses tâches planifiées sont retirés ; paramètres, profils, historique et sauvegardes restent pour une réinstallation.
- **Tout supprimer** : efface aussi `%APPDATA%\syncsetup`, `%LOCALAPPDATA%\syncsetup-updater` et les réglages de SyncSetup dans le registre, après une confirmation (réponse par défaut : Non). Une case permet de **garder vos sauvegardes de logiciels**. Un dossier de sauvegarde choisi ailleurs, vos logiciels installés et les données des autres programmes ne sont jamais touchés.

---

Suite : **[[Premiers pas|Premiers-pas]] →**
