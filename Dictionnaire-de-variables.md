# `f.xy.rds` et `f.tup.rds`
Cette page liste les différents champs utilisés dans l'application Cartofriches pour les données friches, soit ceux de la donnée `data/f.xy.rds` et deux de la donnée `data/f.tup.rds`, sachant que les fichiers source `f.xy.rds` et `f.tup.rds` ont la même structure.

# Infos générales

Champ | Description
 -- | --
site_numero | Code su site
activite_libelle | Activité :
activite_code | code d'activité (pas affiché dans le formulaire) 
activite_code |
surf_tup | Surface (de l'unité de propriété) :
loc_adresse  | Adresse
nom_commune  | Commune 
idcom | Code INSEE de la commune
site_nom | Nom du site
url_fiche | URL de la fiche BASOL ou BASIAS
typo_geom | typologie de la géométrie (provenance UF ou observatoire local)
zone_implantation | Zone d'implantation du site (utilisé dans zones_implantation2

# Identifiants parcellaires

Champ | Description | Utilisé dans
 -- | -- | --
idpar_histo | Identifiant parcellaire | Références cadastrales :
idpar_geo | Identifiant parcellaire | Références cadastrales :
idpar_tup | Identifiant parcellaire | Références cadastrales :

`idpar_histo` prend le pas sur `idpar_geo` qui prend le pas sur `idpar_tup`

`ref_cad` est une variable calculée dans l'appli pour avoir les références cadastrales

```
coalesce(f$idpar_histo, f$idpar_geo, f$idpar_tup)
```

# Urbanisme

Champ | Description
 -- | --
zone_cnig| Zone CNIG
libzone | Libellé de la zone
destdomi | Destination dominante
datappro | Document approuvé le :
docurba | Type de document d'urbanisme

# Pollution

Champ | Description
 -- | --
annee_pollution | Année de constation de la pollution : 
risque_pollution | Risques de pollution
pollution | Pollution : 
site_en_securite | Site en sécurité :
comment_depollution | Fiches de dépollution
origine_pollution | Origine de la pollution : 
type_sol | Type de sol

# Bâti

Champ | Description
 -- | --
jdatat | Date de l'acte de mutation
nb_bati | Nombre de bâtiments
jannatmin | Année du local le plus ancien
jannatmax | Année du local le plus récent

# Projet

Champ | Description
 -- | --
projet | Existence d'un projet

# Propriété
Champ | Description | Utilisation dans
 -- | -- | --
proprietaire_nom | Nom de l'ancien propriétaire | Ancien propriétaire :
proprietaire_qualite | Type de l'ancien propriétaire | Ancien propriétaire :
ddenom | Type de propriétaire actuel | Propriétaire actuel :
typprop | Type de propriétaire actuel |

# Source & Producteur 

Champ | Description
 -- | --
source | Génère source_r : Source de la donnée (observatoire, MTES,...)
url_source | URL de la donnée source (du site web de l'observatoire, par ex.)
producteur | 
contact |

# Champs calculés
Si des champs sont natifs, issus soit de BASIAS/BASOL, soit des fichiers fonciers, d'autres sont **calculés** dans l'application Cartofriches. 

| variable| description |
| ------ | ------ |
| long | |
| lat | |
| checked | site qualifié (soit par street view (friches roulette)), soit issu d'un observatoire|
| is_observatoire | dit si le site est issu d'un observatoire ou pas|
| is_aap | La donnée provient de l'AAP |
| is_limesurvey | La donnée provient de LimeSurvey |
| layerId | identifiant utile afin d'identifier une entité dans Leaflet|
| source_r | source harmonisée|
| surface | surface du site calculée via la fonction st_area|
| zones_implantation2 | retraitement du champ zone_implantation|

# Friche ou pas friche

Ces indications proviennent du fichier de votes de friches-wheel

Champ | Description
 -- | --
est_friche | Nb de votes 'Ce site est une friche'
est_pas_friche | Nb de votes 'Ce site n'est pas une friche'
je_sais_pas_friche | Nb de votes 'Je ne parviens pas à déterminer si site est une friche'

# Localisation des champs dans l'interface
[Cette page décrit où se trouve chaque champ dans l'interface](https://gitlab.cerema.fr/mathieu.rajerison/recensement_friches/-/wikis/Champs-dans-l'interface)

> [On trouve également le dictionnaire des variables sur le site data.gouv.fr où sont publiées les données](https://www.data.gouv.fr/fr/datasets/r/70850c6a-eb20-45c3-bb20-c2ee00eb69da)