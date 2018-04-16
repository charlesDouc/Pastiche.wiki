***Notes :** Avant tout, je tiens à dire que mon but avec ce projet est de reconstruire le jeu. En effet, je trouve les types de jeu **Bubble Puzzle** un peu ennuyant et sans intérêt. Bien que je comprends son utilité à bien transmettre des notions de bases pour la conception de jeu dans **Unity**, je désire avant tout à **recréer** le jeu de façon expérimentale.*

# À la recherce de puzzle

Pour ce prototype, je voulais me concentrer sur comment j'allais transformer un bubble puzzle en quelque chose qui fonctionnerais bien sur une interface console. J'ai fait une multitude d'essais avant d'arriver à une peut-être solution. 

À ce stade-ci, il est évident pour moi que je n'utiliserais pas la méthode traditionnelle des bubble puzzle (un canon, des bulles de couleur, etc.) Je désirais avoir quelque chose d'unique et qui serait conçu spécialement pour mon jeu. 

En écrivant ces lignes, je me rends compte de la charge de travaille qui risque de m'attendre. Je panique un peu, mais je crois que cela vaudra le coup, pour la qualité du jeu ainsi que pour mon apprentissage personnel. 

Suite à des discussions avec mes collègues de classe, j'ai décidé d'étudier une mécanique de clé. Le jeu disposerait d'une série de puzzle (peut-être trois pour respecter le mandat initial), dans lesquels le joueur doit résoudre une situation pour déverrouiller le niveau suivant. Cela sonne très abstrait et évident à la fois. En fait, je me concentre principalement sur la situation qui sera présentée au joueur. Je veux qu'il est à joindre des objets ensemble afin de *déverrouiller* une prochaine séquence. Cela irait bien avec mon thème*hacker* que j'essais d'avoir pour le jeu. Chque puzzle serait une étape à franchir pour accéder à de l'information plus sécurisé.

# Des rangées et des colonnes

Alors voici ma nouvelle formule. Des rangées et des colonnes sont présentés à l'écran. Sur chacune des *rails*, une sphère rouge défile d'une extrémité en direction de l'autre. C'est au joueur de choisir une rangée/colonne et de tirer un cube afin que ce dernier rentre en collision avec la sphère. Au moment de l'impact, la sphère est stoppé, la *rail* complétée. Une fois toute les rails complétés, le puzzle est dévérouiler et le jeu continue au prochain niveau. 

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

Puis, une fois un élément sélectionné, l'utilisateur devra envoyer cette commande :

* **fire**

afin de tirer un projectile sur la rail sélectionnée. En d'autres mots, on pourrait dire que la console elle même devient la représentation du canon dans un bubble puzzle traditionnel.

Afin de mettre de la pression sur le joueur, lorsque les sphères atteignent l'autre extrémité de l'écran, le puzzle est échoué. Game over. Cela interprétera le rôle d'un timer, mais de façon plus subtil qu'un réel compte à rebours dans la console.

# Intégration

Cela semble marcher, mais avec son lot de problème. J'ai réussi à faire en sorte qu'un élément descende sur une rail et qu'un autre puisse entrer en collision pur arrêter sa progression. En fait, tout devrait fonctionner comme il le faut. Toutefois, les animation du début et de la fin cause problème.

En effet, lorsqu'un puzzle est lancé, ce dernier devrait avoir une courte animation de s'approcher dans l'interface du joueur. Une fois qu'il est coomplété, le puzzle continue son chemin vers, l'avant, traversant les bordures de la console. Le problème, aléatoire, est que certains ojebjets n'écoutent reste à leur position local tandis que le reste du puzzle complète son animation. 

À première vue, cela semble être relié à la relation parent/child des objets. Toutefois je ne comprends vraiment pas d'où le problème peut venir. C'est la première fois que j'expériment ce problème. 

Par contre, mis à part cette erreur gênante, le jeu fonctionne. Certes tous les puzzles ne sont pas tous intégré, mais j'en ai assez pour faire tester des joueurs et avoir du feedback sur la mécanique du jeu. J'espère aussi avoir des conseils pour régler ce problème parent/child.

# Play-test

Le retour de mes joueurs étaient plustôt positives. Les commentaires généraux était accentué sur le fait que mon jeu comporte une console et que c'est loin de ce qu'on pourrait imaginer d'un bubble puzzle. 

J'ai aussi compris que le problème que des objets parents/child provient de l'effet de rotation à retardement, issu de mon deuxième prototype. Les objets child ayant ce script semble pas écouter les nouvelle transformation des objets parents et ce, quand ils le veulent (car parfois, tout semble marcher comme il le faut). Bref, je retire cet effet visuel qui devient à présent plus nuisible que autre. De plus, j'ai remarqué que mes joueurs pensais que le jeu avait des problème fps dû à cet effet. Ils étaient étonnés de comprendre que c'était planifié. 

Je ne suis pas sûr sur la mécanique encore. Il me faudra peut-être réfléchir un peu plus afin d'en trouver une plus solide. Je trouvais ça dommage de voir les joueurs lancés leur commande, et de devoir attendre que le projectile arrête une sphère. Je veux de quoi de plus nerveux et qui obligera les joueurs à garder leur main sur le clavier.

Je crois avoir fait le tour sur cette version. Il est maintenant temps de se tourner vers la version final, qui je l'espère, sera étoffé et pourvu de bug et de glitch.




