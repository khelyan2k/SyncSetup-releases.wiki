# 🛠️ Dépannage

Commencez par la page **Journal** (`Ctrl` + `J`) : chaque opération y est enregistrée avec ses détails. Les fichiers de journal sont dans `%APPDATA%\syncsetup\logs`.

<details>
<summary><b>« Windows a protégé votre ordinateur » au lancement de l'installateur</b></summary>
<br />

L'installateur n'est pas encore signé. Cliquez sur **Informations complémentaires → Exécuter quand même**. Détails dans [[Installer SyncSetup|Installer-SyncSetup]].
</details>

<details>
<summary><b>Mon antivirus détecte SyncSetup (ex. « HEUR:Trojan-PSW… »)</b></summary>
<br />

C'est un faux positif heuristique, dû à la fonction de sauvegarde qui lit les dossiers de réglages des navigateurs. SyncSetup ne copie jamais de mots de passe ni de cookies. Téléchargez-le uniquement depuis cette page GitHub et signalez le faux positif à l'éditeur de votre antivirus. Détails dans [[Installer SyncSetup|Installer-SyncSetup]].
</details>

<details>
<summary><b>« winget est introuvable sur ce système »</b></summary>
<br />

winget est fourni par le **Programme d'installation d'application** (App Installer). Installez-le ou mettez-le à jour depuis le Microsoft Store, puis relancez SyncSetup. Sur Windows 11 il est déjà présent — passer Windows Update règle en général le problème.
</details>

<details>
<summary><b>Une mise à jour ou une désinstallation échoue car un fichier est utilisé</b></summary>
<br />

Utilisez **Fermer et réessayer** : SyncSetup montre quel programme retient les fichiers (OBS, un lanceur de jeux, le logiciel lui-même…) et ne le ferme qu'avec votre accord. Voir [[Logiciels installés|Logiciels-installés]].
</details>

<details>
<summary><b>Windows Installer est occupé par une autre installation</b></summary>
<br />

Windows Installer ne peut faire qu'une installation à la fois (Windows Update l'utilise peut-être). SyncSetup attend et réessaie tout seul — laissez-le finir.
</details>

<details>
<summary><b>Un logiciel installé n'apparaît pas dans « Installés »</b></summary>
<br />

Appuyez sur **F5** pour relancer l'analyse. Pour un logiciel portable ou un jeu, vérifiez qu'il est dans son dossier habituel. Certains logiciels ne peuvent pas être détectés de façon fiable — leur fiche l'indique.
</details>

<details>
<summary><b>Spicetify ou BetterDiscord ne fonctionne plus</b></summary>
<br />

Une mise à jour de Spotify ou de Discord retire le mod. Cliquez sur **Réparer** sur la fiche du mod, ou cochez **« Réappliquer automatiquement après une mise à jour de Spotify / Discord »** pour que ce soit fait pour vous.
</details>

<details>
<summary><b>Un installateur refuse de se lancer en administrateur</b></summary>
<br />

SyncSetup lance automatiquement ces installateurs (et les logiciels installés pour votre compte seulement) avec vos droits normaux. Si ça échoue encore, essayez avec le mode administrateur désactivé (**Paramètres › Droits administrateur**).
</details>

<details>
<summary><b>Un logiciel demande un redémarrage</b></summary>
<br />

SyncSetup affiche un bandeau et peut programmer le redémarrage pour plus tard. Un redémarrage programmé s'annule à tout moment.
</details>

<details>
<summary><b>SyncSetup lui-même se comporte bizarrement</b></summary>
<br />

**Paramètres › Système › Réparer SyncSetup** vérifie et corrige ses données, paramètres, fichiers, caches et winget. En dernier recours, **Réinitialiser SyncSetup** (une sauvegarde est faite avant).
</details>

## Toujours bloqué ?

[Ouvrez un ticket](https://github.com/khelyan2k/SyncSetup-releases/issues) avec :

1. ce que vous avez fait et ce que vous attendiez ;
2. le message d'erreur (une capture d'écran aide) ;
3. les lignes correspondantes de la page **Journal** ;
4. votre version de SyncSetup (en bas à gauche de la fenêtre) et de Windows.

Ou demandez sur Discord : **`.khelyan`**.
