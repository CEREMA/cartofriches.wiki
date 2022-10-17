# Les données ou la variable Data
La variable `Data` contient, sous forme de liste, l'ensemble des données associées au projet.

La variable `Data` est alimentée au lancement de l'application, au moment de charger les données dans la fonction [`load_data()` de `load_data.R`](https://github.com/CEREMA/cartofriches/blob/v1/shinyapp/load_data.R)

`Data` contient à la fois les sites ponctuels friches (`Data$points`), les surfaces (ou unités foncières) associées (`Data$surfaces`), et les statistiques régionales et départementales (`Data$stats$regs` et `Data$stats$deps`) ([Voir](https://github.com/CEREMA/cartofriches/blob/v1/shinyapp/load_data.R#L23))

Cette variable est utilisée dans `server.R` lorsqu'il s'agit d'afficher les sites, les surfaces associées ([Voir](https://github.com/CEREMA/cartofriches/blob/v1/shinyapp/server.R#L64)), les statistiques régionales ([Voir](https://github.com/CEREMA/cartofriches/blob/v1/shinyapp/server.R#L99)) et départementales ([Voir](https://github.com/CEREMA/cartofriches/blob/v1/shinyapp/server.R#L104))