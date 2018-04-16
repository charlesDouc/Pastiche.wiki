***Notes :** Avant tout, je tiens à dire que mon but avec ce projet est de reconstruire le jeu. En effet, je trouve les types de jeu **Bubble Puzzle** un peu ennuyant et sans intérêt. Bien que je comprends son utilité à bien transmettre des notions de bases pour la conception de jeu dans **Unity**, je désire avant tout à **recréer** le jeu de façon expérimentale. Cette nouvelle notion de direction du projet m’est venue après avoir sorti ces idées.*

# Refonte de la mécanique

Après mon troisième prototype, j'ai du me concentrer sur un problème majeur qui ruinait l'expérience de jeu. En effet, plusieurs de mes objets avaient de la misère dans leur mouvement dû à des relations parent/child. La source du problème était en fait la rotation et la transformation à frame calculé. Les objets child avaient parfois de la misère à recevoir les nouvelles données de la part des parents à cause des transformation indépendentes de ces derniers.

Bref, je ne pouvais pas continuer à développer des puzzles en me basant sur le système de mon troisième prototype. Tant qu'à repenser au système des puzzles, je me suis posé la question sur qu'est-ce que je pourrais modifié pour amélioré la mécanique du jeu. 

Après un avoir fait essayer certain puzzles à des amis, je me suis rendu compte que le rythme du jeu est très lent. Le joueur entre sa commande, et doit attendre que les objets entrent en collision avant de continuer. De plus, il y avait beaucoup de commandes disponibles (getcolone -> fire). Il était difficile pour le joueur de comprendre les fonctionalités de chacune des fonctions.

ALors mon but premier pour la refonte de ma mécanique était de rendre le jeu plus amusant et plus facile à prendre en main. Ma précédente itération ayant plusieurs temps morts, je voulais cette fois-ci que le joueur soit toujours en intéraction avec le clavier. Amplifiant en même temps l'apect *hacker* que j'essais de donner à mon jeu.

# Création de puzzle

Après quelque essais, j'ai trouvé l'orientation que mon jeu final prendrais. Toutefois, cette nouvelle approche n'a plus aucun rapport avec les mécaniques d'un bubble puzzle traditionnel. Rendu à ce point-ci, avec tous les essais que j'ai effectué tout au long de la session, je ne voyais pas l'importance de garder une référence au jeu original.

À présent, le but du jeu est de traverser une série de puzzle, constitué de sphères et de cubes. Le joueur doit contrôler les sphère via la console, pour les emprisonner dans des cubes vides. Les fonctions lancés par le joueur contrôlent toutes les sphères à l'écrant en simultanné. 

Ainsi, après avoir programmé un premier puzzle simple et m'assurer que le tout fonctionnait, je me suis lancé dans l'écriture d'une multitude de puzzle. Je ne savais pas exactement le nombre total de puzzle que je voulais avoir dans mon jeu final, mais je ne voulais pas en avoir seulement trois ou 4. Aussi, je voulais que mes 5 premiers puzzles servent à apprendre les mécaniques au joueur.

Le premier niveau serait pour démontrer que une sphère peut se déplacer sur les rails/lignes blanche jusqu'au cube vide et ce, seulement en répondant à une fonction : «goright». Le deuxième puzzle serait la même chose que le premier, mais cette fois-ci une deuxième ligne est ajoutée accompagnée d'une deuxième sphère. Le joueur comprendra alors qu'il contôle toutes les sphères en même temps. Des blocker sont ajoutés pour stopper les élans des sphère, rendant les solutions aux puzzles plus complexe (plus qu'une fonction).

Pour la deuxième partie du jeu, je voulais intégrer une nouvelle formule de puzzle. Rien de trop compliqué, seulement une nouvelle manière de résoudre les énigmes. J'ai alors implémenté les lignes inverses, qui réplique le sens contraire des fonctions envoyés. Par exemple, si une sphère va vers le haut suite à l'entrée de commande «goup», la sphère sur la ligne inverse elle, ira vers le bas. 

# Feedback

Quelque chose sur laquelle je voulais porter une attention particulière était le feedback. Bien que j'aurais pu surchargé la console d'information par rapport à ce qu'il se passe dans le jeu, je désirais trouver une solution plus élégante. 

C'est pourquoi je me suis concentré sur les effets sonores. Chaque instant qu'une sphère entre en collL'sion, elle émet un son respectif selon l'objet rencontré. De plus lorsqu'une sphère entre dans un cube vide, ce dernier et la sphère change de couleur afin de démontrer clairement les éléments activé. Une fois tous les cubes vides remplis, le niveau est complété, une animation se produit, et le prochain puzzle est chargé. 

