# Specs

## Introduction
Création d'un jeu codé en java (+javaFX) en réseau permettant de reproduire le concept des chaises musicales. Les joueurs clients rejoignent une "room" gérée par un serveur et doivent rejoindre le plus vite possible des "zones safe" en déplaçant leur personnage dès que la musique s'arrête. Les joueurs les plus rapides remportent le plus de points. Le plus lent et les joueurs éliminés en bougeant trop tôt ne gagnent pas de points.

## Technologies
* GUI : Java FX
* Réseau : Kryonet
* Niveau (Environnement) : Tiled

## Interface graphique
Le jeu disposera d'une boîte de dialogue à l'exécution du programme afin de rechercher et choisir une partie à se connecter. Une fois dans une partie l'interface principale du jeu est dévoilée. Pour plus de simplicité la taille de la fenêtre de jeu sera tout d'abord fixée.


## Multijoueur
L'architecture de l'application sera de type client/serveur, le serveur sera une application console qui pourra être hébergée soit en local, ou dans un cloud.

Le serveur pourra bien entendu gérer plusieurs parties en même temps. Le serveur devra décider de quand afficher les chaises "safe-zones" et vérifier quel est le joueur qui se trouvera sans chaise afin de mettre à jour le score.

Pour simplifier le traitement qui est déjà complexe, les collisions seront gérer du côté client et ne seront pas validées par le serveur, ce qui peut malheureusement permettre à certains malhonnête de tricher.

Les déplacements des autres joueurs devront être synchroniser à travers le server. Si ces déplacements sont sacadés, des lissement de courbes devront être effectué sur les positions. 

Le serveur sera programmer à l'aide de kryonet, qui permet d'envoyer des objects java à travers le réseaux. Ce dernier tout comme le client devra respecter un protocole de communication qui sera établie durant l'architecture du programme.

## Gameplay et pouvoir

Le joueur se déplacera avec les touches WSAD, cependant il n'est pas possible pour lui de s'arrêter (Ceci pour dynamiser le jeu). Afin de rendre le gameplay plus intéressant il est possible de récuperer certains pouvoirs durant le jeu tels:
* Ralentissement des autres joueurs
* Lancer un projectile qui peut ralentir ou stopper un adversaire

Une musique (Qui peut être personnalisée) tourne en boucle jusqu'à un temps déterminé aléatoirement par le serveur. Une fois la musique arrêtée les chaises "safe-zones" apparaîtront.

## Design 
Le design artistique du jeu sera le plus minimaliste possible : les joueurs seront représentés par des points de couleurs et les chaises par des cercles de couleurs également.

Le design de base sera le flat design.