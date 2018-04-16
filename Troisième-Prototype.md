***Notes :** Avant tout, je tiens à dire que mon but avec ce projet est de reconstruire le jeu. En effet, je trouve les types de jeu **Bubble Puzzle** un peu ennuyant et sans intérêt. Bien que je comprends son utilité à bien transmettre des notions de bases pour la conception de jeu dans **Unity**, je désire avant tout à **recréer** le jeu de façon expérimentale.*

# À la recherce de puzzle

Pour ce prototype, je voulais me concentrer sur le comment j’allais transformer un bubble puzzle en quelque chose qui fonctionnerait bien sur une interface console. J’ai fait une multitude d’essais avant d’arriver à une, peut-être, solution idéale. 

À ce stade-ci, il est évident pour moi que je n’utiliserais pas la méthode traditionnelle des bubble puzzle (un canon, des bulles de couleur, etc.) Je désirais avoir quelque chose d’unique et qui serait conçu spécialement pour mon jeu. 

En écrivant ces lignes, je me rends compte de la charge de travail qui risque de m’attendre. Je panique un peu, mais je crois que cela vaudra le coup, pour la qualité du jeu ainsi que pour mon apprentissage personnel. 

Suite à des discussions avec mes collègues de classe, j’ai décidé d’étudier une mécanique de clé. Le jeu disposerait d’une série de puzzles (peut-être trois pour respecter le mandat initial), dans lesquels le joueur doit résoudre une situation pour déverrouiller le niveau suivant. Cela sonne très abstrait et évident à la fois. En fait, je me concentre principalement sur le problème qui sera présenté au joueur. Je veux qu’il ait à joindre des objets ensemble afin de *déverrouiller* une prochaine séquence. Cela irait bien avec mon thème*hacker* que j’essaie d’avoir pour le jeu. Chaque puzzle serait une étape à franchir pour accéder à de l’information plus sécurisée.

# Des rangées et des colonnes

Alors voici ma nouvelle formule. Des rangées et des colonnes sont présentées à l’écran. Sur chacune des *rails*, une sphère rouge défile d’une extrémité en direction de l’autre. C’est au joueur de choisir une rangée/colonne et de tirer un cube afin que ce dernier rentre en collision avec la sphère. Au moment de l’impact, le globe est stoppée, le *rail* complété. Une fois toutes les voies complétées, le puzzle est déverrouillé et le jeu continue au prochain niveau. 

Les commandes disponibles au joueur ressembleraient à celles-ci:

* **getcolone** 
* **getcoltwo** 
* **getcolthree** 
* **getcolfour**  
* **getcolfive**
* **getrowone** 
* **getrowone** 
* **getrowtwo** 
* **getrowthree**  
* **getrowfour**
* **getrowfive**

Puis, une fois un élément sélectionné, l’utilisateur devra envoyer cette commande :

* **fire**

afin de tirer un projectile sur le rail sélectionné. En d’autres mots, on pourrait dire que la console elle-même devient la représentation du canon dans un bubble puzzle traditionnel.

Afin de mettre de la pression sur le joueur, lorsque les sphères atteignent l’autre extrémité de l’écran, le puzzle est échoué. Game over. Cela interprétera le rôle d’une minuterie, mais de façon plus subtile qu’un réel compte à rebours dans la console.

# Intégration

Cela semble marcher, mais avec son lot de problème. J’ai réussi à faire en sorte qu’un élément descende sur un rail et qu’un autre puisse entrer en collision pure arrêter sa progression. En fait, tout devrait fonctionner comme il le faut. Toutefois, les animations du début et de la fin posent problème.

En effet, lorsqu’un puzzle est lancé, ce dernier devrait avoir une courte animation où il doit s’approcher dans l’interface du joueur. Une fois qu’il est achevé, le puzzle continue son chemin vers l’avant, traversant les bordures de la console. Le problème, aléatoire, est que certains objets n’écoutent pas les transformations et demeure à leur position locale tandis que le reste du puzzle complète son animation. 

À première vue, cela semble être relié à la relation parent/child des objets. Toutefois je ne comprends vraiment pas d’où le problème peut venir. C’est la première fois que j’expérimente ce problème. 

Par contre, mis à part cette erreur gênante, le jeu fonctionne. Certes tous les puzzles ne sont pas tous intégrés, mais j’en ai assez pour faire tester des joueurs et avoir de la rétroaction sur la mécanique du jeu. J’espère aussi avoir des conseils pour régler ce problème parent/child.

# Play-test

Le retour de mes joueurs était plutôt positif. Les commentaires généraux étaient accentués sur le fait que mon jeu comporte une console et que c’est loin de ce qu’on pourrait imaginer d’un bubble puzzle. 

J’ai aussi compris que le problème que des objets parents/child proviennent de l’effet de rotation à retardement, issu de mon deuxième prototype. Les objets child ayant ce script ne semble pas écouter les nouvelles transformations des objets parents et ce, quand ils le veulent (car parfois, tout semble marcher comme il le faut). Bref, je retire cet effet visuel qui devient à présent plus nuisible qu’autre. De plus, j’ai remarqué que mes joueurs pensaient que le jeu avait des problèmes fps dus à cet effet. Ils étaient étonnés de comprendre que c’était planifié. 

Je ne suis pas sûr sur la mécanique encore. Il me faudra peut-être réfléchir un peu plus afin d’en trouver une plus solide. Je trouvais ça dommage de voir les joueurs lancer leur commande, et de devoir attendre que le projectile arrête une sphère. Je veux de quoi de plus nerveux et qui obligera les joueurs à garder leur main sur le clavier.

Je crois avoir fait le tour sur cette version. Il est maintenant temps de se tourner vers la version finale, qui je l’espère, sera étoffé et pourvu de bug et de glitch.




