Les librairies utilisées, particulièrement utiles pour le projet, sont :

- `shiny` pour la création d'interfaces applicatives et dashboards
- `leaflet` pour la cartographie interactive

Accessoirement, les librairies suivantes sont utilisées :

- `banR` pour la recherche d'adresses (service BAN)
- `shinyWidgets` pour ajouter des widgets avancés sur l'interface
- `waiter` pour les écrans d'attente et de chargement des données
- `shinydisconnect` pour gérer l'écran de déconnexion de l'application (qui apparaît après un certain temps d'inaction)

On les charge dans le script [`libraries.R`](https://github.com/CEREMA/cartofriches/blob/v1/shinyapp/libraries.R)

On peut installer les librairies nécessaires via le script [`install-packages.R`](https://github.com/CEREMA/cartofriches/blob/v1/shinyapp/libraries.R)