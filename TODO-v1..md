# **TODO:**

### **BUGS**

* quelques trous dans l'affichage mode galerie.

### **Implémentation**

1. Vue simple / Vue grid / Transition entre les deux (1 sur 3)
2. Objet `ImagePerso `et `Caractéristiques `(utilisation d'un dictionnaire pour les `Caractéristiques` ?)
3. Fonction de recherche : 
     Caractéristiques binaires: 
- `Ensemble` pour les attributs binaires
- UNION & INTERSECTION pour les opérations sur les attributs binaires
Caractéristiques linéaires:
- `Queue à priorité` pour les attributs linéaires
- `Recherche Dichotomique` pour les recherches de type prédicats 
Recherche de présence simple dans le cas d'une recherche multicritères binaire x linéaire 
* bouton ajout / suppression image 
***

### **Wiki**


* Schéma représentatif des vues quand implémentation finie
* Différencier les caractéristiques linéaires et binaires 

***

### **Réfléchir à**

* Commenter gérer l'ajout / suppression d'une image ? -> Tenir une liste de toute les images et à chaque lancement regarder si suppression / ajout ? Utilisation d'un `ensemble` avec l'opérateur de soustraction ? (semble être une bonne idée)
* Présentation du système de recherche ? Tool bar ? Combien ? -> 5 pour binaire + 1 pour linéaire avec choix unique ? Bouton pour lancer la recherche ? 