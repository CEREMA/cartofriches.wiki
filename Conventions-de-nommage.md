Des préfixes permettent d'identifier la nature des éléments de l'interface (listes déroulantes, cases à cocher,...) dans le code.

Élément | Nom | Préfixe | Exemple
| ------ | ------ | ------ | ------ |
Liste déroulante | `selectInput`| `slc_`| `slc_observatoires` (pour aller vers un observatoire ([Voir](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/ui.R#L117)]) |
Bouton d'action | `actionButton`| `btn_`| `btn_gototheadresse` (pour rechercher une friche ([Voir](https://github.com/CEREMA/cartofriches/blob/main/modules/mod_ban.R#L31)]) |
Cases à cocher | `checkboxInput`| `chk_`| `chk_all` (pour afficher ou non tous les sites ([Voir](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/server.R#L485)]) |
Liens d'action | `actionLink`| `lnk_`| `lnk_close` (pour fermer le formulaire ([Voir](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/server.R#L171)]) |
|  UI de sortie (générés par l'application) | `uiOutput` | `ui_` | `ui_legende` (pour afficher la légende qui se met à jour dynamiquement ([Voir](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/server.R#L517)]) |
|Valeurs réactives | `reactive`| `r_` |`r_bbox()` (pour récupérer la boundig box de la carte ([Voir](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/server.R#L20)])|
|Valeurs réactives | `reactiveValues` | `rv_` | `rv_filtres()` (pour récpérer les valeurs de filtres ([Voir](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/server.R#L175)])|
