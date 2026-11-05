# 💬 Assistant de recommandation

La page **Assistant** (barre latérale, sous Profils) vous conseille des logiciels selon ce que vous voulez faire. Par défaut, il fonctionne **100 % sur votre PC, hors connexion**, à partir du catalogue et de règles : ce n'est pas une intelligence artificielle, et aucun serveur n'intervient. Vos questions, la configuration de ce PC et la liste de vos logiciels ne le quittent jamais.

## Ce que vous pouvez demander

| Exemple | Réponse |
|---|---|
| « Je veux faire du montage vidéo, c'est pour débuter » | 3 logiciels du catalogue classés pour votre besoin et votre PC |
| « Un logiciel gratuit pour retoucher mes photos » | Seulement des solutions gratuites |
| « Une alternative gratuite à Photoshop » | Les alternatives du catalogue, et un lien vers le filtre **Alternatives** |
| « Mon PC est lent » | Outils d'optimisation et la page **Optimisation** |
| « Que veut dire l'erreur 0x8A15002D ? » | L'explication du code, et un lien vers l'historique |
| « Comment passer à un nouveau PC ? » | La bonne page de SyncSetup, avec les étapes |
| « Installe VLC et OBS », « mets à jour Discord » | Une carte par logiciel, son état sur ce PC (installé, version, mise à jour) et le bouton qui va avec |
| « Connecter mon casque Bluetooth » | Où faire et comment, avec un bouton vers la bonne page |
| « Ouvre les paramètres » | Un bouton vers la page |
| « Je cherche des applications utiles pour Discord » | Ce qui va avec ce logiciel : Vencord, OBS… |
| « Un logiciel pour le montage vidéo et un autre pour retoucher des photos » | Des conseils séparés pour chaque besoin |
| « Renommer plusieurs fichiers » | Hors des besoins connus, il cherche dans tout le catalogue |
| « Un bon logiciel » | Il demande pour quoi faire |

## Une vraie discussion

Il se souvient de ce qui vient d'être dit : « un autre », « et gratuit ? », « plus léger », « le deuxième », « installe-le », « pourquoi ? », « que je n'ai pas encore ». Il ne propose pas deux fois le même logiciel pour le même besoin et dit quand il n'a plus rien à proposer.

Il comprend le français et l'anglais, avec ou sans accents, **même avec des fautes de frappe** (« instale discrod », « montag vido »), et des préférences comme **gratuit**, **débutant** / **expert**, **léger** ou **libre**. Besoins connus : vidéo, photo, dessin, 3D, impression 3D, programmation, développement de jeux, bureautique, streaming, audio, musique, fichiers, sécurité, optimisation, PDF, notes, captures d'écran, navigateur.

## Ce qu'il affiche

Pour chaque logiciel proposé : **Pourquoi**, **Limites**, **Coût** et **Ce PC** — la mémoire et la carte graphique sont comparées à ce que le logiciel demande (par exemple, DaVinci Resolve est signalé et passe après d'autres sur un PC à 8 Go sans carte graphique dédiée). Puis **Voir la fiche** et **Installer**.

L'assistant **ne fait jamais rien tout seul** : une installation, une mise à jour ou une ouverture ne démarre que si vous cliquez sur le bouton ; **Désinstaller** ouvre la confirmation habituelle. Ces boutons n'apparaissent que si l'opération est possible (logiciel installé, mise à jour réellement disponible). Il ne propose que des logiciels du catalogue de SyncSetup.

## Aide

L'onglet **Aide** de la page réunit 25 sujets (logiciels, Ce PC, Bluetooth, sauvegardes, SyncSetup) : chacun explique où et comment faire, étape par étape, avec un bouton vers la bonne page. La recherche tolère les fautes.

## Bulle de l'assistant

Une bulle ronde, en bas à droite de la fenêtre, ouvre une discussion compacte depuis n'importe quelle page (la même conversation que la page Assistant). Faites-la glisser où vous voulez : sa position est retenue. **Échap** ferme la discussion ; **Masquer la bulle** la retire. Pour la réafficher ou la replacer : **Paramètres › Assistant**.

Si le catalogue est encore en train de se charger, votre question attend et reçoit sa réponse dès qu'il est prêt ; en cas d'erreur, l'assistant le dit et propose **Réessayer**.

Si votre demande n'est pas assez claire, il le dit et propose des pistes — il n'invente pas de réponse.

## Limites

Sans modèle de langue, c'est un assistant à base de règles et de recherche dans le catalogue, pas une IA : il ne comprend pas tout, et ses conseils restent des suggestions. Lisez la fiche du logiciel avant d'installer.

## Modèle de langue (facultatif)

Désactivé par défaut. Dans **Paramètres › Assistant**, vous pouvez brancher un vrai modèle : **Ollama** sur votre PC (rien ne sort), ou **Google Gemini**, **Groq** ou **OpenRouter** avec votre propre clé. Ces services ont des offres gratuites dont les limites varient : voyez celles du fournisseur.

Sont envoyés au fournisseur choisi : votre question, les trois précédentes, et les logiciels du catalogue proches de la question. Jamais votre nom, vos fichiers ni la liste complète de vos logiciels. La clé est chiffrée par Windows. Le modèle ne peut rien lancer, et un logiciel qu'il inventerait est retiré : seules les fiches réelles du catalogue s'affichent. S'il ne répond pas, la réponse locale reste.

## Historique

Seules vos **questions** sont gardées, sur ce PC (80 au plus), pour réafficher la conversation. Elles ne sont ni synchronisées ni exportées. Désactivez ou effacez l'historique dans **Paramètres › Assistant**, ou avec **Effacer la conversation** sur la page.

---

Suite : **[[Ligne de commande|Ligne-de-commande]] →**
