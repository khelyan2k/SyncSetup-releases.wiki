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
3. Ouvrez SyncSetup. Au premier lancement, il vous demande votre **profil de performances** (voir [[Premiers pas|Premiers-pas]]).

Ensuite, SyncSetup **se met à jour tout seul** — plus besoin de le retélécharger.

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

SyncSetup vérifie ses propres mises à jour. Dans **Paramètres › Mises à jour et versions**, vous choisissez si elles s'installent automatiquement, sont seulement proposées, ou sont désactivées. Chaque téléchargement est vérifié (SHA-512) avant d'être installé, et vous pouvez revenir à n'importe quelle version précédente depuis la même page.

## Désinstaller

**Paramètres Windows › Applications › Applications installées › SyncSetup › Désinstaller.**

Vos réglages et sauvegardes restent dans `%APPDATA%\syncsetup` : rien n'est perdu si vous le réinstallez. Supprimez ce dossier pour tout effacer.

---

Suite : **[[Premiers pas|Premiers-pas]] →**
