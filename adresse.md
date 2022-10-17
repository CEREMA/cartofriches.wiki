# Recherche d'adresse
Ici, nous expliquons comment une adresse est recherchée dans l'application.

![](images/fonctionnement/adresse.png)

- La recherche d'adresse se fait au travers d'un module appelé `mod_ban` (ban pour BAN ou Base Adresse Nationale dont le service web est exploité) présent dans le script [`modules/mod_ban.R`](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/shinyapp/modules/mod_ban.R)
- L'adresse est saisie dans `input$search` ([Voir](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/modules/mod_ban.R#L41))
- Lorsque cette adresse est validée, les résultats sont recherchés pour celle-ci via un `observeEvent` ([Voir](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/modules/mod_ban.R#L95))
- Avant ça, le format de cette recherche est détecté car une adresse peut être recherchée, mais aussi une commune, un département, une référence cadastrale.
- Pour savoir de si ce qui est recherché est un code INSEE ou une référence cadastrale, on utilise les fonctions `is_insee` ([Voir](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/modules/mod_ban.R#L111)], `is_parcelle` ([Voir](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/modules/mod_ban.R#L118))
- Si ce n'est ni un code INSEE, ni une parcelle, alors on utilise le service BAN au travers de la fonction de la librairie [banR](https://github.com/joelgombin/banR) appelée `geocode` ([Voir](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/modules/mod_ban.R#L126))
- La fonction `get_labels_ban` va récupérer les résultats de `geocode` pour les formater sous la forme d'une liste d'items radio à proposer (liste à puces) ([Voir](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/modules/mod_ban.R#L135))
- Une fonction `find_friches` permet de récupérer le nombre de friches à proximité de l'adresse ([Voir](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/functions.R#L2010)) ou sur la commune recherchée ([Voir](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/functions.R#L2005))
- A ces résultats sont ajoutés, grâce à `get_labels_depReg`, les départements et les régions qui porteraient la même dénomination ([Voir](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/modules/mod_ban.R#L139))
- De même que pour les sites, le nombre de friches est récupéré sur les départements ([Voir](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/functions.R#L1981)) et les régions ([Voir](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/functions.R#L1891))