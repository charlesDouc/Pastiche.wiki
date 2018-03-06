***Notes :** Avant tout, je tiens à dire que mon but avec ce projet est de reconstruire le jeu. En effet, je trouve les types de jeu **Bubble Puzzle** un peu ennuyant et sans intérêt. Bien que je comprends son utilité à bien transmettre des notions de bases pour la conception de jeu dans **Unity**, je désire avant tout à **recréer** le jeu de façon expérimentale. Cette nouvelle notion de direction du projet m’est venue après avoir sorti ces idées.*

# Idées

Bien que le projet jusqu’à maintenant a été développé dans un environnement 3D, si le jeu n’a pas de nécessité à rester en 3D, je transcrirai le tout dans un nouveau dossier **Unity 2D**.

#### Orbite

Dans ce concept, les boules ne s’accumulent pas sur un mur horizontal au-dessus du canon. À la place, elles s’empilent sur une sphère (une planète). Cela fonctionne de la manière suivante. Lorsque le canon tire une nouvelle boule, celle-ci tourne en orbite autour de la sphère avant de s’y échouer. Si deux boules se touchent en plein vol, ces dernières continuent leur chemin tout en restant collées. Ce concept demeurera difficile pour le joueur à réaliser un bon score, mais je suis sûr qu’on peut rendre le tout jouable. La complexité des niveaux pourra comprendre plusieurs planètes qui attirent les boules sur des orbites uniques.

#### Sur rail

