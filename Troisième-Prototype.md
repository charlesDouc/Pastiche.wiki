***Notes : ** Avant tout, je tiens à dire que mon but avec ce projet est de reconstruire le jeu. En effet, je trouve les types de jeu **Bubble Puzzle** un peu ennuyant et sans intérêt. Bien que je comprends son utilité à bien transmettre des notions de bases pour la conception de jeu dans **Unity**, je désire avant tout à **recréer** le jeu de façon expérimentale.*

# À la recherce de puzzle

Pour ce prototype, je voulais me concentrer sur comment j'allais transformer un bubble puzzle en quelque chose qui fonctionnerais bien sur une interface console. J'ai fait une multitude d'essais avant d'arriver à une peut-être solution. 

À ce stade-ci, il est évident pour moi que je n'utiliserais pas la méthode traditionnelle des bubble puzzle (un canon, des bulles de couleur, etc.) Je désirais avoir quelque chose d'unique et qui serait conçu spécialement pour mon jeu. 

En écrivant ces lignes, je me rends compte de la charge de travaille qui risque de m'attendre. Je panique un peu, mais je crois que cela vaudra le coup, pour la qualité du jeu ainsi que pour mon apprentissage personnel. 

Suite à des discussions avec mes collègues de classe, j'ai décidé d'étudier une mécanique de clé. Le jeu disposerait d'une série de puzzle (peut-être trois pour respecter le mandat initial), dans lesquels le joueur doit résoudre une situation pour déverrouiller le niveau suivant. Cela sonne très abstrait et évident à la fois. En fait, je me concentre principalement sur la situation qui sera présentée au joueur. Je veux qu'il est à joindre des objets ensemble afin de *déverrouiller* une prochaine séquence. Cela irait bien avec mon thème*hacker* que j'essais d'avoir pour le jeu. Chque puzzle serait une étape à franchir pour accéder à de l'information plus sécurisé.

# Des rangées et des colonnes

Alors voici ma nouvelle formule. Des rangées et des colonnes sont présentés à l'écran. Sur chacune des *rails*, une sphère rouge défile d'une extrémité en direction de l'autre. C'est au joueur de choisir une rangée/colonne et de tirer un cube afin que ce dernier rentre en collision avec la sphère. Au moment de l'impact, la sphère est stoppé, la *rail* complétée. Une fois toute les rails complétés, le puzzle est dévérouiler et le jeu continue au prochain niveau. 

