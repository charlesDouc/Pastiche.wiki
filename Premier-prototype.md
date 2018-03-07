***Notes : ** Avant tout, je tiens à dire que mon but avec ce projet est de reconstruire le jeu. En effet, je trouve les types de jeu **Bubble Puzzle** un peu ennuyant et sans intérêt. Bien que je comprends son utilité à bien transmettre des notions de bases pour la conception de jeu dans **Unity**, je désire avant tout à **recréer** le jeu de façon expérimentale.*

# Développement

Puisque j’ai décidé à la dernière minute de changer complètement le concept de mon jeu, je voulais rester réaliste pour mon premier prototype. C’est pourquoi j’ai fait en premiers lieux des tests visuels qui exploitent l’environnement 3D du jeu. Mon but n’était pas de concevoir un prototype jouable, mais bien de trouver des effets esthétiques intéressants qui pourront m’être utiles dans mon jeu final.

J’ai tout d’abord utilisé le prototype conçu en classe comme modèle de base dans cette phase de recherches. Puisque je veux exploiter la troisième dimension, j’ai tout de suite enlevé les murs qui bloquent accès aux projectiles de continuer leur parcours dans le néant. Déjà à cet instant, il était satisfaisant de pouvoir tirer sans contrainte dans l’environnement et de voir la physique simulée s’appliquer sur les objets. Toutefois, ce n’était pas assez.

C’est alors que je me suis mis à dupliquer le modèle sur la même rangée, sans enlever par contre les contrôles de l’utilisateur sur tous les nouveaux canons qui ont été créés. Ainsi, chaque fois que le joueur appuie sur le détonateur, c’est bien une dizaine de projectiles qui sont propulsés simultanément dans les aires et qui sont par la suite gérés par la physique. À ce moment, de drôles d’effets commençaient à se produire. Si l’utilisateur appuyait sans relâche sur la touche _espace_, les balles se suivaient de proche et parfois, rentraient en collisions ensemble, créant par la suite de petits îlots flottants. Le jeu semblait déjà brisé, mais je voulais aller encore plus loin. 

J’ai ensuite procédé à dupliquer cette rangée principale en profondeur. Bien que le jeu employait pleinement l’axe du **X** et **Y**, je trouvais que le troisième axe **Z** n’était pas encore exploité. Cela dit, je trouvais que le jeu était encore trop proche de la deuxième dimension. En dupliquant cette rangée de premier plan sur plusieurs niveaux de profondeurs (jusqu’à ce que la caméra n’enregistre plus d’éléments), je commençais à être satisfait du résultat. En tant que joueur, il est hypnotisant d’avoir autant de contrôle en même temps sur un environnement simulé.

Enfin, j’ai décidé de changer un peu l’esthétique du jeu pour que celui-ci soit plus attrayant et spectaculaire. Me débarrasser du Skybox par défaut de Unity fut ma première étape. Plonger le tout dans la pénombre était déjà plus intéressant. Ensuite j’ai changé tous les matériaux utilisés afin de leur donner une texture émissive. Les balles de couleurs sont désormais dotées de couleurs éclatantes. Un effet **Post Process** a aussi été appliqué à la caméra afin de donner une allure plus luisante aux éléments du jeu.

# Le prototype

![](https://github.com/charlesDouc/Pastiche/blob/master/Screenshots/firstPrototype_one.png)
![](https://github.com/charlesDouc/Pastiche/blob/master/Screenshots/firstPrototype_two.png)   

J’ai fait deux scènes différentes pour le prototype. Une avec et sans plateforme. Dans la première, je trouvais intéressante l’idée d’avoir plusieurs plateformes en profondeur créant des obstacles pour les projectiles du même niveau. Toutefois, je voulais aussi une version où les objets auraient plus de liberté. C’est à ce que sert la deuxième scène. Celle-ci illustre clairement les îlots créés par les balles qui se suivent de trop prêts ou qui rentrent tout simplement en collision dans les airs. Il est à noter que dans les deux versions, j’ai supprimé le *plancher* afin que les balles puissent continuer leur parcours dans le néant. Pour des questions de performance, toutes les balles sont dotées d’une fonction d’auto-destruction lorsqu’elle passe une certaine valeur de **-Y** (hors de l’écran). Toutefois, cela n’empêchera pas le programme de ralentir si l’utilisateur tire trop de projectiles à la fois (et je ne voulais pas mettre une restriction sur le sujet).

# Prochaine étape

C’était bien amusant, mais maintenant il est temps de se mettre au travail. Je compte définitivement garder l’aspect de profondeur de ce premier prototype pour mon jeu final. Ma prochaine étape sera de vraiment mettre l’emphase sur une nouvelle façon de jouer à un Bubble Puzzle. C’est un genre connu depuis bien longtemps et qui est encore très présent dans les applications mobiles. Je n’envisage pas la tâche facile.

Par ailleurs, c’était la première et la dernière fois que j’utilisais le prototype conçu en classe. Pour des raisons mécaniques et esthétiques, il sera plus facile et logique de recommencer le prototype du début. J’ai bien hâte de me lancer dans l’inconnu et d’expérimenter de nouvelles choses. 

Enfin, ce premier prototype n’aura pas d’impact direct avec le contenu final de mon projet. Il aura toutefois aidé à comprendre ce que pourrait avoir l’air un Bubble Puzzle qui exploite à 100% un environnement 3D. J’espère que ma version finale ne sera pas aussi chaotique que les deux scènes présentées ici. Je crois qu’un juste équilibre est possible et peut rester tout aussi spectaculaire, intéressant et utile (pas juste un élément esthétique). 

Sur ce, cela fait le tour de mon premier prototype.
Voir le **[deuxième prototype](https://github.com/charlesDouc/Pastiche/wiki/Deuxième-prototype)**. 