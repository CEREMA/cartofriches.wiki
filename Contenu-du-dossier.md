# `ui.R`
- [`ui.R`](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/ui.R) comprend l'interface utilisateur (User Interface)

# `server.R`
- [`server.R`](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/server.R) comprend les interactions interface - fonctions

# `functions.R`
- [`functions.R`](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/functions.R) comprend les fonctions utilisées

# `global.R`
- [`global.R`](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/global.R) comprend le code lancé au lancement. Notamment, `global.R` lance :
	- [`load_data.R`](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/load_data.R) est appelé par global.R et charge les différentes données
	- [`libraries.R`](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/libraries.R) comprend les librairies utilisées dans le code

# `www`
Le dossier [`www`](https://github.com/CEREMA/cartofriches/tree/main/shinyapp/www) comprend :

- les images (logos, etc...)
- les fichiers markdown utilisés dans l'application (éléments éditoriaux)
- la feuille de style personnalisée de l'appli `custom.css`

# `data`
Le dossier [`data`](https://github.com/CEREMA/cartofriches/tree/main/shinyapp/data) comprend les données utilisées dans l'appli au format `rds`

> Vous trouverez plus d'information sur les fichiers data [ici](Fichiers-data)