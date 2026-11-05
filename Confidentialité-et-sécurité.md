# 🔒 Confidentialité et sécurité

## En bref

- ✅ **Aucun compte obligatoire, aucune publicité, aucune télémétrie.**
- ✅ Les logiciels viennent uniquement de **sources officielles**.
- ✅ Les sauvegardes ne contiennent **jamais** de mot de passe, de cookie, de données de paiement ni de session de connexion.
- ✅ Les fonctions en ligne sont **désactivées** tant que vous ne les activez pas.

## D'où viennent les logiciels

| Source | Contrôle |
|---|---|
| **winget** | Le gestionnaire de paquets de Microsoft — télécharge l'installateur de l'éditeur et vérifie son empreinte |
| **Microsoft Store** | Installé et mis à jour par le Store ; seuls des éditeurs vérifiés sont proposés |
| **Installateur de l'éditeur** | Rarement, téléchargé chez l'éditeur ; sa **signature numérique** est vérifiée avant lancement |
| **Script officiel** (mods) | La commande d'installation du projet du mod ; vous voyez exactement ce qui s'exécute dans le détail de l'opération |

SyncSetup n'héberge, ne modifie ni ne reconditionne jamais un installateur.

## Vos données restent sur votre PC

| Quoi | Où |
|---|---|
| Paramètres, profils, historique | `%APPDATA%\syncsetup` |
| Sauvegardes de logiciels | `%APPDATA%\syncsetup\Sauvegardes` (ou le dossier de votre choix) |
| Journaux | `%APPDATA%\syncsetup\logs` |

## À quoi SyncSetup se connecte

| Service | Pourquoi |
|---|---|
| Sources winget, Microsoft Store et registres de paquets que vous utilisez | Installer et mettre à jour les logiciels |
| GitHub | Mises à jour de SyncSetup lui-même |
| Services d'icônes | Seulement pour un logo absent du pack intégré et du PC |
| Fournisseur de modèle de langue | **Seulement si vous l'activez** (Paramètres › Assistant) |
| Votre Gist GitHub | **Seulement si vous activez la sauvegarde en ligne** |
| GitHub, avec la connexion déjà configurée | Seulement si vous avez connecté GitHub : savoir si vous avez mis une étoile au dépôt de SyncSetup (**Mon profil › Soutenir SyncSetup**). Aucune permission supplémentaire n'est demandée ; si votre jeton ne le permet pas, un simple lien est affiché |

Rien d'autre — pas de statistiques, pas de pistage. L'**assistant de recommandation** (sans modèle de langue) et la lecture de la **batterie Bluetooth** fonctionnent entièrement sur votre PC et n'envoient rien.

## Ce que les sauvegardes ne contiennent jamais

Mots de passe, cookies, moyens de paiement enregistrés, jetons et sessions de connexion. Les éléments qui peuvent contenir des données de navigation privées (autorisations des sites, onglets ouverts) sont marqués **privé** et décochés par défaut.

## Sécurité de Windows

- Le mode administrateur est **facultatif** et ne contourne jamais l'invite UAC de Windows — vous l'approuvez une fois.
- Les installateurs qui doivent tourner avec les droits normaux sont lancés avec les droits normaux.
- Les éléments de démarrage importants et les pilotes demandent confirmation avant d'être désactivés.
- Aucun programme ouvert n'est fermé sans votre clic.

## Les mises à jour de SyncSetup

Chaque mise à jour est téléchargée depuis GitHub et vérifiée (**SHA-512**) avant d'être installée. Vous pouvez revenir à n'importe quelle version précédente.

Quand vous téléchargez l'installateur vous-même, comparez son empreinte **SHA256** avec celle publiée avec la version (`SHA256SUMS.txt`) : voir [Installer SyncSetup](https://github.com/khelyan2k/SyncSetup-releases/wiki/Installer-SyncSetup#vérifier-le-téléchargement).

## Signaler un problème de sécurité

N'ouvrez pas de ticket public : utilisez le **signalement privé de vulnérabilités** de GitHub (onglet **Security** du dépôt › **Report a vulnerability**), comme expliqué dans [SECURITY.md](https://github.com/khelyan2k/SyncSetup-releases/blob/main/SECURITY.md).
