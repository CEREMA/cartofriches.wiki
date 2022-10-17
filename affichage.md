# Comment les sites s'affichent sur la carte
Ici, nous expliquons comment les sites sont affichés sur la carte. Un mécanisme permet de n'afficher que les marqueurs présents dans l'emprise de visualisation, ce qui optimise l'affichage.

![](images/fonctionnement/carte.png)

## `r_data` et zoom
- Le niveau de zoom est récupéré sur la carte ([Voir](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/server.R#L94))
- Selon le niveau, soit les cercles statistiques, soit les marqueurs, soit les surfaces (unités foncières) sont affichés ([Voir](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/server.R#L97))
- Par exemple, si niveau de zoom est fort, alors la variable `r_data` s'enrichit des éléments de `r_friches` ([Voir](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/server.R#L110))

> D'ailleurs, voyons ci-dessous à quoi correspond `r_friches` et comment cette variable réagit

## `r_friches`
- La variable `r_friches` contient `Data$points`, c'est-à-dire les sites friches nationaux à afficher. ([Voir](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/server.R#L58))
- Elle réagit en fonction du choix ou non d'afficher tous les sites, qualifiés ou non (`input$chk_all`) ([Voir](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/server.R#L67))
- Elle réagit également en fonction des modalités de filtre choisies (`rv_filtres$value`) ([Voir](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/server.R#L76)). Le filtre permet de sélectionner le type de données à afficher : données d'observatoires, de retours utilisateurs,...

> Comme indiqué plus haut, `r_friches` alimente la variable `r_data` qui comprend les données à afficher sur la carte (Points, Surfaces et Cercles statistiques). 
> 
> `r_friches` et `r_data` sont des variables réactives, c'est-à-dire qu'elles réagissent en fonction d'inputs. En général, il s'agit de choix dans des listes, mais ici, il s'agit du niveau de zoom.

## Bounds
- Une fois que `r_data` a été enrichie avec tous les sites friches, la fonction `get_objects_bounds` permet de récupérer les objets contenus dans la bounding box ([Voir](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/server.R#L113))

## Proxy et carte
- Un `observe` permet de détecter quand le contenu de `r_data` change et accomplit certaines actions quand la valeur de `r_data` change. ([Voir](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/server.R#L347))

> Pour rapel, `r_data` change lorsque son contenu comprend soit des sites, soit des surfaces, soit des cercles statistiques, soit aussi lorsqu'on choisit de n'afficher que certains sites grâce aux filtres.

- Notamment, il active le proxy (la carte) et change son contenu pour l'afficher dessus. Selon le type d'objets, on n'active pas les mêmes fonctions d'affichage carto : marqueurs, surfaces ou cerles ([Voir](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/server.R#356))

## Affichage de marqueurs
Dans le cas où le niveau serait assez fort pour afficher à la fois les marqueurs et les surfaces associées, alors, les marqueurs sélectionnés selon la bbox cartographique, renseignés dans `r_data` sont affichés ([Voir](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/server.R#L384)), de même que les surfaces (ou unités foncières) associées ([Voir](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/server.R#L390)).