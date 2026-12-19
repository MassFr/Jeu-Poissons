# Le récif des poissons

**▶ Jouer : https://massfr.github.io/Jeu-Poissons/**

Jeu pour smartphone destiné aux enfants de 4 à 6 ans, dans un style papier découpé.
Il n'y a pas de texte à lire, pas d'échec, pas de pub et pas d'achat intégré, et toutes les consignes sont dites à voix haute.

## Contenu

- **Accueil, le récif** : on y retrouve tous les poissons créés par l'enfant, qui restent d'une partie à l'autre. L'écran montre un compteur, un bouton orange + pour créer un poisson et un bouton vert ▶ pour choisir un jeu.
- **Le choix du jeu** : une grande grille où chaque jeu a sa petite scène animée. Au premier toucher, le nom du jeu est dit à voix haute, et au deuxième le jeu se lance.
- **Les 8 mini-jeux** : l'aquarium à nourrir, la pêche aux couleurs, le poisson qui suit le doigt, Crée ton poisson (couleur, taille petit, moyen ou grand, dessins), le tri marin, le cache-cache sous-marin, le concert de poissons et la mémoire musicale. Dans la mémoire musicale, les poissons chantent une suite de notes que l'enfant répète. La suite s'allonge jusqu'à 6 notes, et après une erreur on réécoute, sans jamais perdre.

## Voix

- Le bouton de réglages, sur l'accueil, à côté du haut-parleur, est réservé aux parents. On y choisit la voix qui lit les consignes parmi les voix installées sur l'appareil, sa hauteur et sa vitesse, ou l'un des styles tout prêts : Normale, Douce ou Dessin animé.
- Chaque poisson parle avec sa propre voix, plus aiguë pour les petits et plus grave pour les grands. On peut couper ces voix dans les réglages.

## Musique

- La **Musique du récif** est un air de synthé original, joyeux et entraînant, composé pour le jeu et joué directement par le navigateur, sans fichier audio.
- **Au clair de la lune** est l'air traditionnel, qui appartient au domaine public. Il est arrangé en instrumental dans le même style, et joué lui aussi par le navigateur.
- Avec **Ma musique**, les parents choisissent un fichier audio sur leur appareil. Ce fichier reste dans le navigateur (IndexedDB) : il n'est jamais envoyé, publié ni ajouté à ce dépôt.
- À chaque victoire, une petite fanfare originale de 2 secondes se joue, la musique de fond baisse pendant ce temps et tous les poissons à l'écran dansent.
- Le choix de la musique et son volume se règlent dans le panneau des parents.

## Technique

Tout le jeu tient dans un seul fichier, `index.html`, en HTML, CSS et JavaScript, sans dépendance.
Les poissons sont enregistrés dans le `localStorage` du navigateur. Quand le jeu tourne comme artifact Claude, ils sont aussi enregistrés dans la base de l'artifact.
La voix vient de la synthèse vocale du navigateur, en français, ou de la voix Claude quand elle est disponible.

Pour jouer, il suffit d'ouvrir `index.html` dans un navigateur.
