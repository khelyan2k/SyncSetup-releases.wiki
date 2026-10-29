# ⚡ Optimisation

![Optimisation](https://raw.githubusercontent.com/khelyan2k/SyncSetup-releases/main/assets/screenshots/fr/07-optimization.png)

## Optimiser maintenant

Un bouton qui fait ce que font les optimiseurs connus — et vous montre tout avant d'agir :

- **Programmes en arrière-plan** : SyncSetup connaît des centaines de programmes et classe ce qui tourne entre *peut être fermé* (applications Windows en arrière-plan, rapports de plantage, assistants des fabricants, outils de mise à jour…) et *doit rester ouvert* (pilotes, antivirus, anti-triche, synchronisation…).
- Les **applications ouvertes** que vous n'utilisez pas sont **proposées**, jamais imposées — elles sont fermées normalement, comme avec ✕, donc rien n'est perdu.
- Les programmes qui **se relancent tout seuls** après fermeture sont détectés et signalés.
- La **mémoire** est libérée, et le gain est **mesuré**, pas estimé.
- **Nettoyage** : fichiers temporaires, cache DNS, rapports de plantage, cache des shaders.
- **Mode performances** pour le mode d'alimentation de Windows.

Le **score de santé** repose sur de vraies mesures de votre PC, avec des statistiques en direct et un historique des optimisations.

## Démarrage

L'onglet **Démarrage** liste tout ce qui se lance avec Windows — pour votre compte **et** pour tous les utilisateurs du PC — avec son impact. Désactivez ce dont vous n'avez pas besoin.

Les éléments importants (pilotes, audio, antivirus, anti-triche comme Riot Vanguard, outils de synchronisation…) affichent un **avertissement** et demandent confirmation avant d'être désactivés, pour ne rien casser par erreur.

## Processus

Voyez ce qui tourne et la mémoire utilisée, et fermez ce que vous choisissez.

## Matériel

La page **Matériel** affiche vos composants (processeur, carte graphique, mémoire, disques…), vos **pilotes**, et les **problèmes signalés par Windows** sur un périphérique.

- Les périphériques USB et Bluetooth sont affichés **par leur vrai nom** (celui que donne l'appareil, par exemple « ROCCAT Kain 120 » plutôt que « Périphérique d'entrée USB »), une ligne par appareil physique. L'origine du nom est indiquée (appareil, Windows, ou générique quand rien de mieux n'est connu). Concentrateurs, contrôleurs et nœuds Bluetooth internes de Windows sont masqués.
- **Batterie Bluetooth** : pour les appareils qui transmettent leur batterie à Windows (beaucoup de casques, enceintes, souris), le niveau, la connexion et l'heure de lecture. Beaucoup d'appareils (certaines manettes, souris) ne la transmettent pas : SyncSetup affiche alors **Batterie indisponible** — il ne devine jamais. Un appareil éteint affiche sa **dernière valeur connue** avec sa date. Lecture pendant que la page est ouverte (chaque minute) ; en arrière-plan seulement toutes les 10 minutes, et seulement si les alertes sont actives et qu'un appareil a déjà transmis un niveau.
- **Alerte de batterie faible** : une notification quand un appareil passe sous un seuil (20 % et 10 % par défaut, modifiables dans **Paramètres › Notifications**), une fois par seuil jusqu'à la recharge.
- **Bulles de batterie** (facultatives, **Paramètres › Notifications**) : de petites fenêtres flottantes au-dessus des autres, jeux compris, qui ne prennent **jamais le focus** ; une bulle regroupée ou une par appareil, les appareils de votre choix, à placer où vous voulez (position retenue). « — » si Windows ne connaît pas la batterie, « ~ » devant une dernière valeur connue.

## Bluetooth

Le **Tableau de bord** a une section Bluetooth : appareils **connectés**, **appairés non connectés** et **à proximité** (bouton **Rechercher**, environ une minute, seulement quand vous le demandez). L'état de connexion est celui que donne Windows.

- **Enceintes et casques** : **Connecter** / **Déconnecter** en un clic, par la même commande que les boutons de Windows — aucun réglage de l'appareil n'est modifié, il se reconnecte ensuite comme avant. SyncSetup vérifie le résultat auprès de Windows avant de l'annoncer.
- **Manettes, claviers, souris** : ils se connectent depuis l'appareil (manette : bouton central) ; pas de bouton.
- **Nouvel appareil** : l'appairage se fait dans Windows (**Appairer dans Windows**), qui gère le code et la confirmation.

---

Suite : **[[Paramètres et personnalisation|Paramètres-et-personnalisation]] →**
