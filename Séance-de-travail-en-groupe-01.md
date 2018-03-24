# Séance de travail en groupe 01 - 22/03/2018 (14h30/16h30)

## Consigne
* Exploration et affichage interactif d’images stockées localement dans un répertoire.
	1. Navigation manuelle dans les dossiers
		-> Utilisation d'un arbre binaire
	1. Affichage des images en "vignette" pour avoir une vue d'ensemble.
		(Affichage d'une image en JavaFX)?
		Affichage d'images en miniature cliquable -> Met l'image en fullscreen
	1. Récupérer les images depuis un répertoire

* Tri, classement, recherche multicritères des images. (Formulaire de recherche, de sélection, choix de critères, etc.)
	* Tri par:
		* -> Nom
		* -> Couleur
		* -> Résolution
		* -> Type
		* -> Note sur 5 étoiles
		* -> Favoris?
		* -> Mot clef
		* -> Date
		* -> Poids

	* Recherche multicritère 
		ET/OU sur les éléments de tri

	* Modèle de recherche de livre du CDI

* Extraction et/ou association de métadonnées. (Taille, couleur, personnes ou objets, localisation, etc.)
	* Pré remplissage de certaines métadonnées : Résolution, Couleur Prédominante, Date, Poids.
	
## **Question à poser (?) :**
- Quadrillage 
- Différentes facons de display une image (awt : canvas, javafx?)

## **Choses à implémenter :**

1. Arborescence de dossier
1. Affichage en vignette d'un certain nombre d'image
	* Au clic l'image s'ouvre dans sa zone.
1. Afficher une image dans zone et en plein écran
1. Défiler les images avec les touches directionnelles gauche et droite 
1. Barre de recherche façon CDI
1. Récupérer les métadonnées statiques (qui sont propre à l'image mais pas à 
l'utilisateur) comme par exemple résolution, le nom, l'extension, la date ....
1. Algorithme qui récupère la couleur dominante d'une image, qui tourne à gauche et à droite 
1. Récupérer plein d'image
	* Foot
	* Ville
	* Forêt
	* Chat
	* Océan
	* Photo perso
1. Trier une liste d'image en fonction d'un certain critère (résolution, poids, nombre d'étoiles, nom (alphabétiquement), favoris ou non).
Cette liste pourra être modifié au fur et à mesure de l'avancée du projet.
	
	
