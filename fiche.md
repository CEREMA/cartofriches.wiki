# Affichage de la fiche d'identité d'un site
Ici, nous expliquons la séquence d'opérations qui se déroule lorsqu'on clique sur un site ou la surface associée.

![](images/fonctionnement/fiche.png)

- Un `observeEvent` sur les marqueurs permet de détecter quand un site a été cliqué (`observeEvent(input$mymap_marker_click)`) ([Voir](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/server.R#L402))
- A savoir qu'un observeEvent existe également lorsqu'on clique sur une surface (`input$mymap_shape_click`) ([Voir](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/server.R#L427))
- Lorsqu'un objet site ou surface est cliqué, la fonction `show_info` est utilisée afin d'afficher les informations du site ([Voir](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/server.R#L431)). La fonction `show_info` prend l'identifiant du site (`id`) ([Voir](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/server.R#L430)) et affiche une boîte modale contenant toutes les informations du site.

> Voir la page [Localisation des champs de la base de données dans l'interface](Champs-dans-l'interface) qui décrit la composition de la fiche d'identité