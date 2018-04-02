# **Stage** 
Permet de définir la taille et le titre de la fenêtre. Il est l'équivalent à la **Frame** avec `Swing` et `Awt`

# **Scene**
C'est la Scene qui contient les différents éléments comme des Boutons, zones de texte etc... On notera qu'une Scene ne peut pas contenir d'ImageView.  

# **Méthode start**
La méthode start est invoqué après que l'application Java soit lancé. Le rôle de cette méthode est de **placer** les éléments de l'interface utilisateur puis **d'afficher** la `Scene` dans le `Stage`.

# **Méthode main**
Cette méthode n'est pas obligatoire dans le cas où le programme est lancé depuis une ligne de commande.

# **FXML**
Le langage FXML est le nouveau langage basé sur XML utilisé par JavaFX pour permettre de découpler le design des interfaces graphiques du code qui les manipule et les contrôle.

# **Scene Builder**
Il s'agit d'une application que l'on peut ajouter à notre IDE qui nous permet de concevoir l'interface de l'application le tout en suivant le modèle **MVC**.

Ajouter Scene Builder à Eclipse :
- https://www.youtube.com/watch?v=2j-e1CHsqsE 

Liens utiles pour débuter : 
- http://code.makery.ch/library/javafx-8-tutorial/fr/part1/
- https://o7planning.org/fr/10623/tutoriel-javafx-pour-les-debutants#a2746282

# **Constructeur Initialize**
Utilisé quand on veut interagir avec les éléments injectés dans le FXML. La méthode `initialize()` qui sera invoquée au chargement du FXML après l'injection des ressources du FXML dans le contrôleur. 