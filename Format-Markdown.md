# Format Markdown pour les activités et questionnaires

L'édition des textes des activités et questionnaires se fait au format [Markdown](https://www.markdownguide.org/).

En plus du format Markdown de base, quelques fonctionnalités supplémentaires sont proposées :

 * Notation mathématiques au format LaTeX avec la librairie [KaTeX](https://katex.org/)
par exemple sur plusieurs lignes : 
```
$25 = 2 × 12 + 1\\\\
= 2 × (2 × 6 + 0) + 1\\\\
= 2 × (2 × (2 × 3 + 0) + 0) + 1\\\\
= 2 × (2 × (2 × (2 × 1 + 1) + 0) + 0) + 1\\\\
= 2 × (2 × (2 × (2 × (2 × 0 + 1) + 1) + 0) + 0) + 1\\\\
= 1 × 24 + 1 × 23 + 0 × 22 + 0 × 21 + 1 × 20\\\\
= 110012$
```

### Les images et pièces-jointes

Pour ajouter une image, il est possible d'utiliser la syntaxe markdown classique `![alt text](url de l'image)` avec une URL absolue. Mais l'afficheur permet aussi d'utiliser le simple nom de l'image si celle-ci est ajoutée en pièce-jointe de l'activité, par exemple:

`![](monSchema.png){.pull-right width="300px"}`

utilisera l'image `monSchema.png` attaché à l'activité, alignée à droite de largeur 300px.

#### Alignement

3 alignements possibles : `.pull-left`, `.center`, `.pull-right`

### Pièces-jointes 

De nombreuses possibilités : image, vidéo/sons (webm/ogg, ...), html, js, css ...

### Ajouter du contenu animé et/ou interactif

#### Avec une iframe intégrant un HTML+JS joint

Le js est un moyen d'ajouter du contenu animé et/ou interactif au md.\
L'astuce est la suivante : il faut mettre le js dans un html à mettre en pièce-jointe, puis intégré ce html dans une iframe intégrée au md du contenu. 

Exemple : 
```html
<iframe src="https://filedn.nsix.fr/....html" class="center" style="height:330px;"></iframe>
```
### Ajouter une vidéo

#### Pour une vidéo uploadée en pièce-jointe

Exemple

```html
<video controls width="640">
  <source src="https://filedn.nsix.fr/....webm" type="video/webm" />
  <source src="https://filedn.nsix.fr/....ogg" type="video/ogg" />
</video>
```
#### Pour une source externe

Le plus simple est d'utiliser le code fourni, lorsqu'il est proposé lors d'une action de partage de la vidéo depuis le site source.

Exemple

```html
<iframe src="https://chemin/vers/lefichier.ext" width="640" height="360" style="margin: auto;" allowfullscreen  title="la source initiale"></iframe>
```

## Technique

L'affichage est réalisé par la librairie [Marked](https://marked.js.org/).