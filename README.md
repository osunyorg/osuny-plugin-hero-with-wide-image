# Osuny Hero with wide image

<img width="994" height="754" alt="image" src="https://github.com/user-attachments/assets/6f7f99ee-1253-4e73-ab53-cf97d7718312" />


## Installation

### Ajouter le submodule

```
cd themes
git submodule add git@github.com:osunyorg/osuny-plugin-hero-with-wide-image.git
```

### Appeler le plugin

Dans `config/_default/config.yaml` :
```yaml
theme: 
  - osuny
  - osuny-plugin-hero-with-wide-image
```

L'ordre compte : le plugin doit être déclaré après `osuny` pour pouvoir surcharger ou compléter le thème.


### Appeler le fichier

Dans `assets/sass/main.sass` : 

```sass
@import "_theme/hugo-osuny"
@import "osuny-plugin-hero-with-wide-image"
```

L'import du plugin doit venir après celui du thème.


### Options


### Variables Sass

| Variable | Valeur par défaut | Description |
| -------- | ----------------- | ----------- |
| `$plugin-hero-with-wide-image-full` | `true` | Si `true`, l'image déborde du conteneur sur toute la largeur de la grille (marges négatives). Si `false`, elle reste à la largeur du conteneur. Ne s'applique qu'à partir du breakpoint `desktop`. |
| `$plugin-hero-with-wide-image-aspect-ratio` | `21/9` | Ratio de l'image, recadrée avec `object-fit: cover`. Ne s'applique qu'à partir du breakpoint `desktop`. |


### Mixin

`hero-with-wide-image` contient tous les styles du plugin. Il permet de choisir les pages concernées.

Par exemple, pour l'appliquer au single des projets : 

```
.projects__page
    @include hero-with-wide-image
```

Il ne faut pas oublier de changer la configuration de la taille d'image dans `config/_default/config.yaml`

```
params:
  image_sizes:
    sections:
      projects:
        hero_single:
          mobile: 480
          tablet: 1200
          desktop: 1440
          additionnal:
            - rule: "min-width: 1560px"
              size: 1980
```
