# `ReactiveValues`
Les données friches, dans l'application, sont stockées dans un objet de type `reactiveValues` appelé `data`

L'objet `data` contient aussi les marqueurs (centroïdes des unités foncières) que les surfaces (unités foncières).

# Initialisation
Lorsque l'objet est initialisé, ce dernier contient les données friches qualifiées (avec valeur `checked = TRUE`)

```r
data <- reactiveValues(
    friches_industrielles_xy  = f.xy %>% filter(checked),
    friches_industrielles_xy__global  = f.xy  %>% filter(checked),
    friches_industrielles_tup = f.tup %>% filter(site_numero %in% (f.xy %>% filter(checked) %>% pull(site_numero)))
  )
```

# Mise à jour
Par la suite, l'objet `data` est mis à jour lors de l'application de filtres, par exemple

```r
# Sites ponctuels
data$friches_industrielles_xy__global <- f
data$friches_industrielles_xy <- f
      
# Unités foncières
f.tups <- f.tup %>% filter(site_numero %in% f$site_numero)
data$friches_industrielles_tup <- f.tups
```

# Appel
L'objet `data` est appelé, par exemple, lors de l'affichage des marqueurs, des surfaces (unités foncières sur la carte)

```r
f.xy.bounds <- data$friches_industrielles_xy %>% get_objects_in_map_bounds(map_bb)
```
    
    
```r
proxy %>% add_markers_site(f.xy.bounds, replaceMarkers = TRUE)
```

Ou bien lors du comptage des entités

```r
n.fr <- data$friches_industrielles_xy__global %>% nrow
```