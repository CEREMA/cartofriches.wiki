# Données
Les données, à savoir celles relatives aux sites, sont présentes dans le dossier [`data`](https://github.com/CEREMA/cartofriches/blob/v1/shinyapp/data).

Les données sont au format `rds` qui est un format R spécifique. Ce dernier est différent du format `.rda` en cela qu'un `rds` ne stocke qu'un objet.

Les friches en ponctuel (centroïdes des Unités Foncières) sont dans le fichier `f.xy.rds`

Les friches en unités foncières sont dans `f.tup.rds`

Pour lire un fichier rds dans R, il faut utiliser cette fonction :

```r
f.xy <- readRDS("data/friches/f.xy.rds")
```

La fonction `load_data()` du script [load_data.R](https://github.com/CEREMA/cartofriches/blob/v1/shinyapp/load_data.R) lit les données pour les rendre accessibles à l'application

Cette fonction est appelée dans `server.R`  ([Voir](https://github.com/CEREMA/cartofriches/blob/v1/shinyapp/server.R#L3))

# Statistiques
Les statistiques régionales et départementales, telles qu'affichées sur Cartofriches au lancement de la carte sont dans le dossier `stats`. 

Les fichiers sont `deps.pts.rds` et `regs.pts.rds`