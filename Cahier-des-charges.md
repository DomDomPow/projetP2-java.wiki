# But du projet
Création d'un jeu codé en java (+javaFX) en réseau permettant de reproduire le concept des chaises musicales. Les joueurs clients rejoignent une "room" gérée par un serveur et doivent rejoindre le plus vite possible des **"zones safe"** en déplaçant leur personnage dès que la musique s'arrête. Les joueurs les plus rapides remportent le plus de points. Le plus lent et les joueurs éliminés en bougeant trop tôt ne gagne pas de points.

## Cas de victoire
Une partie se joue sur X rounds, les joueurs les plus rapides gagnent le plus de point et le dernier ne gagne pas de points. A la fin des rounds, le joueur avec le plus de points remporte la partie.

## Cas de défaite
Si les personnages bougent avant la fin de la musique, ils sont automatiquement éliminés pour le round en cours. Comme il y a nJoueurs-1 "zones safe", le dernier joueur ne gagne pas de points lorsque tous les autres ont atteint une "zone safe".


