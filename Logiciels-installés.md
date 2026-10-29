# 🖥️ Logiciels installés

![Fiche d'un logiciel](https://raw.githubusercontent.com/khelyan2k/SyncSetup-releases/main/assets/screenshots/fr/03-app-details.png)

## Ce que SyncSetup détecte

La page **Installés** liste tout ce que SyncSetup reconnaît sur votre PC :

- les logiciels installés par SyncSetup **ou par tout autre moyen** (installateur, Store, autre outil) — les changements faits en dehors de SyncSetup sont vus automatiquement ;
- les **logiciels portables** (déposés sur le Bureau par exemple) ;
- les jeux installés par **Steam, Epic Games, Riot**… ;
- les applications du Microsoft Store.

Il manque un logiciel que vous venez d'installer ? Appuyez sur **F5** pour relancer l'analyse.

## Actions sur un logiciel

| Action | Ce qui se passe |
|---|---|
| **Mettre à jour** | Installe la dernière version (ou le canal / la version choisis) |
| **Réparer** | Demande à l'installateur de réparer les fichiers du logiciel ; pour un mod, le réapplique |
| **Lancer** | Ouvre le logiciel (raccourci du menu Démarrer, Steam, application du Store…). Affiché seulement si SyncSetup trouve un point d'entrée sûr — jamais un installateur ni un désinstalleur |
| **Désinstaller** | Retire le logiciel avec son désinstalleur officiel (en silence quand c'est possible), puis vérifie qu'il a bien disparu |
| **Dossier / site** | Liens rapides depuis la fiche |

Les logiciels qui doivent tourner avec les droits normaux (certains refusent l'administrateur) et ceux installés pour votre compte seulement sont automatiquement traités avec vos droits normaux, même si SyncSetup est en administrateur.

Les **jeux d'un lanceur** (jeux Riot, jeux Steam) sont désinstallés **par leur lanceur**, comme le prévoit l'éditeur.

## Désinstallations vérifiées (plus de faux « échec »)

Certains désinstalleurs finissent leur travail quelques secondes après avoir rendu la main. SyncSetup vérifie donc pendant 45 secondes au plus avant de conclure :

| État | Signification |
|---|---|
| **Vérification en cours… (n s)** | Le désinstalleur a fini ; SyncSetup attend que Windows se mette à jour |
| **Désinstallé (vérifié)** | Windows ne liste plus le logiciel |
| **Non confirmé** (orange) | Windows ne le liste plus, mais un fichier ou winget le voit encore — **Revérifier** plus tard |
| **Échec confirmé** | Le logiciel est toujours là : la raison et quoi faire sont affichées |

## Désinstaller plusieurs logiciels

**Installés › Sélection** : cochez les logiciels (ou **Tout sélectionner**), puis **Désinstaller**. Un **récapitulatif** s'affiche d'abord, avant toute action : la méthode pour chaque logiciel (silencieuse, par son lanceur, script visible), ceux qui poseront une question, demanderont les droits administrateur ou un redémarrage, et ceux qui ne peuvent pas être désinstallés (ignorés, avec la raison). Les désinstallations se font toujours **une à la fois**, chacune vérifiée comme ci-dessus.

## Autres programmes

L'onglet **Autres programmes** montre tout ce que Windows connaît en dehors du catalogue — panneaux de pilotes, lanceurs, anti-triche, vieux outils… Vous pouvez désinstaller chacun avec **son propre désinstalleur officiel**.

> [!TIP]
> C'est le plus simple pour retirer par exemple Riot Vanguard ou un utilitaire de fabricant dont vous ne vous servez plus.

## Fermer et réessayer

Quand une mise à jour ou une désinstallation échoue parce qu'un fichier est utilisé, SyncSetup identifie le programme qui le retient (avec le Gestionnaire de redémarrage de Windows) et propose **Fermer et réessayer**. Vous décidez : rien n'est fermé sans votre accord.

---

Suite : **[[Paquets et profils|Paquets-et-profils]] →**