Sur le même sujet, les lignes inversées de la deuxième partie sont dotées d'une couleur vive afin de les différencier des lignes standard. Ainsi, chaque fois qu'un ensemble de rail rouge est présent à l'écran, le joueur est en mesure de comprendre que des mouvements inversés auront lieu pour résoudre le puzzle.

# Les visuels

Bien évidemment, dû à la console, mon esthétique visuelle serait orienté vers l'univers informatique et technologique. Toutefois, je voulais mélanger l'aspect 2D des logiciels à lignes de commande ainsi qu'un environnement 3D pour créer un effet de contaste. 

Lorsque le jeu est lancé, j'ai simulé un démarrage de vieux terminal suivi d'un splash screen représentant le nom d'une compagnie fictive. J'ai rajouté un petit ginggle, m'inspirant d'abbord des intros de vieilles console jeux vidéos. 

Mes intentions étaient d'avoir une forme narrative, sans toutefois être explicite. Le joueur est témoin d'une courte séquence de chargement, au cours de laquelle on apercçoit des tentatives de piratage. Après quelque essais, le joueur recçoit l'accès au logiciel de décryptage, un visuel est chargé, et la partie commence. 

À chaque fois qu'un puzzle est complété, ce dernier brise son aspect 2D pour se lancer ensuite en direction du joueur. De plus à chaque cinq énigmes résolus, un nouvel élément 3D fait son apparition dans le décor. Voici la séquence esthétique du jeu:

* **1 à 5** : Rectangle gris. Rappelant l'interface *SCUMM*.
* **6 à 10** : Toujours dans un rectangle, toutefois une grille numérique se forme à l'horizon et se rapproche.
* **11 à 15** : Une nouvelle grille numérique prend la conquête du ciel, créant ainsi un tunnel (inspiré des films *Tron*).
* **16 à 20** : Les bordures noires de gauche et droite se déplacent et donnent un effet plus panoramique.
* **20 à 25** : Le jeu est complété, toutes les bordures se déplacent. Le joeur se trouve à présent dans un envirronnement complétement 3D.

Je voulais que la fin soit intéressante et mystérieuse. Je ne voulais pas que tout s'éteigne --> You Win. C'est pourquoi j'ai d'abbord inclu une scène ou un simple puzzle est accompagné d'une multitude de lignes inverses. L'effet est, à mon avis, satisfaisant. Tous les casse-tête se résoudre en même temps, suivi du son et de leurs animation. Le joueur est ensuite plongé dans une séquence intriguante accompagné de bruits informatiques. Une base de donnée? Un espace de chargement? L'internet? Peut-être... Après quelque secondes, la séquence retourne sur un écran noir. Le score est montré (nombre de coup total). La partie est terminée.

# Conclusion 

C'était une expérience intéressante. En bout de ligne, ce que je retiens le plus, c'est que Unity n'est pas fait à la base pour créer des logiciels consoles. Ce projet est de loin le plus complexe en terme de scripting. Cela peut s'expliquer par le fait que la plupart des fonctions intégrés par Unity, devait être expliqué à la console. Les collisions, les déplacement, les lignes pré-écrites, etc. Toutefois, je ne peux dire que je regrette mon choix d'avoir opté pour l'utilisation d'une console. J'ai appris beaucoup de cette expérience, et je crois avoir évolué un peu plus en tant que dévelopeur. 

Je ne recommanderais peut-être pas quelqu'un à l'utilisation de console dans Unity, mais je dois dire que c'est un beau défi. Je suis satisfait du résultat final, bie que cela aie pris beaucoup de temps à déterminer la direction que je voulais prendre. Il suffit que d'analyser mes précédents prototypes pour se rendre compte que le jeu final est très différent de ces derniers. Je crois que la cause est l'évolution. Si je devais renommer ce projet, je l'appellerais essai-erreur. Tellement de concept imaginé, bâti, testé et jeté à la poubelle. Alors que je me concentrais sur des mécaniques compliquées au début, j'ai commencé à simplifier mon jeu pour le rendre plus accessible. 

Lorsqu'on regarde Specter dans son état actuel, il est intéressant de remarqué que la console est l'essence même du jeu. Si j'avais présenté le même jeu avec des contrôles liées sur les flèches directionnelles et non sur des lignes de commande, je crois que j'aurais créé un flop sans histoire. Maintenant que le joueur doit écrire constamment pour effectuer une simple tâche, là il y a de quoi de nouveau, de rafraichissant.

Bref, *Specter* est un court jeu se voulant être une expérience en soi. C'est pourquoi j'aime les engins de jeux vidéos. C'est pour moi une zone d'exploration sans limite dans laquelle je peux créer ce que je veux. Ce projet en est un résultat et je sais que ce ne sera pas le dernier.

Sur ce, j'espère que vous apprécierai *Specter*. 

CD