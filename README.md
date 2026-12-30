# Exile Azimuth

Un overlay pour Path of Exile 2 : prix des objets, valeur du coffre, et un build à suivre pas à
pas. Il marche avec **toutes les classes** : chacun importe son propre personnage.

- [Installer](#installer)
- [Premier lancement](#premier-lancement-5-minutes)
- [Les touches](#les-touches) et [comment les changer](#changer-une-touche)
- [La campagne pas à pas](#la-campagne-pas-à-pas)
- [Les Waystones dangereuses](#les-waystones-dangereuses-pour-toi) et [les prix à surveiller](#surveiller-des-prix)
- [Fermer un panneau](#fermer-un-panneau) ou [le garder affiché](#garder-un-panneau-affiché)
- [Suivre un build](#suivre-un-build)
- [Si quelque chose ne marche pas](#si-quelque-chose-ne-marche-pas)

## Installer

Il faut Windows 10 ou 11, en 64 bits.

1. Ouvre [la dernière version](../../releases/latest) et télécharge `Exile-Azimuth-Setup-….exe`.
   Les autres fichiers servent aux mises à jour : pas besoin d'y toucher.
2. Lance le fichier. L'installateur n'est pas signé, donc Windows SmartScreen affiche un
   avertissement : « Informations complémentaires », puis « Exécuter quand même ». Ne le fais que
   pour un fichier pris sur cette page.
3. Si tu as Exiled Exchange 2, quitte-le : les deux utilisent les mêmes touches.
4. Dans les options graphiques du jeu, choisis « Windowed Fullscreen ».

Ensuite, l'application se met à jour toute seule. Quand une nouvelle version est prête, le menu
propose de l'installer.

## Premier lancement (5 minutes)

1. Lance le jeu et l'application, puis appuie sur `Shift + Espace` : le menu s'ouvre.
2. Clique sur la roue dentée, page « Général », pour choisir ta langue. La ligue se choisit dans
   la page « Prix » : prends celle de ton personnage, les prix en dépendent.
3. Dans [Path of Building 2](https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2),
   ouvre ton personnage, puis « Import/Export Build », « Generate » et « Copy ».
4. Page « Mon build » : colle ce code sous « Mon personnage ».
5. Vérifie la « Compétence principale ». Tes objets sont jugés d'après elle : si ce n'est pas ton
   sort ou ton attaque principale, change-la dans la liste.

6. En pleine campagne, active aussi [le mini-guide](#la-campagne-pas-à-pas).

Plus tard, copie un nouveau code et clique sur « Mettre à jour mon perso » dans le menu.

![Page Mon build](images/mon-build.png)

Un doute ? Menu, roue dentée, page « Vérification » : elle dit si le jeu est trouvé, si son journal
est lu, si tes touches répondent et si les prix sont chargés, avec quoi faire sinon. Le bouton
« Copier ces informations » permet de demander de l'aide, sans rien de personnel dedans.

![Page Vérification](images/verification.png)

## La grande fenêtre

`F4` ouvre une grande fenêtre par-dessus le jeu, avec tout au même endroit. Le bouton « Ouvrir en
grand » du menu fait pareil.

![La grande fenêtre](images/grande-fenetre.png)

- **Changer de page** : clique à gauche, ou appuie sur une touche de `1` à `7`.
- **La fermer** : `F4`, `Échap`, le bouton « Fermer », ou un clic à côté. Tu reviens tout de suite
  au jeu.

L'accueil montre ton temps de jeu des 14 derniers jours, tes maps, tes morts, la valeur de ton coffre
et ce qu'il faut changer d'abord sur ton personnage. Passe la souris sur la courbe pour voir un jour.
Les jours où tu as joué avant d'installer l'application comptent aussi, si le journal du jeu les a
encore. Il faut avoir cliqué sur « Suivre ma zone » une fois.

## Les touches

| Touche | Ce qu'elle fait |
| --- | --- |
| `Shift + Espace` | Ouvre et ferme le menu |
| `Échap` | Ferme tous les menus |
| `Ctrl + D` sur un objet | Son prix, et s'il est mieux que ce que tu portes |
| `Ctrl + Alt + D` sur un objet | Pareil, mais la fenêtre reste ouverte |
| `F4` | Ouvre et ferme [la grande fenêtre](#la-grande-fenêtre) |
| `F6` | Campagne, arbre, équipement à changer, gemmes et carnet de farm |
| `Ctrl + F6` | Coche l'étape de campagne en cours |
| Clic sur la croix d'un panneau | Le ferme, sans autre touche |
| `Ctrl` + clic dans un panneau épinglé | Se sert du panneau sans ouvrir le menu |
| `Ctrl` + molette sur un panneau | Agrandit ou réduit ce panneau seulement |
| `Alt` maintenu | Cache les panneaux épinglés un instant |
| `F7`, coffre ouvert | Valeur de l'onglet affiché |
| `F7`, inventaire ouvert | Ajoute ton butin à ta dernière map |
| `F5` | Va dans ton repaire (`/hideout`) |
| `F9` | Retourne au choix du personnage (`/exit`) |

![Le menu](images/menu.png)

### Changer une touche

1. `Shift + Espace`, puis la roue dentée, puis « Raccourcis ».
2. Clique sur une case et appuie sur la nouvelle touche. `Retour arrière` l'efface.
3. Ferme la fenêtre : le changement est gardé.

`F5` et `F9` se changent dans la page « Commandes de chat ». Ne mets jamais la même touche à deux
endroits, et évite celles que tu utilises déjà dans le jeu.

![Page Raccourcis](images/raccourcis.png)

## La campagne pas à pas

Un petit bandeau reste à gauche de l'écran pendant toute la campagne. Il dit quoi faire dans la
zone où tu es, où chercher, quoi ramasser ou à qui parler ensuite, et ce qu'il reste à prendre
avant de changer d'acte. Sous « En option », il donne les coffres et les monstres rares qui valent
le détour, avec ce qu'ils rapportent. Il change tout seul à chaque zone.

Pour l'activer, une seule fois :

1. `F6` en jeu, onglet « Campagne ».
2. Clique sur « Suivre ma zone ». L'application lit alors le journal du jeu, sur ton PC seulement.
3. Change de zone : le bandeau apparaît.

![Le mini-guide en jeu](images/mini-guide.png)

- **Le déplacer** : maintiens `Ctrl` et tire-le. Sans `Ctrl`, tes clics vont au jeu. Si le menu
  est ouvert, pas besoin de `Ctrl`.
- **Changer sa taille** : maintiens `Ctrl` et tourne la molette dessus, ou clique sur les loupes
  qui apparaissent en haut.
- **Cocher une étape** : les étapes finies se cochent presque toutes seules. Quand le bandeau
  affiche « Fait ? », appuie sur `Ctrl + F6`.
- **Le cacher** : il se cache en ville après 45 secondes, et dans les maps. Pour l'enlever, clique
  sur sa croix. Pour le remettre, `Shift + Espace` puis « Mini-guide ». Tu peux aussi ne garder qu'un court rappel à l'entrée de
  chaque zone : décoche « Garder ce rappel affiché jusqu'à la fin de la campagne ».
- **Ton temps par acte** : `F6`, onglet « Campagne », au-dessus des zones de chaque acte.
- **Tes résistances** : le jeu retire 10 % de Fire, Cold et Lightning à partir de l'acte 2, 20 % à
  partir de l'acte 3, et jusqu'à 60 % en fin de jeu. Le bandeau te prévient, et les totaux du menu
  suivent. Un personnage importé avant la version 1.8.0 est à importer une nouvelle fois.

## À chaque niveau

Avec un [build à suivre](#suivre-un-build), une petite fenêtre montre ton prochain point d'arbre et
la gemme à monter, pendant 25 secondes. Maintiens `Ctrl` pour la tirer ailleurs ou changer sa taille.
Elle garde sa place, et reste ouverte tant que tu t'en sers.

## Après chaque map

Quand tu sors d'une map, un petit résumé s'affiche 15 secondes en haut : son temps, tes morts, et ta
moyenne depuis le début de la session.

Pour garder aussi ce que tu as ramassé :

1. En rentrant de map, ouvre ton inventaire ou ton coffre.
2. Appuie une fois sur `F7`, avant de ranger.

Le butin s'ajoute à la map que tu viens de finir, avec sa valeur. Tes 100 dernières maps sont dans la
grande fenêtre, page « Maps », rangées par jour. Un objet compté à tort, acheté par exemple ? Clique
dessus pour l'enlever.

![Les dernières maps et leur butin](images/butin.png)

L'application reconnaît les orbes, runes, essences, fragments, Omens et gemmes brutes. Elle ne donne
pas de prix aux objets rares, aux uniques ni aux Waystones de ton inventaire.

Le carnet retient aussi tes meilleures maps, les plus rapides où tu meurs le moins, dès que tu en as
fait deux plus d'une fois.

## Les Waystones dangereuses pour toi

1. Importe ton personnage, puis ouvre ton coffre sur tes Waystones.
2. `Shift + Espace`, « Waystones », « Montrer les dangereuses pour moi ».

L'application écrit la recherche dans le coffre du jeu : les Waystones qui s'allument ont un mod
dangereux pour ta défense. C'est le même avis que sur la fiche d'une Waystone avec `Ctrl + D`.

## Surveiller des prix

`Shift + Espace`, « Prix par nom » : tes objets suivis s'affichent avec leur prix et leur courbe sur
7 jours. Cherche un objet et clique sur son étoile pour l'ajouter ou l'enlever.

## Fermer un panneau

Chaque panneau a une petite croix. Un clic dessus suffit, même s'il est épinglé et sans maintenir
`Ctrl`. Pendant 8 secondes, un bouton permet de le remettre si tu t'es trompé.

![Fermer un panneau](images/croix.png)

Le mini-guide, le résumé de map et la fenêtre de niveau s'affichent tout seuls. Pour en couper un, ou
le remettre : `Shift + Espace`, « S'affichent tout seuls ».

## Garder un panneau affiché

L'épingle en haut d'un panneau (`F6` ou `F7`) le laisse à l'écran pendant que tu joues. Tes clics
vont alors au jeu. Pour t'en servir, maintiens `Ctrl` et clique dedans : tu peux ensuite changer
d'onglet, défiler et cliquer normalement, jusqu'à ce que ta souris sorte du panneau. `Alt`
maintenu le cache un instant.

Pendant la campagne, le mini-guide prend bien moins de place que `F6` épinglé, et dit l'essentiel.
Il n'apparaît que si `F6` est fermé.

## Changer la taille

- **Un seul panneau** : `Ctrl` + molette dessus, ou les deux loupes en haut. Sa taille est gardée.
- **Tous les panneaux** : menu, roue dentée, page « Général », « Taille de l'interface ». 16 est la
  taille normale, 12 donne des panneaux un quart plus petits.

## Suivre un build

Page « Mon build », sous « Build à suivre », colle le code Path of Building 2 d'un guide ou d'un
autre joueur, ou choisis un fichier `.build`. Puis `F6` en jeu :

- **Campagne** : les zones des actes 1 à 6 dans l'ordre, avec les récompenses permanentes.
- **Arbre** : les prochains points à prendre, ceux à retirer, et les points de Weapon Set.
- **Équipement** : la pièce à changer d'abord, avec une recherche toute prête sur le site de trade.
- **Gemmes** : celles qui manquent, et le niveau que tu peux déjà atteindre.
- **Maps** : un carnet de farm, avec tes gains si tu lis ton inventaire avec `F7` après chaque map.

Sans build à suivre, l'onglet Équipement marche aussi : il compare tes pièces aux meilleurs mods
possibles pour ta compétence.

![Onglet Équipement d'un Deadeye](images/equipement.png)

## Si quelque chose ne marche pas

| Problème | À essayer |
| --- | --- |
| Tu ne sais pas d'où ça vient | Menu, roue dentée, page « Vérification » : une croix rouge montre ce qui bloque. |
| Rien ne s'affiche en jeu | Mets le jeu en « Windowed Fullscreen ». Si le jeu est lancé en administrateur, lance aussi l'application en administrateur, ou mieux, aucun des deux. |
| Une touche ne répond pas | Le menu dit si un autre logiciel la prend déjà : change-la, ou ferme ce logiciel. Sinon, vérifie qu'elle n'est pas prise deux fois dans « Raccourcis », et qu'Exiled Exchange 2 est fermé. |
| Le prix affiché est celui de l'objet d'avant | Page « Prix » : augmente l'attente avant de lire l'objet copié. |
| Les prix ne correspondent pas | Vérifie la ligue choisie. |
| Le mini-guide n'apparaît pas | `Shift + Espace`, clique sur « Mini-guide », puis change de zone. Il ne s'affiche ni dans les maps, ni quand `F6` est ouvert. |
| Les résistances du menu sont fausses | Importe ton personnage une nouvelle fois. Pendant la campagne, active « Suivre ma zone » : le malus de ton acte est alors le bon. |
| Un panneau est trop grand ou trop petit | `Ctrl` + molette dessus. |
| « Exile Azimuth ne peut pas être fermé », ou « Extraction : erreur d'écriture du fichier » pendant l'installation | Il n'y a sans doute plus assez de place sur le disque `C:` : libère 2 Go, redémarre le PC, puis relance l'installateur. Tes réglages sont gardés. Si ça continue, regarde si ton antivirus a bloqué un fichier. |
| Le jeu est moins fluide avec le mini-guide | Page « Mon build » : décoche « Garder ce rappel affiché jusqu'à la fin de la campagne ». |
| `F7` ne reconnaît pas l'onglet | Il lit les onglets spéciaux (Currency, Essence, Runes…), pas les onglets ordinaires. |
| Le prix d'une currency n'a plus la liste des échanges | Le site de trade la réserve aux comptes connectés. Le prix de poe.ninja reste affiché. |
| « Trop de recherches » | Le site de trade limite les recherches : attends quelques minutes. |

## Tes données

L'application n'a pas de compte et ne demande pas ton mot de passe. Tes réglages et ton build
restent sur ton PC, dans `%APPDATA%\lich-overlay`. Elle appelle le site de trade officiel, le
serveur d'Exiled Exchange 2 et poe.ninja pour les prix, le site des images du jeu, et cette page
pour les mises à jour. Un lien de build collé est lu sur son site. Le journal du jeu n'est lu que
si tu l'actives, et seulement sur ton PC.

L'application ne joue pas à ta place et n'écrit rien dans le jeu, à part les commandes de chat que
tu envoies d'une touche et le chemin du build à suivre, dans le Build Planner officiel.

## Licence

Basé sur [Exiled Exchange 2](https://github.com/Kvan7/Exiled-Exchange-2) de Kvan7, issu
d'[Awakened PoE Trade](https://github.com/SnosMe/awakened-poe-trade) de SnosMe (Alexander
Drozdov). Licence MIT, voir [LICENSE](LICENSE).

This product isn't affiliated with or endorsed by Grinding Gear Games in any way.
