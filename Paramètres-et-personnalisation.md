# 🎨 Paramètres et personnalisation

![Thèmes](https://raw.githubusercontent.com/khelyan2k/SyncSetup-releases/main/assets/screenshots/fr/09-themes.png)

Ouvrez les **Paramètres** avec `Ctrl` + `,`.

## Apparence

| Onglet | Ce que vous pouvez changer |
|---|---|
| **Thèmes et couleurs** | 16 thèmes (sombres, clairs, OLED, contraste élevé…), couleur d'accent, vos propres thèmes — exportables et partageables en fichiers `.synctheme` |
| **Composants** | L'apparence des boutons, cartes, listes… |
| **Mise en page et animations** | Densité, animations, et le **profil de performances** (Performances · Normal · Visuel / Confort) |
| **Accessibilité** | Contraste élevé, focus clavier renforcé, animations réduites |
| **Langue · Language** | **Français** ou **anglais** — interface, catalogue, notes de version, notifications Windows, menus et dialogues |

## Notifications

Un centre de notifications dans l'application, plus les notifications Windows. Choisissez **quels types** vous voulez, des **heures calmes**, et le **rappel des mises à jour en attente** (au démarrage, toutes les 2, 4 ou 8 heures, ou jamais).

**Batterie faible (Bluetooth)** : seuils d'alerte pour les appareils qui transmettent leur batterie à Windows (20 % et 10 % par défaut, jusqu'à quatre seuils entre 1 et 95 %). Voir [Optimisation › Matériel](https://github.com/khelyan2k/SyncSetup-releases/wiki/Optimisation#matériel).

**Bulles de batterie (Bluetooth)** : les afficher, regroupées ou une par appareil, et choisir les appareils. Voir [Optimisation › Bluetooth](https://github.com/khelyan2k/SyncSetup-releases/wiki/Optimisation#bluetooth).

## Mises à jour et versions

- **Installation des logiciels** : site officiel ou Microsoft Store par défaut ; installations, mises à jour et désinstallations **silencieuses** (par défaut) ou **avec la fenêtre de l'installateur** pour choisir vous-même ses options. La maintenance automatique reste toujours silencieuse.
- **Mises à jour de SyncSetup** : installées automatiquement, seulement proposées, ou désactivées.
- **Historique des versions** : installez n'importe quelle version précédente de SyncSetup — vos données sont sauvegardées avant.

## Maintenance planifiée

Vérification et installation automatiques des mises à jour, à intervalle ou selon un planning. Voir [[Mises à jour|Mises-à-jour]].

## Compte

Sauvegarde en ligne facultative dans un Gist GitHub secret. Voir [[Sauvegardes et transfert|Sauvegardes-et-transfert]].

## Import / export

Exportez ou importez **les paramètres seuls**, **tout**, ou une sélection — avec un aperçu avant d'appliquer quoi que ce soit. **Exporter toutes les données de SyncSetup** crée un seul `.zip` avec toute votre configuration et vos sauvegardes de logiciels.

## Démarrage et raccourcis

Lancer SyncSetup avec Windows, le garder dans la zone de notification quand vous fermez la fenêtre, raccourcis Bureau et menu Démarrer (les choix faits dans l'installateur, modifiables ici), et le **tutoriel** (le relancer ou le reprendre là où vous l'avez laissé).

## Droits administrateur

Par défaut, SyncSetup tourne avec vos droits normaux et Windows demande l'autorisation quand un installateur en a besoin. Activez le mode administrateur pour confirmer **une seule fois** (SyncSetup démarre ensuite via une tâche planifiée Windows) et éviter les demandes répétées. Il ne contourne jamais l'invite de sécurité de Windows : c'est vous qui l'approuvez.

## Système

Informations de version, diagnostic, et **Entretien de SyncSetup** :

- **Réparer SyncSetup** — vérifie et corrige ses données, paramètres, fichiers, caches, winget et l'intégration à Windows.
- **Réinitialiser SyncSetup** — revenir aux réglages par défaut, ou effacer toutes les données (une sauvegarde est faite avant).
- **État des composants** — l'état réel de chaque partie de SyncSetup (Windows et PowerShell, catalogue, winget, mises à jour, Bluetooth…), avec la raison et **Revérifier**. Si une partie indispensable est en panne, un bandeau **Fonctionnement dégradé** le signale.
- **Assistant de recommandation** — afficher ou masquer sa bulle, la replacer, garder ou non l'historique de vos questions (sur ce PC seulement), et l'effacer. Voir [[Assistant de recommandation|Assistant-de-recommandation]].

## Raccourcis clavier

Appuyez sur **F1** dans l'application pour la liste complète.

| Raccourci | Action |
|---|---|
| `Ctrl` + `1` … `9` | Tableau de bord, Catalogue, Installés, Mises à jour, Paquets, Profils, Matériel, Optimisation, Sauvegardes |
| `Ctrl` + `,` | Paramètres |
| `Ctrl` + `J` | Journal |
| `F5` | Analyser le PC |
| `Ctrl` + `U` | Vérifier les mises à jour |
| `Ctrl` + `F` | Rechercher dans la page |
| `Échap` | Fermer une fenêtre ou un menu ; effacer la recherche |
| `Ctrl` + `+` / `-` / `0` | Agrandir / réduire / taille d'origine |
| `F11` | Plein écran |

---

Suite : **[[Dépannage]] →**
