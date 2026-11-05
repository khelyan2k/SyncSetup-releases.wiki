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

Chaque fichier copié est relu et comparé à l'original (SHA-256). Une barre indique la progression, le débit et le temps restant, et **Annuler** ne laisse rien derrière. Une sauvegarde coupée (PC éteint, plantage) n'est jamais prise pour une sauvegarde valable : elle est retirée au démarrage suivant. S'il manque de place sur le disque, SyncSetup le dit avant de commencer.

En haut de la page, l'**état général** résume la situation : dernière sauvegarde, nombre, sauvegarde automatique, problèmes, et **Sauvegarder maintenant** avec votre dernière sélection.

## Restaurer

**Sauvegardes › Mes sauvegardes** → choisissez une sauvegarde → **Restaurer**. Vous pouvez tout restaurer ou seulement certains éléments. Si un logiciel est ouvert, SyncSetup le ferme d'abord puis le rouvre après. La restauration fonctionne sur le même PC ou sur **un autre**.

Une restauration est **tout ou rien** : la sauvegarde est revérifiée juste avant, et à la moindre erreur (fichier verrouillé, disque plein…) ou si vous annulez, tout revient à l'état d'avant. Une fois terminée, **Annuler la restauration** (en haut de la page) remet vos fichiers d'avant ; un fichier modifié depuis est gardé à côté.

## Gérer ses sauvegardes

- **Vérifier** recalcule l'empreinte de chaque fichier. Une sauvegarde abîmée est signalée et sa restauration refusée. Un manifeste illisible ou modifié est signalé aussi, sans rien supprimer d'office.
- **Comparer** deux sauvegardes indique ce qui a changé, fichier par fichier.
- **Protéger** une sauvegarde empêche de la supprimer, à la main comme par la rotation automatique.
- **Supprimer** l'envoie à la corbeille de Windows. Un disque sans corbeille demande une confirmation de suppression définitive.
- **Copier** vers un autre emplacement : chaque fichier est relu après la copie.

## Où sont rangées les sauvegardes

Par défaut dans `%APPDATA%\syncsetup\Sauvegardes`. Dans **Réglages**, ajoutez d'autres **emplacements** : un dossier **OneDrive** (ou autre dossier synchronisé) ou un disque externe met vos sauvegardes à l'abri et les rend disponibles sur un autre PC. Chaque emplacement affiche son état réel, sa place libre et son nombre de sauvegardes. Les dossiers système et ceux qui font partie de ce qui est sauvegardé sont refusés.

**Conservation** : nombre de sauvegardes automatiques gardées et âge maximal. Vos sauvegardes manuelles et celles que vous protégez ne sont jamais retirées.

## Passer à un nouveau PC

| Étape | Sur l'ancien PC | Sur le nouveau PC |
|---|---|---|
| 1 | **Paramètres › Sauvegardes › Exporter toutes les données de SyncSetup** — un `.zip` avec vos paramètres, profils et sauvegardes de logiciels | Installez SyncSetup |
| 2 | Copiez le `.zip` (clé USB, cloud…) | **Importez-le** et choisissez ce que vous récupérez |
| 3 | | Ouvrez votre profil → **Installer les manquants** |
| 4 | | **Sauvegardes › Mes sauvegardes** → **Restaurer** |

### Retrouver ses logiciels

Après l'import du fichier de l'ancien PC, **Retrouver les logiciels de l'ancien PC** compare sa liste à ce PC : déjà installé (même version ou autre — jamais rétrogradé), à installer, site officiel seulement, hors catalogue, impossible. Cochez ce que vous voulez, puis installez. L'avancement est enregistré à chaque étape : si le PC s'éteint, un bandeau **Migration interrompue** permet de **reprendre** (rien ne repart tout seul). Un **rapport final** liste ce qui a été installé, ce qui a échoué (avec la raison) et ce qui n'a pas été installé.

### Venir d'un autre outil

**Profils › Depuis winget ou UniGetUI** lit un fichier `winget export` (JSON) ou un bundle **UniGetUI** (`.ubundle` / JSON). Vous voyez les logiciels reconnus et ceux hors catalogue, puis **Créer un profil** et / ou **Installer la sélection**. Rien n'est installé sans votre confirmation. Les bundles YAML / XML ne sont pas lus.

## Sauvegarde en ligne (facultative)

Désactivée par défaut. Dans **Mon profil**, vous pouvez activer un **Gist GitHub secret** : vos logiciels, paquets et, si vous voulez, profils et paramètres (un fichier par PC). Connexion par le navigateur, par code, ou par un jeton limité au droit *gist*.

---

Suite : **[[Optimisation]] →**
