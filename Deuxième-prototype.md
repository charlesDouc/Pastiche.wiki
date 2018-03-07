***Notes : ** Avant tout, je tiens à dire que mon but avec ce projet est de reconstruire le jeu. En effet, je trouve les types de jeu **Bubble Puzzle** un peu ennuyant et sans intérêt. Bien que je comprends son utilité à bien transmettre des notions de bases pour la conception de jeu dans **Unity**, je désire avant tout à **recréer** le jeu de façon expérimentale.*

# Nouveau départ

![](https://github.com/charlesDouc/Pastiche/blob/master/Screenshots/conceptArt.png)

Comme mentionné jusqu’à présent, je dois repartir à zéro pour la création de mon jeu. Je me suis tout d’abord lancé dans la création d’un concept art pour arranger un peu mes idées et avoir un aperçu sur le visuel que mon jeu aura. Je tenais à garder l’espace pour la console traditionnelle, au bas de l’interface. La vignette où l’on peut voir l’action du jeu se dérouler sera au centre, mais ne s’étirera pas en plein écran. Elle restera restreinte et centrée. Toutefois, son contenu ne sera pas des sprites en deux dimensions. En effet, tout à l’intérieur sera en *old school 3D* (animations saccadées et couleurs brûlées).

Avant de commencer la création de mon projet dans Unity, je trouvais qu’il me fallait plus d’organisation dans ma structure de programmation. En effet, l’ajout de plusieurs objets qui communiquent entre eux peut mener à un chaos si le tout n’est pas bien organisé. C’est pourquoi ma première étape dans le développement fut de concevoir un diagramme UML, afin de mieux visualiser à quoi ressemblerait la structure de mon jeu. Bien que je m’attends que la programmation finale sera beaucoup plus complexe qu’affiché sur cette image, je crois que le UML est toujours la bienvenue avant de se lancer dans la production d’un projet. 

![](https://github.com/charlesDouc/Pastiche/blob/master/Screenshots/uml_diagram.png)

# Développement

Suite à la création de mon UML et d’un Concept Art, me voilà enfin prêt à me lancer dans Unity et commencer la construction de mon jeu. Je sais qu’une bonne partie de mon projet utilisera un canevas, objets de gestion d’UI dont je ne suis pas super familier avec. En même temps, le but de ce projet est d’approfondir ses connaissances du logiciel.

#### La console

L’élément le plus important de mon jeu est la console. Il était évident que ce serait mon point de départ. Cela m’a pris du temps avant de choisir quel type de console allait être représenté dans mon jeu. Après avoir fait plusieurs recherches et scruter l’asset store de Unity, j’ai finalement trouvé un [tutoriel](https://www.packtpub.com/books/content/making-game-console-unity-part-1) qui explique en détail l’intégration d’une fausse console dans le jeu qui emploie l’utilisation d’un canevas. Bien que le script attribué à la console semble compliqué à première vue, il est pourtant simple d’intégrer ces propres lignes afin d’adapter la console à mon jeu. 

En effet, il suffit de rajouter des fonctions et de déterminer un nom pour celles-ci. L’utilisateur doit par la suite entrer des noms dans la console afin de déclencher la fonction à l’intérieur de la console. Ces méthodes peuvent aussi faire appel à d’autres éléments du jeu en utilisant les **tags** des objets (puisque l’objet console, ne fait pas parti de ceux inclus dans la scène, la console existe dans l’éditeur de Unity par défaut). Il va de même pour les fonctions publiques de la console qui peuvent se faire activer par des scripts extérieurs. 

Le tutoriel inclut aussi une fonction help, qui fait défiler à l’écran toutes les fonctions disponible pour l’utilisateur, accompagnée d’un petit texte descriptif. Il est aussi facile d’intégrer des fonctions qui «parlent» dans la console lorsqu’elles sont interpelées. Utile pour intégrer un tutoriel ou toute autre direction que je voudrais donner au joueur.

Au début, je pensais que le canon contrôlé par le joueur aurait des commandes pour changer d’angles (-30, -15, 0, 15, 30, etc.) Toutefois, je crois pouvoir trouver une mécanique de jeu plus solide si je crée des rangées prédéfinies sur lesquels le joueur peut enligner son canon. Une fois la rangée sélectionner, le joueur pour tirer un projectile qui restera sur cette dernière. 

```csharp
// Change the current target row of the cannon ------------------------- 
void rOne (string[] args) {
	// Set the cannon to row 1
	GameObject m_cannon = GameObject.FindGameObjectWithTag("Cannon");
	cannonController cannonScript = m_cannon.GetComponent<cannonController>();
	// Function in the cannon that change the current row
	cannonScript.changeAngle(1);
	// Feedback in the console
	appendLogLine ("New cannon position : Set to row number 1");
}
```

#### Le canevas

Tout d’abord, la console, qui est en fait un bloc de texte appliquer dans un canevas, était appliquée sur les proportions de l’écran de l’utilisateur. Puisque je veux plus de flexibilité pour mon canevas, j’ai vite décidé de changer l’environnement pour qu’il réside dans l’espace du 3D du jeu. Ainsi, je peux facilement contrôler la grosseur de la vignette qui se trouve au-dessus de la console (sous forme rectangulaire). Les objets 3D peuvent alors se trouver plus en profondeur pour être afficher correctement dans la console. Aussi, je minimalise de la sorte les problèmes d’affichage sur différent moniteur (un 1920x1080 vs 2880x1800).

De plus, j’imaginais que plus le joueur avance dans les niveaux, plus l’interface 2D se détériore et laisse la place à une interface complètement 3D. Les bordures noires de chaque côté de la console sont désormais faciles à contrôler et peuvent être repoussées directement à partir d’une fonction externe. La caméra a aussi été modifiée afin de permettre l’affichage d’objets plus éloigné en profondeur. Par défaut, je n’aurais pas pu mettre plusieurs objets à différentes positions sur l’axe **Z**. 

![](https://github.com/charlesDouc/Pastiche/blob/master/Screenshots/screenView_secondPrototype.png)

# Le second prototype

Pour le moment, puisque je me suis concentré davantage sur la programmation et la technique de mon jeu, l’aspect visuel n’a pas été vraiment pousser. Mis à part quelques animations d’objets afin de représenter un aspect saccadé de mes objets 3D, rien n’a été mis au point pour répondre visuellement aux commandes de la console. Après quelques essais, j’ai décidé de rendre saccadé les mouvements des objets, le tout, par intégrer les update dans une coroutine. Ainsi, les objets sont mis à jour à chaque 0.X secondes, donnant de la sorte un effet de perte de fluidité. La fonction coroutine est démarrée depuis le Start et comporte des variables publiques, afin de modifier la valeur de retour tout au long du jeu. Par exemple, si vers la fin, lorsque le jeu se déroule presque juste dans un environnement 3D, je peux accélérer la fluidité pour démontrer encore plus une évolution du jeu.

```csharp
private IEnumerator rotate () {
	// Create a float variable that make the object rotate on an axis
	float step = m_rotationSpeed * Time.deltaTime;

	// Don't rotate the object fluidly. Refresh it after some time
	while (true) {
		gameObject.transform.Rotate (0, 0, step);
		// Return the value depending on a time lapse
		yield return new WaitForSeconds (m_refreshRotate);
	}
}
```

L’état du jeu n’est pas encore où j’aurais voulu qu’il soit rendu. Je crois être en retard sur l’horaire que je me suis fait, mais je persévère à trouver une mécanique qui reste intéressante et qui intriguera mon joueur. Comme dit précédemment, le Bubble Puzzle m’ennuie terriblement et je cherche sans relâche à le réinventer à l’aide de façon expérimentale. Je me rapproche de plus en plus du but et je crois déjà avoir un bon contraste entre ma console et l’espace 3D comme interface pour le joueur.

Plus je vois mon jeu évoluer, plus je crois que cela deviendra un jeu exigeant pour le joueur en termes de rapidité. Toutefois, je garde en tête que cela ne devrait pas se transformer en une version intense de tap-touche (ce logiciel qui a hanté mon enfance au primaire).

Pour le moment c’est tout ce que j’ai à discuter. Je publierais probablement une autre entrée entre ce prototype et le troisième afin de partager des nouveaux point cruciaux pour la mécanique et les casse-têtes de mon jeu. Je crois finalement que j’ai choisi une voie ambitieuse qui a de la misère à se situer dans le calendrier du cours. Je continue malgré tout à croire qu’il est totalement possible de remettre un produit final dans les délais demandés et que je pourrai retirer un maximum de nouvelles connaissances et d’expériences de ce projet. 