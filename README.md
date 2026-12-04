# Le Père Noël contre les Santos

Jeu d'arcade 8-bit de Noël par l'équipe Yeita. Tout tient dans un seul fichier, `index.html` : HTML, CSS et JavaScript, sans dépendance ni build.

## Jouer

Ouvre `index.html` dans un navigateur, ou va sur la version en ligne (GitHub Pages) si elle est activée.

## Règles

- Ramasse les **20 cadeaux** cachés dans les 6 salles.
- Livre-les tous au pied du sapin, dans la clairière : s'il en manque un, il refuse.
- Évite les Santos. Tu as 3 vies.
- Score : 100 points par cadeau, plus un bonus de temps et un bonus de vies à la livraison.

## Commandes

- **Clavier** : flèches ou ZQSD pour bouger, P ou Échap pour la pause.
- **Mobile** : la croix à l'écran, ou glisse le doigt sur le labyrinthe.

## Secrets

Deux salles cachées et deux codes à découvrir. Indice : certains murs ressemblent à des portes.

## Technique

- Labyrinthes générés à partir d'une graine fixe : chaque partie a les mêmes salles.
- Sons et musique synthétisés avec la Web Audio API (Jingle Bells, 1857, domaine public).
- Police : Press Start 2P et VT323 (Google Fonts).
- Le meilleur score est gardé dans le navigateur (localStorage).
