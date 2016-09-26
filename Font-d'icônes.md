####[Voir L’API IcoMoon ](https://icomoon.io/app/#/select)

## Créer le document SVG avec illustrator CC 

[Paramètres lors de la création de l’icône (via illustrator ou autre)](https://icomoon.io/#docs/importing)

* Le dessin doit se situer centré dans un plan de travail carré, idéalement de 500px x 500px ou plus.
* Si cette icône viens s’ajouter à une collection déjà existante, utiliser de préférence le même plan de travail.
* Sélectionner tout le dessin - il doit être intégralement sélectionné tout au long des étapes.
* Aller dans Objet > Décomposer
* Avec le Pathfinder cliquer sur "fusionner" (palette d’outils).
* Objet > Tracé transparent > Créer
* Et finalement appliquer une couleur de fond noire au dessin (et pas de contours)
* Enregistrer-sous au format svg, choisir svg 1.1

## Mise à jour de la font d’icônes via IcoMoon
Si vous utilisez le site pour la 1ère fois 
Se rendre sur le site de l'appli icomoon.io.
Cliquer dans le menu en haut à gauche et se rendre dans la rubrique “Manage Projects”.
Cliquer sur “Import Project” et sélectionner le fichier “selection.json” qui se trouve dans le dossier “font” > “{ma-font}” thème du projet.
Le Projet est désormais à jour et affiche les sets enregistrés ainsi que les icônes sélectionnées. 

## Importer une icône SVG  

S’assurer que la version la plus récente est chargée en uploadant le fichier “selection.json”.
Cliquer sur l'icône de menu à droite du set dans lequel on souhaite ajouter l'icône.
Cliquer sur “Import to set”
Choisir la ou les icônes à uploader
Dans le Menu bandeau au bas de l’écran cliquer sur l’onglet “Generate font”
Dans ce même onglet, cliquer maintenant sur “Download”.
Une fois le dossier téléchargé, mettre à jour l'ensemble du dossier dans le thème




## Integration au Springboard


.fonticon est le mixin utilisé pour attribuer la police ainsi que d'autres styles invariables.
la pseudoclasse ::before permet l'insertion de l'icône dans le dom via la propriété "content".
Pour la valeur de "content", ne pas oublier l'antislash avant le code hexa pour que celui ci soit interprété.
La couleur de l'icône est à attribuer selon le contexte: 
Si elles sont toutes de la même couleur, on suit le principe.
Si le contexte ne fourni pas d'indication, on est libre de choisir une des couleurs de la charte graphique (à consulter dans _variables.scss) et de préférence différente de celle correspondant à "@accent". 

```css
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
