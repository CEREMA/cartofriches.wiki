# Dossier `data`
Les données, à savoir celles relatives aux sites, sont présentes dans le dossier [`data`](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/data).

# Format des données
Les données sont au format `rds` qui est un format R spécifique. Ce dernier est différent du format `.rda` en cela qu'un `rds` ne stocke qu'un objet.

# Données friches en ponctuel
Les friches en ponctuel (centroïdes des Unités Foncières) sont dans le fichier `f.xy.rds`

# Données friches surfaciques
Les friches en unités foncières sont dans `f.tup.rds`

# Statistiques
Les statistiques régionales et départementales, telles qu'affichées sur Cartofriches au lancement de la carte sont dans le dossier `stats`. Les fichiers sont `regs.pts.rds` et `regs.pts.rds`

# Lire les données friches
Pour lire un fichier rds dans R, il faut utiliser cette fonction :

```r
f.xy <- readRDS("data/friches/f.xy-2022-03-22.rds.rds")
```

# `load_data.R`
C'est la fonction `load_data()` du script [load_data.R](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/load_data.R) qui lit les données pour les rendre accessibles à l'application

Cette fonction est appelée dans `server.R` : [ligne de code](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/server.R#L3)