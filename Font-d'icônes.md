####[Voir L’API Fontello ](https://github.com/fontello/fontello#developers-api)

## Créer le document SVG avec illustrator CC 

[Paramètres lors de la création de l’icône (via illustrator ou autre)](https://github.com/fontello/fontello/wiki/How-to-use-custom-images#importing-svg-images)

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

[Doc pour utiliser le site fontello.com](https://github.com/fontello/fontello/wiki/Help)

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

* Déterminer des Keywords, utiles pour faciliter les recherches

* cliquer sur "Download Webfont"

## Ajouter des icônes svg à une police Fontello existante

Sur Fontello, charger la font existante à laquelle l’on souhaite ajouter de nouveaux caractères :
* Aller sur fontello.com
* S’assurer que la zone "Custom Icons" est vide
* S’assurer qu’aucune icône de la page n’est sélectionnée
* Cliquer sur le bouton d’outil (clé à molette) > Import
* Importer le fichier "config.json" du plus récent répertoire de la police Fontello  > ma_police/ fontello/ config.json

Dans "Custom icons" sont désormais affichés les caractères propres à la font importée.
Ceux sélectionnés sont ceux qui seront disponible via cette font. Il est en effet possible de collecter des caractères personnalisés dans une font, mais de choisir de ne pas les activer.
Des caractères des autres sections de la page peuvent être présélectionnés. Cela signifie qu’ils sont utilisés dans la font personnalisée, bien qu’importés depuis ces autres plateformes. 

Il est donc possible d’ajouter à la font des icônes de ces plateformes en les sélectionnant.
Pour en importer des personnalisées :
* Glisser déposer les fichiers svg dans la fenêtre du site
* Les nouvelles icônes viennent automatiquement s’ajouter à la suite des "Custom icons". Sélectionner celles qui devront être activés.
* Eviter de changer les codes Hex.
* Etre inventif pour éviter les problèmes liés aux doublon de noms (classes).
* cliquer sur "Download Webfont"

## Modification d'une icône

* Il est nécessaire de faire un ajout du nouveau svg
* Noter le code HEX + mot clés et nom de l’icône à remplacer
* Supprimer l'ancienne icône
* Reporter le code HEX  + mot clés et nom de l'ancienne sur la nouvelle icône
* Sélectionner l’icône pour l’intégrer à la police
* cliquer sur "Download Webfont"

## Integration au Springboard

**Attention, pour l'instant les anciens fichiers de font sont conservés dans le dossier font du projet (FontAwsome, Glyphicons-halflings, ancienne Fontello). Les supprimer provoque une erreur javascript. Les fichiers de font pris en compte sont donc actuellement dans le dossier "fontello.3.x.x" Ce dossier devrait être le seul à terme, et impérativement porter le numero de version de font utilisée.
Pour des raisons évidentes de maintenance, il est aussi indispensable que ce dossier contienne le fichier .json à jour afin de produire correctement les versions suivantes**

* Dans le springboard du projet aller dans >assets >themes >leo >"font.numero.de.version"
Remplacer les anciens fichiers de police par les nouveaux, en leur laissant de préférence le même nom. 
Remplacer le fichier .json par le nouveau.
Mettre à jour le numero de version de font sur le dossier.
Mettre à jour le fichier icons.less :
* Garder  `font-family: 'fontello'`
* Si nécessaire, localiser dans le html où créer la/les balise(s) correspondant aux nouvelles icônes
* Dans le fichier icons.less mettre à jour le numero de version de la font. Celui-ci doit correspondre au nouveau numero de version reporté sur le dossier:

```css 
@font-face{
   font-family: "fontello";
   src: url("../font/fontello.numero.de.version/fontello.woff");
}
```


.fonticon est le mixin utilisé pour attribuer la police ainsi que d'autres styles invariables.
la pseudoclasse ::before permet l'insertion de l'icône dans le dom via la propriété "content".
Pour la valeur de "content", ne pas oublier l'antislash avant le code hexa pour que celui ci soit interprété.
La couleur de l'icône est à attribuer selon le contexte: 
Si elles sont toutes de la même couleur, on suit le principe.
Si le contexte ne fourni pas d'indication, on est libre de choisir une des couleurs de la charte graphique (à consulter dans default/theme.less) et de préférence différente de celle correspondant à "@accent". 

```css
ma_balise.ma_classe{ 
    .fonticon; 
} 

ma_balise.ma_classe::before{ 
    content: "/code_hex_icone";
    propriété: valeur; (ex: color, vertical-align, font-size...)
}
```
## Création d'un connecteur

* Se connecter dans la console d'admin 
* > Registre d'applications > Paramétrage des applications > Créer une application
* C'est dans le champs icône que l'on va définir la classe qui sera générée dans le html pour la balise <i>.
* La convention serait d'écrire le nom de l'appli en minuscules, les espaces remplacés par underscore, et sans article ni chiffre. exemple:

Nom : L'appli de mémé

Icône : appli_meme

## Compiler ses fichier .less en .css

Pour appliquer ses modifications au projet, faire impérativement une pull request afin que les modifications soient soumises à validation avant intégration.