# POE GLERI HELPER

Un petit outil pour Path of Exile 2. Il te dit si un objet vaut quelque chose et ouvre la bonne recherche sur le site de trade.

**[Télécharger la dernière version](https://github.com/pinllau/poe-gleri-helper/releases/latest)** (Windows, jeu en anglais)

> This product isn't affiliated with or endorsed by Grinding Gear Games in any way.

## Installation

1. Télécharge puis lance le fichier `POE-GLERI-HELPER-Setup-….exe`. Pour une mise à jour, fais pareil par-dessus l'ancienne version : tes réglages sont gardés.
2. Windows va probablement afficher « Windows a protégé votre ordinateur ». C'est normal : l'outil n'est pas signé (un certificat coûte cher). Clique sur **Informations complémentaires**, puis sur **Exécuter quand même**.
3. L'installation se fait toute seule. Un raccourci **POE GLERI HELPER** est créé sur le bureau.

L'outil tourne en arrière-plan : un **G doré** apparaît près de l'horloge (si tu ne le vois pas, clique sur la petite flèche ^ à côté de l'horloge).

## Réglage du jeu

Mets le jeu en mode **Fenêtré** ou **Plein écran fenêtré** (Options > Graphismes). En plein écran classique, la fenêtre de l'outil ne peut pas s'afficher par-dessus le jeu.

## Utilisation

1. En jeu, passe la souris sur un objet.
2. Appuie sur **Ctrl+D**.
3. Une fenêtre s'ouvre avec les mods de l'objet. Coche ou décoche ce que tu veux chercher, ajuste les minimums si besoin.
4. Clique sur **Rechercher** : la recherche s'ouvre dans ton navigateur, sur le site de trade officiel.
5. **Échap** ferme la fenêtre.

Pour les **waystones**, pas besoin de cliquer : Ctrl+D ouvre directement la recherche. Si l'outil affiche 💰 JE SUIS RICHE 💰 ou 💎 JACKPOT 💎, sa fenêtre reste devant le navigateur jusqu'à ton retour en jeu. La recherche directe se désactive dans les réglages.

Le raccourci ne marche que quand le jeu est au premier plan : ailleurs, Ctrl+D garde son usage normal.

## Crafter des waystones à vendre

**Ctrl+G** en jeu ouvre un guide pas à pas : trier tes waystones, les monter à 6 mods, les corrompre, puis récupérer celles qui valent cher. Chaque étape a son texte de recherche : clique sur **Copier**, puis colle-le dans la recherche de ton coffre. Seules les waystones concernées restent allumées.

- **Étape 0** (facultative) : pour acheter des waystones pas chères. **Trade** ouvre la recherche sur le site de trade (waystones magiques seulement, car une rare coûte bien plus de gold à l'achat), et le texte à copier se colle dans la boutique d'un joueur. Règle le prix maximum en haut de la fenêtre.
- **Étape 6** : les waystones à 7 et 8 mods. Beaucoup se vendent 2 ou 3 chaos, quelques-unes ne valent rien.
- **Étape 7** : le reste qui se vend, surtout à petit prix.

La Vaal Orb est irréversible et son résultat est aléatoire : ne corromps que ce que tu acceptes de perdre. La fenêtre se déplace en la tenant par son titre.

## Comment lire la fenêtre

| Ce que tu vois | Ce que ça veut dire |
|---|---|
| Ligne **orange** | Mod épique : il vaut très cher |
| Ligne surlignée en **violet** | Mod important |
| 💰 **JE SUIS RICHE** 💰 | Objet de valeur : ne le vends pas au marchand ! (un mod épique et au moins un autre mod important ; pour les waystones, de grosses stats qui vont bien ensemble) |
| 💎 **JACKPOT** 💎 | Waystone exceptionnelle, encore au-dessus : prends le temps de bien fixer son prix |
| **T1**, **T2**… | Tier du mod : T1 est le meilleur |
| ★ et ↑ | Le mod est au maximum de son T1. La flèche met la recherche à cette valeur exacte |
| 💩 | Mod sans valeur (tier T4 ou pire, ou mod qui n'intéresse personne) |
| Case cochée d'office | Ce qui compte vraiment pour le prix |

Pour les **devises** (orbes, runes, essences, gemmes…), la fenêtre affiche directement le prix moyen en chaos et en divine, la tendance et le graphe des 7 derniers jours (données de poe.ninja). Le bouton ouvre la page de l'objet sur poe.ninja.

Pour les **uniques identifiés**, la fenêtre a deux parties :

- **Tendance (poe.ninja)** : le prix moyen, la tendance, le graphe et le nombre d'annonces. C'est une moyenne, sans tenir compte de tes jets.
- **La recherche** : tous les mods reconnus sont cochés, à 90 % de leur valeur. Aucune annonce ? Décoche un mod ou baisse un minimum.

Pour un **unique non identifié**, il n'y a pas de tendance : il ne se vend pas au prix d'un unique identifié. S'il y a plusieurs uniques possibles sur la base, la liste indique où chacun tombe : coche le tien, puis cherche.

## Réglages

Clic droit sur le **G doré** près de l'horloge :

- **Ligue** : la ligue de ton personnage.
- **Mode de vente** : Instant Buyout par défaut.
- **Minimum proposé** : de combien la recherche descend sous la valeur de ton objet (-10 % par défaut). Sans effet sur les waystones, cherchées avec leurs vraies stats.
- **Raccourci** et **Raccourci aide au craft** : si Ctrl+D ou Ctrl+G te sert déjà à autre chose.
- **Waystones : recherche directe** : décoche pour choisir tes filtres avant de chercher.
- **Quitter**.

Tes réglages sont gardés d'une fois sur l'autre.

## Ce que fait l'outil, et ce qu'il ne fait pas

- À chaque appui sur Ctrl+D, il copie l'objet sous ta souris (comme un Ctrl+C) et lit le presse-papiers **une seule fois**. Il ne le surveille jamais en arrière-plan.
- Il ouvre des pages du site de trade dans ton navigateur, et demande le prix des devises et des uniques à poe.ninja. Il n'envoie rien d'autre.
- Il ne lit et ne modifie ni la mémoire, ni les fichiers, ni le trafic réseau du jeu.
- Il ne te demande jamais ton mot de passe.

Grinding Gear Games n'encourage pas les outils tiers et n'en garantit aucun : tu l'utilises sous ta responsabilité.

Les prix et les alertes sont des estimations : vérifie toujours avant de vendre.

## Désinstaller

Paramètres Windows > Applications > Applications installées > **POE GLERI HELPER** > Désinstaller.

## Crédits

La liste des mods vient d'[Exiled Exchange 2](https://github.com/Kvan7/Exiled-Exchange-2) (licence MIT). Les lieux où tombent les uniques viennent du [wiki PoE 2](https://www.poe2wiki.net) (licence CC BY-NC-SA 3.0). Les prix des devises et des uniques viennent de [poe.ninja](https://poe.ninja).
