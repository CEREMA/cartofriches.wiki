# Scripts
[`ui.R`](https://github.com/CEREMA/cartofriches/blob/v1/shinyapp/ui.R) comprend l'interface utilisateur (User Interface)

[`server.R`](https://github.com/CEREMA/cartofriches/blob/v1/shinyapp/server.R) comprend les interactions interface - fonctions
[`functions.R`](https://github.com/CEREMA/cartofriches/blob/v1/shinyapp/functions.R) comprend les fonctions utilisées

[`global.R`](https://github.com/CEREMA/cartofriches/blob/v1/shinyapp/global.R) comprend le code lancé au lancement. Notamment, `global.R` lance :
	- [`load_data.R`](https://github.com/CEREMA/cartofriches/blob/v1/shinyapp/load_data.R) est appelé par global.R et charge les différentes données
	- [`libraries.R`](https://github.com/CEREMA/cartofriches/blob/v1/shinyapp/libraries.R) comprend les librairies utilisées dans le code

# Dossiers
Le dossier [`www`](https://github.com/CEREMA/cartofriches/tree/main/shinyapp/www) comprend :

- les images (logos, etc...)
- les fichiers markdown utilisés dans l'application (éléments éditoriaux)
- la feuille de style personnalisée de l'appli `custom.css`

Le dossier [`data`](https://github.com/CEREMA/cartofriches/tree/main/shinyapp/data) comprend les données utilisées dans l'appli au format `rds`

> Vous trouverez plus d'information sur les fichiers data [ici](Fichiers-data)