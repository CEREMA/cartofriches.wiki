# Sections
Des sections matérialisées par des `## #################################` permettent de naviguer aisément dans le code

Les blocs principaux sont écrits comme suit :

	## SECTION PRINCIPALE ###############################

Les blocs secondaires, qui en constituent des sous-parties sont écrits comme suit :

	## > Une sous-partie du bloc principal ####

# `load_data.R`
Voici un exemple dans `load_data` :

![](images/blocs.png)

Dans [`load_data.R`](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/load_data.R), les sections permettent de naviguer au gré des différentes actions lancées au démarrage de l'application : lecture des données, paramètres associés à la carte leaflet,...

![](images/nav2.png)

# `server.R`

Dans [`server.R`](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/server.R), les entités de code sont classées par type. 

![](images/nav.png)

On trouvera, dans cet ordre :

## Section MODULES
La section [MODULES](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/server.R#L6) appelle le module de recherche d'adresse.

Le dossier [modules](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/modules) contient le script [`mod_ban.R`](https://github.com/CEREMA/cartofriches/blob/main/shinyapp/modules/mod_ban.R) de recherche à l'adresse. 

Le module de recherche à l'adresse `mod_ban` vise à permettre l'accès à un site via une adresse, le nom d'une commune, une référence cadastrale.

[Voir ce tutoriel qui explique comment utiliser les modules R-Shiny](https://shiny.rstudio.com/articles/modules.html)

## Section FONCTIONS
Cette section contient :

- la fonction de chargement des données `load_data()`
- les fonctions utilisées au sein de `server.R` (hors celles de helpers.R appelées dans global.R)

## Section VARIABLES
Cette section contient :

- Les **objets** et **variables** utilisés au sein de `server.R` : essentiellement la carte utilisée dans la popup
- Les `reactiveValues` : ce sont les variables réactives qui servent de magasin à certains objets dans l'application, et qui sont mis à jour de façon dynamique. C'est par exemple les sites affichés dans la carte (`rv_data`)

## Section OBSERVE
- Les `observeEvent` et `observe` : ce sont des observateurs d'actions telles que le clic sur un bouton, la sélection d'un filtre, la recherche d'une adresse,...
- Certaines actions peuvent en déclencher, telles que le zoom vers une emprise géographique, l'affichage de sites, ou l'application de filtres.

## Section OUTPUT
- Les **outputs** : ce sont les éléments d'interface (textes, boutons,...) générés de façon dynamique en fonction des actions de l'utilisateur.
- Cela peut être la carte et son contenu, la légende.
