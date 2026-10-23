# 🔄 Mises à jour

![Mises à jour](https://raw.githubusercontent.com/khelyan2k/SyncSetup-releases/main/assets/screenshots/fr/04-updates.png)

## Une seule liste pour tout

La page **Mises à jour** réunit les mises à jour de vos logiciels du catalogue **et** de vos paquets (winget, Scoop, Chocolatey, pip, npm…). Recherchez, filtrez (majeure, mineure, correctif, source), triez, sélectionnez-en plusieurs.

- **Tout mettre à jour** met à jour toute la liste.
- `Ctrl` + `U` relance la vérification depuis n'importe quelle page.

## Des résultats clairs

Chaque opération se termine par un statut en langage simple :

| | Signification |
|---|---|
| ✅ **Terminé** | Mis à jour, et la nouvelle version a été détectée sur votre PC |
| ℹ️ **Déjà à jour** | Rien à faire — c'est une information, jamais une erreur |
| ⚠️ **À revoir** | Ça a marché en partie, ou il faut une action de votre part (un redémarrage par exemple) |
| ❌ **Échec** | Ça n'a pas marché — la raison est expliquée, avec quoi essayer ensuite |

Pendant le téléchargement, la **vitesse de téléchargement** s'affiche en direct.

## Plusieurs mises à jour à la fois

SyncSetup lance **plusieurs opérations en même temps** quand elles ne peuvent pas se gêner (applications du Store, logiciels portables, la plupart des installateurs modernes), et les autres l'une après l'autre. Jamais deux installations Windows Installer (MSI) ensemble. Si Windows Installer est déjà occupé, SyncSetup attend et réessaie tout seul.

## Une mise à jour bloquée par un autre programme

Si les fichiers d'un logiciel sont utilisés — par exemple OBS qui retient une caméra virtuelle, ou le logiciel lui-même encore ouvert — SyncSetup trouve **quel programme** les retient et propose **Fermer et réessayer**. Rien n'est fermé sans votre clic.

## Ignorer des mises à jour

- **Ignorer cette version** : elle ne vous sera plus proposée, mais la suivante oui.
- **Ignorer ce logiciel** : plus aucune mise à jour proposée pour lui.

Les mises à jour ignorées sont listées en bas de page (**Mises à jour ignorées**) et peuvent être rétablies.

## Rappel des mises à jour en attente

Quand des mises à jour attendent, SyncSetup peut vous le rappeler : **au démarrage**, puis **toutes les 2, 4 ou 8 heures**, ou jamais. Réglez-le dans **Paramètres › Notifications**.

## Maintenance planifiée

Laissez SyncSetup s'en occuper, dans **Paramètres › Maintenance planifiée** :

- vérification et installation automatiques des mises à jour, à **intervalle** régulier ou selon un **planning** (jours et heure) ;
- nettoyage facultatif pendant la maintenance ;
- **conditions** : uniquement sur secteur pour un portable, et pas pendant d'autres installations ;
- SyncSetup reste ouvert dans la **zone de notification** quand vous fermez sa fenêtre (activé par défaut), pour que la maintenance continue.

## Redémarrage nécessaire

Si une installation ou une mise à jour demande un redémarrage, SyncSetup vous prévient (fenêtre, bandeau et notification) et peut **programmer le redémarrage** — annulable à tout moment. Il ne redémarre jamais votre PC sans vous prévenir.

---

Suite : **[[Logiciels installés|Logiciels-installés]] →**
