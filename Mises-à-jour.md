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
- **Reporter 7 jours** (bouton horloge) : seule cette version attend ; une version plus récente (souvent un correctif) est proposée tout de suite, et le report prend fin tout seul.

Les mises à jour ignorées et reportées sont listées en bas de page et peuvent être rétablies.

## Revenir à la version d'avant

Dans **Journal › Historique**, une mise à jour réussie propose **Revenir à la version X**. SyncSetup vérifie d'abord que winget publie encore cette version — sinon il le dit. Sinon il affiche les étapes (la plupart des installateurs refusent de rétrograder : c'est une désinstallation puis une installation), les limites (réglages non garantis, un logiciel qui se met à jour lui-même repartira en avant) et propose d'**épingler** la version.

## Quand un logiciel change de type d'installateur (Edge…)

Certaines mises à jour changent de technologie d'installation (par exemple Microsoft Edge), et winget les refuse telles quelles. SyncSetup utilise alors, dans l'ordre : l'**outil de mise à jour de l'éditeur** (Microsoft Edge Update, Google Update, Brave Update — sa signature numérique est vérifiée d'abord), l'installateur officiel de l'éditeur s'il est connu, sinon il propose **Migrer vers la nouvelle version** avec une confirmation qui explique le risque. Rien n'est désinstallé sans votre accord.

## Rappel des mises à jour en attente

Quand des mises à jour attendent, SyncSetup peut vous le rappeler : **au démarrage**, puis **toutes les 2, 4 ou 8 heures**, ou jamais. Réglez-le dans **Paramètres › Notifications**.

## Maintenance planifiée

Laissez SyncSetup s'en occuper, dans **Paramètres › Mises à jour automatiques** :

- vérification et installation automatiques des mises à jour, à **intervalle** régulier ou selon un **planning** (jours et heure) ;
- pour **tous les logiciels**, **tous sauf…** ou **seulement…** ceux que vous choisissez ;
- facultatif : **jamais de changement de version majeure sans votre accord** (une notification vous demande de valider). Navigateurs, logiciels de sécurité, versions datées (2024 → 2025) et numéros de build ne sont pas traités comme majeurs ;
- **sécurité d'abord** (activé par défaut) : navigateurs et logiciels de sécurité mis à jour dès qu'une mise à jour est trouvée, sans attendre le planning ;
- **suspension** pour 1, 7 ou 30 jours, ou jusqu'à réactivation ;
- un logiciel ouvert n'est jamais fermé : sa mise à jour est reportée ;
- facultatif (désactivé par défaut) : une tâche du **Planificateur de tâches** de Windows qui ouvre SyncSetup à l'heure de la maintenance, avec vos droits normaux. Elle est retirée quand vous décochez l'option ou désinstallez SyncSetup ;
- nettoyage facultatif pendant la maintenance ;
- **conditions** : uniquement sur secteur pour un portable, et pas pendant d'autres installations ;
- SyncSetup reste ouvert dans la **zone de notification** quand vous fermez sa fenêtre (activé par défaut), pour que la maintenance continue.

## Redémarrage nécessaire

Si une installation ou une mise à jour demande un redémarrage, SyncSetup vous prévient (fenêtre, bandeau et notification) et peut **programmer le redémarrage** — annulable à tout moment. Il ne redémarre jamais votre PC sans vous prévenir.

---

Suite : **[[Logiciels installés|Logiciels-installés]] →**
