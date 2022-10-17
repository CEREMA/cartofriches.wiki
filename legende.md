# Comment la légende est mise à jour
Ici, nous expliquons comment la légende est mise à jour dans l'application.

![](images/fonctionnement/legende.png)

- La légende est matérialisée par un `uiOutput` appelé `ui_legende` ([Voir](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/server.R#L520))
- Cette légende réagit en fonction de la bounding box (`input$mymap_bounds`) ([Voir](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/server.R#L535)) et des paramètres de sélection des sites, qualifiés ou non (`input$chk_all`) ([Voir](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/server.R#L529)) pour y afficher le décompte des objets
- Les sites sont filtrés selon la bounding box grâce à la fonction `get_objects_bounds` ([Voir](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/server.R#L535))
- Ensuite, la fonction `get_n_friches` calcule le nombre de sites par catégorie : données nationales, d'observatoires locaux, issues de retours utilisateurs,... ([Voir](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/server.R#L536))