# Specs

## Introduction
Création d'un jeu codé en java (+javaFX) en réseau permettant de reproduire le concept des chaises musicales. Les joueurs clients rejoignent une "room" gérée par un serveur et doivent rejoindre le plus vite possible des "zones safe" en déplaçant leur personnage dès que la musique s'arrête. Les joueurs les plus rapides remportent le plus de points. Le plus lent et les joueurs éliminés en bougeant trop tôt ne gagnent pas de points.

## Technologies
* GUI : Java FX
* Réseau : Kryonet
* Niveau (Environnement) : Tiled

## Interface graphique
Le jeu disposera d'une boîte de dialogue à l'exécution du programme afin de rechercher et choisir une partie dans laquelle on pourra se connecter. Une fois dans une partie, l'interface principale du jeu est dévoilée. Pour plus de simplicité la taille de la fenêtre de jeu sera tout d'abord fixée. Le joueur pourra également à l'aide de cette boite de dialogue créer une nouvelle partie.

L'interface principale de jeu comprendre l'affichage du tableau de jeu, mais également le score actuel de chaque joueurs et le temps/round restant.


## Architecture multijoueur
L'architecture de l'application sera de type client/serveur, le serveur sera une application console qui pourra être hébergée soit en local, soit dans un cloud.

Le serveur pourra bien entendu gérer plusieurs parties en même temps. Il devra décider de quand afficher les chaises "safe-zones" et vérifier quel est le joueur qui se trouve sans chaise afin de mettre à jour le score.

Pour simplifier le traitement qui est déjà complexe, les collisions seront gérées du côté client et ne seront pas validées par le serveur, ce qui peut malheureusement permettre à certains malhonnêtes de tricher.

Les déplacements des autres joueurs devront être synchronisés à travers le server. Si ces déplacements sont saccadés, une [interpolation linéaire](https://en.wikipedia.org/wiki/Linear_interpolation) devra être effectué sur les positions. 

Le serveur sera programmé à l'aide de kryonet, qui permet d'envoyer des objects java à travers le réseau. Ce dernier, tout comme le client, devra respecter un protocole de communication qui sera établi en même temps que l'architecture du programme.

## Gameplay et pouvoir

Le joueur se déplacera avec les touches WSAD. Cependant il n'est pas possible pour lui de s'arrêter (Ceci pour dynamiser le jeu). Afin de rendre le gameplay plus intéressant il est possible de récupérer certains pouvoirs durant le jeu tels que:
* Ralentissement des autres joueurs
* Lancer un projectile qui peut ralentir ou stopper un adversaire

Les pouvoirs seront distribué aléatoirement à la fin de chaque "round" à certains joueurs.

Une musique (Qui peut être personnalisée) tourne en boucle jusqu'à un temps déterminé aléatoirement par le serveur. Une fois la musique arrêtée les chaises "safe-zones" apparaîtront.

## Design 
Le design artistique du jeu sera le plus minimaliste possible : les joueurs seront représentés par des points de couleurs et les chaises par des cercles de couleurs également. L'environnement sera également très "épuré".

Le design de base sera le flat design.

## Nice to have
Ajouter d'autres pouvoirs tels que l'inversion des commandes, possibilité de voir les chaises à l'avance.