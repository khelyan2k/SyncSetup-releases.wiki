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
- **Alerte de batterie faible** : une notification quand un appareil passe sous un seuil (20 % et 10 % par défaut, modifiables dans **Paramètres › Périphériques**), une fois par seuil jusqu'à la recharge.
- **Notification de connexion** : une notification Windows quand une manette, un casque ou une enceinte se connecte, avec sa batterie quand elle est connue. Rien pour ce qui est déjà connecté au démarrage. Elle arrive tout de suite pour un appareil que Windows signale, en moins d'une minute sinon. Désactivable dans **Paramètres › Périphériques**.
- **Bulles de batterie** (facultatives, à activer directement sur la page **Matériel** ou dans le **Bluetooth** du tableau de bord ; plus de choix dans **Paramètres › Périphériques**) :
  - **Bulle flottante** : une petite fenêtre au-dessus des autres, jeux compris, qui ne prend **jamais le focus** ; regroupée ou une par appareil, à placer où vous voulez (position retenue). « — » si la batterie n'est pas transmise, « ~ » devant une dernière valeur connue.
  - **Icône près de l'horloge** : une petite icône avec le pourcentage, par appareil connecté, comme un logiciel en arrière-plan. Windows peut la ranger dans les icônes cachées ; aucune application ne peut l'empêcher : faites-la glisser à côté de l'horloge, une seule fois.
- **Couleur de la manette** (DualSense, DualSense Edge, DualShock 4 connectées) : bouton **Couleur** sur la page **Matériel** ; avec **Autre**, la manette change en direct pendant le réglage. La manette ne retient pas sa couleur : elle la garde jusqu'à son extinction, et SyncSetup la lui renvoie à chaque connexion s'il est ouvert ou en arrière-plan. Un jeu ou Steam peut la remplacer pendant qu'il tourne.

## Bluetooth

Le **Tableau de bord** a une section Bluetooth : appareils **connectés**, **appairés non connectés** et **à proximité** (bouton **Rechercher**, environ une minute, seulement quand vous le demandez). L'état de connexion est celui que donne Windows.

- **Enceintes et casques** : **Connecter** / **Déconnecter** en un clic, par la même commande que les boutons de Windows — aucun réglage de l'appareil n'est modifié, il se reconnecte ensuite comme avant. SyncSetup vérifie le résultat auprès de Windows avant de l'annoncer.
- **Manettes, claviers, souris** : ils se connectent depuis l'appareil (manette : bouton central) ; pas de bouton.
- **Nouvel appareil** : l'appairage se fait dans Windows (**Appairer dans Windows**), qui gère le code et la confirmation.

---

Suite : **[[Paramètres et personnalisation|Paramètres-et-personnalisation]] →**
