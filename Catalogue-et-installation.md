# 📦 Catalogue et installation

![Catalogue](https://raw.githubusercontent.com/khelyan2k/SyncSetup-releases/main/assets/screenshots/fr/02-catalog.png)

## Le catalogue

**478 logiciels choisis**, chacun avec une description, une note, son éditeur et ses liens officiels, classés en 40 catégories et 7 groupes : Internet et communication (navigateurs, messagerie, VPN, stockage en ligne…), Multimédia et création (films et séries, musique, montage vidéo, streaming, photo, 3D…), Travail et études (bureautique, PDF, notes, IA…), Jeux (jeux, lanceurs, outils pour joueurs, émulation, mods), Développement (outils, composants et runtimes) et Système et sécurité (antivirus, mots de passe, pilotes, périphériques, fichiers, disques…).

- **Recherchez** avec `Ctrl` + `F` (les accents ne comptent pas).
- **Filtrez** par groupe (Internet et communication, Multimédia et création, Travail et études, Jeux, Développement, Système et sécurité), puis par l'une de ses catégories — 40 au total, chacune avec son nombre de logiciels ; un logiciel peut être dans plusieurs (OBS : streaming et montage vidéo). Filtrez aussi par état (installé, non installé, mise à jour disponible…), en grille ou en liste.
- La **recherche** trouve aussi par catégorie : « torrent », « VPN », « montage ».
- Cliquez sur une carte pour ouvrir la **fiche du logiciel** : détails, dépendances, versions, liens.
- La **Fiche technique** indique la source (identifiant winget, Store, site de l'éditeur…), si l'installation silencieuse est possible, le type d'installateur, l'hôte de téléchargement, l'empreinte SHA-256 publiée, la licence et la date de la dernière vérification de la fiche. Ce qui est inconnu n'est pas affiché.
- Les logiciels installés ont un bouton **Lancer** quand SyncSetup trouve un moyen sûr de les ouvrir.

## Alternatives

Le filtre **Alternatives** liste des équivalents gratuits ou libres de logiciels payants (GIMP pour Photoshop, LibreOffice pour Microsoft Office…), avec des sous-filtres (gratuit, libre, léger…). Leur carte indique **« Remplace … »**, et la fiche du logiciel payant liste ses alternatives avec le prix relevé et sa source. Les prix changent : vérifiez sur le site de l'éditeur avant tout achat.

## D'où viennent les logiciels

SyncSetup n'héberge ni ne reconditionne aucun installateur. Chaque logiciel s'installe via :

| Source | Comment |
|---|---|
| **winget** | Le gestionnaire de paquets de Microsoft — télécharge l'installateur de l'éditeur et vérifie son empreinte |
| **Microsoft Store** | Pour les logiciels publiés sur le Store, quand vous préférez cette édition |
| **Installateur de l'éditeur** | Rarement, téléchargé chez l'éditeur, avec **vérification de sa signature numérique** avant lancement |
| **Script officiel** | Les mods (Spicetify, BetterDiscord…) utilisent la commande d'installation de leur propre projet |

Chaque résultat est **vérifié après coup** : un logiciel n'est annoncé installé qu'une fois détecté sur votre PC.

## Site officiel ou Microsoft Store

23 logiciels existent à la fois chez l'éditeur et sur le Microsoft Store (éditeur vérifié). À l'installation, SyncSetup vous demande quelle édition vous voulez et peut retenir votre choix (**Paramètres › Mises à jour et versions › Installation des logiciels**). L'édition Store est détectée même si vous l'avez installée vous-même.

## Versions et canaux

Sur la fiche d'un logiciel, vous pouvez :

- choisir un **canal** — stable, bêta, nightly, ESR, LTS… (le plus stable est recommandé) ;
- installer une **version précise** publiée sur winget, y compris une plus ancienne ;
- **épingler** une version pour qu'elle ne soit jamais mise à jour.

## Dépendances

Certains logiciels en demandent d'autres (un runtime .NET, Visual C++…). La fiche les affiche comme **requises**, **recommandées** ou **facultatives**, avec leur état. Les dépendances requises sont installées d'abord, automatiquement.

## Mods

La catégorie **Mods** ajoute des fonctions à des logiciels que vous avez déjà :

| Mod | Pour |
|---|---|
| **Spicetify** | Spotify — thèmes, extensions, Marketplace |
| **Vencord**, **Equicord**, **BetterDiscord** | Discord — plugins et thèmes |

Après une mise à jour de Spotify ou de Discord, le mod est en général retiré par l'application elle-même. SyncSetup le remarque et propose **Réparer** (en arrière-plan). Cochez **« Réappliquer automatiquement après une mise à jour de Spotify / Discord »** sur la fiche du mod et c'est fait pour vous.

> [!WARNING]
> Les mods ne sont pas approuvés par Spotify ni par Discord. Utilisez-les à vos risques.

## Raccourcis web

Quelques services n'ont pas d'application Windows (YouTube, Messenger, HBO Max…). Pour eux, SyncSetup crée un **raccourci web** clairement indiqué (`Nom (web)`) dans le menu Démarrer et sur le Bureau. Rien n'est installé.

## Plusieurs installations à la fois

Vous pouvez mettre autant d'opérations que vous voulez dans la file. SyncSetup en lance **plusieurs en même temps quand c'est sans risque** (applications du Store, logiciels portables, la plupart des installateurs modernes) et garde les autres dans l'ordre — jamais deux installations Windows Installer (MSI) ensemble, car Windows ne le permet pas.

---

Suite : **[[Mises à jour|Mises-à-jour]] →**