Une version plus dynamique qui exploiterait la 3D en profondeur. Le concept serait le même que les jeux (ou phases) d’arcade où le joueur se déplace automatiquement de zone en zone pour viser des hordes d’ennemis (voire un **[exemple](https://www.youtube.com/watch?v=I7QapIo6IR0)**). Ce type de jeu est nerveux, bien souvent laid et fait pour de courtes séances de jeu. Je crois qu’il pourrait être intéressant de mélanger un bubble puzzle avec une caméra sur rail qui se déplace toute seule dans un environnement 3D. J’imagine des décors géométriques simples dans lesquels des agencements de boules y sont déjà présents. Le joueur devra essayer d’envoyer ses globes de couleur pour faire disparaître les agencements et ainsi augmenter son score. Dans certains niveaux, des boules pourraient être projetées sur le joueur et c’est à lui de les stopper en envoyant des boules de couleurs identiques sur celles-ci. L’esthétique du UI pourrait être exagérée pour ainsi garder un peu la référence des jeux d’arcades (dans les menus, les points obtenus, etc.).

#### Obstacles

Je vois cette idée plus réalisable dans un environnement 2D. Le jeu aurait la même allure qu’un bubble puzzle traditionnel, toutefois, cela serait un mélanger en même temps du jeu *Brick*. Cela dit, en même temps que les boules de couleurs s’accumulent sur le mur du haut, des plateformes passent entre ce mur et le canon du joueur. Si une boule touche une plateforme, cette dernière y restera collée et sortira de l’écran avec la plateforme. On pourrait imaginer une mécanique de jeu semblable a **[Color Switch](https://www.youtube.com/watch?v=Q0hMINEUlG8)**, où certaine plateforme de couleur peuvent laisser passer/ignore le passage de boules aux couleurs identiques. La difficulté augmenterait en fonction du nombre et du mouvement des plateformes.

#### Sphère

Dans cette version, le canon tourne autour d’une sphère centrale. Les boules s’y accumulent comme dans le jeu traditionnel. Lorsque le temps touche à sa fin, la sphère centrale explose et l’on se dirige de l’avant dans l’espace jusqu’au prochain niveau. Ces prochaines épreuves peuvent se différencier  par une sphère qui bouge et qui ne reste pas fixe au centre de l’écran ou par l’utilisation de plusieurs sphères opérant des séquences de mouvements variés. 

#### La forge

Ce concept met de l’avant la rapidité et les réflexes du joueur. Le canon se trouve ici à gauche de l’écran et avance vers la droite. Un mur de balles bloque le passage et c’est au joueur de libérer le chemin avant que le canon fonce dans l’impasse. Le contexte serait dans une mine ou le canon est en fait l’embout d’une forge géante. Après trois niveaux qui s’accélèrent à chaque checkpoint, la forge aboutit dans une salle remplie de pierres précieuses. Il serait intéressant d’avoir en plus des effets sonores et une bande-son qui renforcerait l’ambiance stressante et le rythme du jeu. 
 
# Meh...

Alors voilà. Après avoir entamé mes esquisses sur ces idées afin de décider laquelle sera la plus attirante ou la plus amusante, je me suis vite rendu compte qu’aucune d’entre elles ne m’attire réellement. À cet instant, j’ai pris la décision de larguer toutes mes planches réalisées jusqu’à présent et de revenir sur ma conceptualisation. En effet, le grand problème avec mes propositions était qu’elles ne se différenciaient pas vraiment d’un jeu traditionnel de **Bubble Puzzle**. Bien que je comprends l’utilité d’apprendre les notions de base de Unity grâce à son gameplay simpliste, je ne suis pas intéressé à cloner ce type de jeu comme cela a été fait des centaines de fois sur le marché. 

Je suis conscient des contraintes du projet, mais je tiens tout de même à expérimenter sur les mécaniques du jeu afin d’offrir un **Bubble Puzzle** unique. Cela aura sans nul doute comme conséquence de devoir recommencer le jeu du début (de ne pas utiliser le travail fait en classe jusqu’à présent). Toutefois, j’ai confiance en mes habiletés dans Unity. De recommencer du début n’est pas un problème.

# Nouvelle proposition

Pour ce projet, je veux bâtir un jeu différent de ce que j’ai l’habitude de créer. Aussi, j’ai toujours trouvé étrange que le jeu développé en classe réside dans un environnement 3D. Cela dit, le **Bubble Puzzle**, au stade où il est présentement, n’exploite en aucun cas la troisième dimension. Toutefois, bien que ce type de jeu est normalement développé dans un environnement 2D, je crois pouvoir trouver une façon de le démontrer en 3D. 

En ce moment, les contrôles sont très rigides. **Gauche. Droite. Tirer.** De plus, le joueur n’a pas le pouvoir de modifier la puissance de lancer du canon (cela pourrait être résolu avec le temps que la barre espace reste enfoncée). Ce n’est pas nécessairement quelque chose que je veux implémenter, mais je veux réviser les contrôles afin de rendre l’expérience plus unique.

Pour le style, j’aimerais exploiter une esthétique qui m’a toujours attiré, mais que je n’ai jamais eu l’occasion d’appliquer. Un style plus rétro et terminal. Peut-être créer une interface **«cadrée»** comme il était l’habitude dans les plus vieux jeu, où l’écran est divisé en deux; une zone pour les visuels et une autre pour les textes (autrement dit un *SCUMM interface*). Plusieurs jeux utilisaient cette division, comme il en était le cas pour ceux développés par Lucas Arts.

![](https://github.com/charlesDouc/Pastiche/blob/master/Screenshots/ref_1.gif)

*Lucas Arts, The Secret of Monkey Island, 1990*

Par contre, ces jeux utilisant le *SCUMM* demeurent principalement des **Points and Clicks**. L’idée peut sembler intéressante, mais je crois que ce type de jeu n’est pas compatible avec un **Bubble Puzzle**. Cette division de l’écran était toutefois aussi utilisée dans les jeux RPG basés sur les commandes de texte. L’interaction avec l’utilisateur est basée seulement sur le texte. Par contre, il est possible pour le joueur de voir ses actions réalisées sur un visuel.

![](https://github.com/charlesDouc/Pastiche/blob/master/Screenshots/ref_2.png)

*[Terminus](http://web.mit.edu/mprat/Public/web/Terminus/Web/main.html)*

Et c’est à ce moment que les choses deviennent intéressantes. Peut-être que cela paraît absurde, mais je ne connais pas personnellement de **Bubble Puzzle** utilisant une mécanique de jeu centrée sur des lignes de commande. Je vois déjà vos craintes monter en vous en lisant ces dernières lignes, mais je crois qu’il est possible de monter ce type de jeu tout en respectant les contraintes du projet. Je crois que grâce à ce concept, je pourrais me dissocier de l’allure habituelle que prennent les Bubble Puzzle. Essayant en même temps de changer la façon habituelle d’interagir avec ce type de jeu. Je comprends que ce n’est pas un chemin recommandé, mais je tiens à créer quelque chose de plus personnel et qui va à la fois pousser mes connaissances techniques. Cela serait la première fois que j’aurais à jouer avec des *strings* et beaucoup d’éléments UI. 

Ce sera un vrai challenge pour moi. Je dois sûrement avoir *overscope* le projet, mais c’est plus fort que moi. Je tiens à expérimenter, approfondir mes connaissances et proposer quelque chose d’unique. Souhaitez-moi bonne chance! 

Voir le **[premier prototype](https://github.com/charlesDouc/Pastiche/wiki/Premier-prototype)**.
 