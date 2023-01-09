Cette page liste les différents champs utilisés dans l'application Cartofriches pour les données friches.

# Infos générales

Champ | Description
 -- | --
site_numero | Code du site
site_nom | Nom du site
site_type | Type de site
site_adresse  | Adresse du site
comm_nom  | Nom de la commune d'implantation du site
comm_insee | Code INSEE de la commune d'implantation du site
dep | Code INSEE du département
site_identif_date | Date d'identification du site
site_actu_date | Date de dernière actualisation des informations sur le site
site_occupation | Description de l'occupation du site
site_url | URL du site, ou de la fiche BASOL ou BASIAS
site_url_ademe | URL de la fiche lorsque le site a fait l'objet d'une intervention de l'ADEME
site_securite | Description du (des) type(s) de sécurisation
site_statut | Statut du site au regard de son état de friche et d'un éventuel projet de reconversion
site_numero_basias | Numéro BASIAS du site, le cas échéant
site_numero_basol | Numéro BASOL du site, le cas échéant
activite_libelle | Libellés des anciennes activité du site
activite_code | Codes des anciennes activité du site, suivant la nomenclature d'activités française
activite_fin_annee | Année de fin d'activité
unite_fonciere_surface | Surface (de l'unité de propriété)
site__surface | Surface du site calculée à partir de sa géométrie

# Identifiants parcellaires

Champ | Description
 -- | --
l_idpar | Identifiant parcellaire
l_idtup | Identifiant parcellaire des tup

# Urbanisme

Champ | Description
 -- | --
urba_doc_type | Type de document d'urbanisme
urba_zone_type| Type de zone d'urbanisme
urba_zone_lib | Libellé de la zone
urba_zone_formdomi | Forme dominante de la zone d'urbanisme
urba_zone_formdomi_txt | Forme dominante de la zone d'urbanisme en format texte
urba_datappro | Date d'approbation du document d'urbanisme
desserte_distance_route | Distance d'accès aux réseaux routier
desserte_distance_ferroviaire | Distance d'accès aux réseaux ferroviaire
desserte_distance_fluvial | Distance d'accès aux réseaux fluvial
desserte_distance_maritime | Distance d'accès aux réseaux maritime
desserte_commentaire | Appréciation textuelle au sujet de la desserte du site ou, au contraire de son niveau d'enclavement

# Pollution

Champ | Description
 -- | --
sol_pollution_annee | Année de constation de la pollution dans BASOL
sol_pollution_existe | Existence de pollution du sol
sol_pollution_origine | Origine de la pollution du sol
sol_pollution_commentaire | Commentaire décrivant la pollution, le cas échéant
sol_depollution_fiche | Lien vers la fiche de dépollution si elle est présente dans BASOL

# Bâti

Champ | Description
 -- | --
bati_type | Type de bâtiments présents dans le périmètre de la friche
bati_nombre | Nombre de bâtiments présents dans le périmètre de la friche
bati_surface | Surface de plancher totale des bâtiments (m²)
date_mutation | Date de l'acte de mutation
local_ancienne_annee | Année de construction du local le plus ancien
local_recent_annee | Année de construction du local le plus récent
bati_pollution | Pollution connue dans les bâtiments
bati_vacance | Etat de vacance des bâtiments
bati_patrimoine | Présence de bâtiment de valeur patrimoniale
bati_etat | Etat de dégration des bâtiments


# Propriété
Champ | Description
 -- | --
proprio_type | type de propriétaire actuel dans les fichiers fonciers suivant la classification de personne morale niveau 3
l_catpro3txt | type de propriétaire actuel dans les fichiers fonciers suivant la classification de personne morale niveau 3 en format texte
proprio_nom | Nom du propriétaire actuel dans les fichiers fonciers (s'il s'agit d'une personne morale)
proprio_personne | Indique s'il s'agit d'une personne physique ou morale

# Source & Producteur 

Champ | Description
 -- | --
source_nom | Nom de la source ayant permis l’identification du site
source_producteur | Identification du producteur de la donnée
source_url | URL de la source d'information
source_contact | Adresse mail de la structure ayant fourni l'information sur le site


# Champs calculés
Si des champs sont natifs, issus soit de BASIAS/BASOL, soit des fichiers fonciers, d'autres sont **calculés** dans l'application Cartofriches. 

variable| description
------ | ------
Long | Longitude
Lat | Latitude
geom | Géométrie
source_r | Nom de la source harmonisée

# À propos
[On trouve également le dictionnaire des variables sur le site data.gouv.fr où sont publiées les données](https://www.data.gouv.fr/fr/datasets/r/70850c6a-eb20-45c3-bb20-c2ee00eb69da)

[Cette page décrit où se trouve chaque champ dans l'interface](https://gitlab.cerema.fr/mathieu.rajerison/recensement_friches/-/wikis/Champs-dans-l'interface)