# Comment ajouter une actu sur la page d'accueil

Les actus sont affichées au lancement de l'application Cartofriches sous la forme d'un carroussel

![](images/actus/0_cartofriches.png)

La fonction **SlickR** est utilisée pour créer ce carroussel.

- Choisir une image de **vignette**

- Aller dans le dossier **actus** https://github.com/CEREMA/cartofriches/tree/main/shinyapp/www/actus

- Verser à la racine la vignette via le bouton **"Add file"**

- ![](images/actus/1_upload.png)

- **Committer** le changement

- ![](images/actus/2_commit.png)

- Aller dans le fichier [actus.yaml](https://github.com/CEREMA/cartofriches/blob/5_actus/shinyapp/www/actus/actus.yaml)

- **Modifier** le fichier avec le crayon

- ![](images/actus/3_edit.png)

- Pour ajouter une actu, copier un élément et ajouter à la suite

- Voici un exemple

- ![](images/actus/4_modele_actu.png)

  ```
  - actu3:
      lien: https://artificialisation.developpement-durable.gouv.fr/bibliographie/inventorier-ses-friches-guide-methodologique-audat
      image: news_guidefriches_regionsud_2025.PNG
      titre: Guide des friches de la Région SUD
      width: 100%
      height: 300px
  ```

- Il faut mettre l'URL de l'image associée (en local, comme en haut, ou web)

- Il faut mettre :

  - le lien de redirection (lien)
  - Le titre associé (titre)
  - la largeur, vous pouvez mettre par défaut 100% (width)
  - la hauteur, vous pouvez mettre par défaut 300px (height)

----

[Voir le **notebook 6** qui prépare la lecture du YAML](https://github.com/CEREMA/cartofriches/blob/5_actus/notebooks/6-Test%20Actus%20YAML.Rmd)