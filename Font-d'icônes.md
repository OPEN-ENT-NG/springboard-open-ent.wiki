[L’API Fontello ](https://github.com/fontello/fontello#developers-api)
***
[Doc pour utiliser le site fontello.com](https://github.com/fontello/fontello/wiki/Help)
***
[Paramètres lors de la création de l’icône (via illustrator ou autre)](https://github.com/fontello/fontello/wiki/How-to-use-custom-images#importing-svg-images)
***

## Créer le document SVG avec illustrator CC 

* Le dessin doit se situer centré dans un plan de travail carré, idéalement de 500px x 500px ou plus.
* Si cette icône viens s’ajouter à une collection déjà existante, utiliser de préférence le même plan de travail.
* Sélectionner tout le dessin - il doit être intégralement sélectionné tout au long des étapes.
* Aller dans Objet > Décomposer
* Avec le Pathfinder cliquer sur "fusionner" (palette d’outils).
(ensuite, cela semble inutile mais sinon fontello.com refuse donne un message d’erreur)
* Objet > Tracé transparent > Créer
* Et finalement appliquer une couleur de fond noire au dessin (et pas de contours)
* Enregistrer-sous au format svg, choisir svg 1.1

## Créer une police personnalisée Fontello

* Aller sur fontello.com
* Glisser déposer les fichiers svg dans la fenêtre du site
* Les nouvelles icônes viennent automatiquement s’ajouter dans "Custom icons". Sélectionner celles qui devront être activés.
* Il est possible d’y ajouter aussi des caractères parmi ceux présentés dans les autres sections, ce sont des caractères conçus par d’autres plateformes célèbres. Il suffit pour cela de les sélectionner.
* Dans la catégorie "Custom Icons" les icônes sélectionnées peuvent être éditées en cliquant sur le petit crayon qui apparait au survol, ou en utilisant les onglets.


* **Il est possible de modifier le nom de class css. Attention ! Problème de contournement des doublon (identique au code Hex décrit plus bas). Le nom par defaut est celui du fichier svg. si ce nom est déjà attribué, c'est le nom de l'élément antérieur qui sera modifié d'office. 
Cependant dans notre cas les classes n’ont que peu d’importances, hormis le cas de la création dynamique d’un tableau.**

* **Editer le code HEX (qui à mon sens ne devrait jamais être modifié).
Celui qui est attribué d’office semble bon.
En effet, le système de contournement des doublons est problématique: 
Rien ne me notifie si j’attribue un code Hex existant à une icône.
C’est le code antérieur qui est automatiquement modifié pour éviter le doublon. 
L’ideal serait d’empêcher la validation en notifiant le doublon.**