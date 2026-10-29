# 🛠️ Dépannage

Commencez par la page **Journal** (`Ctrl` + `J`) : chaque opération y est enregistrée avec ses détails. Les fichiers de journal sont dans `%APPDATA%\syncsetup\logs`.

## Comprendre ce qui s'est passé

**Journal › Historique** garde chaque opération (500 au plus, pendant un an) : date, logiciel, opération (automatique ou non), version avant / après, source, résultat, code de sortie, durée, et une **explication** : ce qui s'est passé, la cause probable, **ce qui a été conservé** sur votre PC (« la version X reste installée », « rien n'a été installé »), quoi faire, et si réessayer a du sens. Actions : **Réessayer**, **Revenir à la version X**, ouvrir la fiche, **Journal technique**. Les jetons et mots de passe qui pourraient apparaître dans la sortie d'un installateur sont masqués.

## Codes d'erreur fréquents

| Code | Signification | Que faire |
|---|---|---|
| `0x8A15002D` | L'installateur n'a pas passé le contrôle de sécurité de winget — souvent un antivirus ou une règle du PC, parfois un éditeur qui a changé son fichier | Vérifiez votre antivirus, réessayez plus tard |
| `0x8A150014` | Aucun paquet installé ne correspond | Le logiciel n'est déjà plus là : SyncSetup le vérifie et l'indique désinstallé |
| `0x8A15008E` | La mise à jour utilise une autre technologie d'installation | SyncSetup passe par l'outil de l'éditeur ou propose **Migrer vers la nouvelle version** (voir [Mises à jour](https://github.com/khelyan2k/SyncSetup-releases/wiki/Mises-%C3%A0-jour)) |
| `0x8A150056` | L'installateur refuse les droits administrateur | SyncSetup le relance avec vos droits normaux |
| `1603` | Windows Installer : échec général | Fermez le logiciel, redémarrez si une mise à jour l'attend, réessayez |
| `1618` | Une autre installation est déjà en cours | SyncSetup attend et réessaie tout seul |
| `3010` / `1641` | Réussi, redémarrage nécessaire | Redémarrez quand cela vous arrange (SyncSetup peut le programmer) |

L'[[Assistant de recommandation|Assistant-de-recommandation]] explique aussi un code d'erreur collé dans sa zone de saisie.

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

**Paramètres › Système › Réparer SyncSetup** vérifie et corrige ses données, paramètres, fichiers, caches et winget. En dernier recours, **Réinitialiser SyncSetup** (une sauvegarde est faite avant). Si des fichiers de l'application sont abîmés, relancez l'installateur et choisissez **Réparer** (voir [[Installer SyncSetup|Installer-SyncSetup]]).
</details>

<details>
<summary><b>Une désinstallation affiche « Non confirmé »</b></summary>
<br />

Windows ne liste plus le logiciel, mais un de ses fichiers ou winget le voit encore — souvent parce que le désinstalleur finit son travail. Cliquez sur **Revérifier** un peu plus tard. Voir [[Logiciels installés|Logiciels-installés]].
</details>

<details>
<summary><b>Une migration s'est arrêtée en route</b></summary>
<br />

Rouvrez SyncSetup : le bandeau **Migration interrompue** indique ce qui reste ; cliquez sur **Reprendre**. Les logiciels installés entre-temps comptent comme faits. Voir [[Sauvegardes et transfert|Sauvegardes-et-transfert]].
</details>

<details>
<summary><b>Un bandeau « Fonctionnement dégradé » s'affiche</b></summary>
<br />

Une partie indispensable de SyncSetup (Windows et PowerShell, catalogue, winget…) ne répond pas. Ouvrez **Paramètres › Système › État des composants** : la raison y est indiquée, avec **Revérifier**. Le reste de SyncSetup continue de fonctionner ; seules les fonctions qui dépendent de cette partie sont indisponibles.
</details>

## Toujours bloqué ?

[Ouvrez un ticket](https://github.com/khelyan2k/SyncSetup-releases/issues) avec :

1. ce que vous avez fait et ce que vous attendiez ;
2. le message d'erreur (une capture d'écran aide) ;
3. les lignes correspondantes de la page **Journal** ;
4. votre version de SyncSetup (en bas à gauche de la fenêtre) et de Windows.

Ou demandez sur Discord : **`.khelyan`**.
