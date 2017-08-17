####[Voir L’API IcoMoon ](https://icomoon.io/app/#/select)

## 1 - Créer le document SVG avec illustrator CC 

**(si vous avez déjà une icône svg, passez directement à l'étape 2)**

[Paramètres lors de la création de l’icône (via illustrator ou autre)](https://icomoon.io/#docs/importing)

* Le dessin doit se situer centré dans un plan de travail carré, idéalement de 500px x 500px ou plus.
* Si cette icône viens s’ajouter à une collection déjà existante, utiliser de préférence le même plan de travail.
* Sélectionner tout le dessin - il doit être intégralement sélectionné tout au long des étapes.
* Aller dans Objet > Décomposer
* Avec le Pathfinder cliquer sur "fusionner" (palette d’outils).
* Objet > Tracé transparent > Créer
* Et finalement appliquer une couleur de fond noire au dessin (et pas de contours)
* Enregistrer-sous au format svg, choisir svg 1.1

## 2 - Mise à jour de la font d’icônes via IcoMoon
**Si vous utilisez le site pour la 1ère fois :**

* Assurez vous d'avoir la dernière version à jour du project [generic-icons﻿](https://github.com/entcore/generic-icons) (branche master), le cloner si besoin.
* Se rendre sur le site de l'appli [Icomoon.io](https://icomoon.io/app).
* Cliquer dans le menu en haut à gauche et se rendre dans la rubrique “Manage Projects”.
* Cliquer sur “Import Project” et sélectionner le fichier “selection.json” qui se trouve dans le projet  [generic-icons﻿](https://github.com/entcore/generic-icons). 
* Le Projet est désormais à jour et affiche les sets enregistrés ainsi que les icônes sélectionnées. 

## 3 - Importer une icône SVG  

* S’assurer que la version la plus récente est chargée en uploadant systématiquement le fichier “selection.json”.
* Cliquer sur l'icône de menu à droite du set dans lequel on souhaite ajouter l'icône.
* Cliquer sur “Import to set”.
* Choisir la ou les icônes à uploader.
* Dans le Menu bandeau au bas de l’écran cliquer sur l’onglet “Generate font”.
* Dans ce même onglet, cliquer maintenant sur “Download”.
* Une fois le dossier téléchargé, le dézipper, et écraser le contenu du projet generic-icons initial avec celui-ci




## 4 - Integration au Springboard

Integrer la ou les nouvelles icônes dans le fichier scss approprié:

thème parent > css > icons > choisir le fichier approprié 
(en fonction du type de contenu picto, apps ou connecteur par exemple)

"@include fonticon" est le mixin utilisé pour attribuer la police ainsi que d'autres styles invariables.

Ce mixin est par défaut attribué à tous les tags "i".

La pseudoclasse "::before" permet l'insertion de l'icône dans le dom via la propriété "content".

Pour identifier le code hexa correspondant à une icône, deux possibilités:
* Ouvrir le fichier "demo.html" du dossier de la font.
* Via l'onglet "generate font" de L'API IcoMoon (champ de recherche disponible)

La couleur de l'icône est à attribuer selon le contexte: 

Si le contexte ne fourni pas d'indication, on est libre de choisir une des couleurs de la charte graphique (à consulter dans le fichier _variables.scss) et de préférence une qui soit différente de "@accent" ou celle des :hover par défaut. 

```css
ma_balise.ma_classe::before{ 
    content: "/code_hex_icone";
    propriété: valeur; (ex: color, vertical-align, font-size...)
}
```
## Cas particulier - Création d'un connecteur

* Se connecter dans la console d'admin 
* > Registre d'applications > Paramétrage des applications > Créer une application
* C'est dans le champs icône que l'on va définir la classe qui sera générée dans le html pour la balise <i>.
* La convention serait d'écrire le nom de l'appli en minuscules, les espaces remplacés par underscore, et sans article ni chiffre. exemple:

Nom : L'appli de mémé

Icône : appli_meme

## 5 - Faire une pull-request pour demander la mise à jour de la font.
