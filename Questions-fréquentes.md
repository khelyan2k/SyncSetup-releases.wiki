# ❓ Questions fréquentes

<details>
<summary><b>SyncSetup est-il gratuit ?</b></summary>
<br />

Oui, entièrement — sans publicité, sans version payante, sans compte obligatoire. Pour le soutenir : une ⭐ sur [GitHub](https://github.com/khelyan2k/SyncSetup-releases) ou [☕ Ko-fi](https://ko-fi.com/syncsetup).
</details>

<details>
<summary><b>Quelle différence avec winget, UniGetUI ou Ninite ?</b></summary>
<br />

SyncSetup s'appuie sur winget, comme UniGetUI, et couvre toute la liste de Ninite. En plus, il vérifie chaque résultat, explique les erreurs simplement, sauvegarde et restaure les réglages de vos logiciels, transfère votre configuration vers un nouveau PC et vous aide à garder le PC propre et rapide.
</details>

<details>
<summary><b>Est-ce sûr ?</b></summary>
<br />

Les logiciels viennent de leur source officielle (winget, Microsoft Store, ou l'installateur signé de l'éditeur), rien n'est reconditionné, et les sauvegardes ne contiennent jamais de mots de passe ni de cookies. Voir [[Confidentialité et sécurité|Confidentialité-et-sécurité]].
</details>

<details>
<summary><b>Faut-il le lancer en administrateur ?</b></summary>
<br />

Non. Le mode administrateur facultatif évite les demandes répétées de Windows quand vous installez beaucoup de logiciels. Voir [[Paramètres et personnalisation|Paramètres-et-personnalisation]].
</details>

<details>
<summary><b>Puis-je l'utiliser sur plusieurs PC ?</b></summary>
<br />

Oui. Les profils, l'export complet ou la sauvegarde en ligne facultative ramènent vos logiciels et réglages d'un PC à l'autre. Voir [[Sauvegardes et transfert|Sauvegardes-et-transfert]].
</details>

<details>
<summary><b>Va-t-il installer un logiciel que je n'ai pas demandé ?</b></summary>
<br />

Non. Les seules installations en plus sont les **dépendances requises** d'un logiciel que vous avez choisi (un runtime .NET par exemple), affichées à l'avance sur sa fiche.
</details>

<details>
<summary><b>Puis-je revenir à une ancienne version d'un logiciel ?</b></summary>
<br />

Oui, si la version est publiée sur winget : fiche du logiciel → versions. Vous pouvez aussi épingler une version pour bloquer les mises à jour.
</details>

<details>
<summary><b>Puis-je revenir à une ancienne version de SyncSetup ?</b></summary>
<br />

Oui : **Paramètres › Mises à jour de SyncSetup › Historique des versions**.
</details>

<details>
<summary><b>Le logiciel que je veux n'est pas dans le catalogue</b></summary>
<br />

Cherchez-le dans la page **Paquets** (des milliers de logiciels winget). Vous pouvez aussi [le proposer dans un ticket](https://github.com/khelyan2k/SyncSetup-releases/issues).
</details>

<details>
<summary><b>Ça marche sur Windows 7 ou 8, ou sur un PC ARM ?</b></summary>
<br />

SyncSetup prend en charge Windows 10 et 11, 64 bits (x64).
</details>

<details>
<summary><b>Où sont mes données et mes sauvegardes ?</b></summary>
<br />

Dans `%APPDATA%\syncsetup` (sauvegardes dans `%APPDATA%\syncsetup\Sauvegardes`, ou le dossier de votre choix).
</details>

<details>
<summary><b>Pourquoi « Bêta » devant les anciennes versions dans Nouveautés ?</b></summary>
<br />

Les versions avant 2.8.0 étaient des versions bêta, jamais publiées sur GitHub.
</details>

<details>
<summary><b>Toutes les fonctions marchent-elles pour tous les logiciels ?</b></summary>
<br />

**Installer, mettre à jour et désinstaller** : oui, pour tout le catalogue. D'autres fonctions dépendent du logiciel :

| Fonction | Disponible quand… |
|---|---|
| Choisir une version, revenir à la précédente | winget publie encore cette version |
| Réparation | l'installateur du logiciel la propose |
| Installation / désinstallation silencieuse | l'installateur le permet (sinon sa fenêtre s'ouvre ; la fiche l'indique) |
| Bouton **Lancer** | SyncSetup trouve un point d'entrée sûr (jamais un installateur ni un désinstalleur) |
| Édition Microsoft Store | l'éditeur la publie aussi dans le Store (23 logiciels) |
| Mods | Spotify (Spicetify) et Discord (Vencord, Equicord, BetterDiscord) |
| Niveau de batterie | l'appareil Bluetooth le transmet à Windows |

La **Fiche technique** de chaque logiciel indique ce qui est possible.
</details>

<details>
<summary><b>L'assistant utilise-t-il une IA en ligne ?</b></summary>
<br />

Non. L'[[Assistant de recommandation|Assistant-de-recommandation]] fonctionne à base de règles, entièrement sur votre PC, hors connexion. Rien n'est envoyé.
</details>

<details>
<summary><b>Comment vérifier que mon téléchargement n'a pas été modifié ?</b></summary>
<br />

Comparez son empreinte SHA256 avec celle du fichier `SHA256SUMS.txt` de la version : voir [Installer SyncSetup](https://github.com/khelyan2k/SyncSetup-releases/wiki/Installer-SyncSetup#vérifier-le-téléchargement).
</details>
