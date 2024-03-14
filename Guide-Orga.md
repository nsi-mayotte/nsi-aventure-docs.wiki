# Éditer des activités

> Ce « Guide Orga » s'adresse aux personnels de l'ac-mayotte souhaitant créer des activités interactives en ligne, pour le développement de la pensée informatique et le renforcement des automatismes en Python, mais aussi en "web" (HTML/JS/CSS).

Un **parcours** : un ensemble d'activités

Une **activité** : un contenu (introduction, documentation) et un ensemble de "questions"

Une **"question"** : une question (voir [qcm](#les-qcm)) ou un objectif de programmation en [Python](#activité-python) ou ["web"](#activité-web)

## 📝 Contenu associé à une activité 

Le texte est en [Markdown](https://www.markdownguide.org/) et permet la mise en forme avec les styles de titres, **gras**, _italic_, liens, etc.

### Notations mathématiques en KaTeX 

Sur plusieurs lignes (Exemple) : 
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
<iframe src="..." width="640" height="360" style="margin: 10px;" allowfullscreen  title="l'occasion d'indiquer ici la source"></iframe>
```

## Les QCM

> On regroupe sous cette section les types de questions dont les réponses attendues sont des choix parmi des réponses proposées ou bien du texte à saisir.\
On traite à part les questions de type Python et Web qui demandent davantage d'explications.

Questions et réponses prennent en charge le md. 

### QCU (Question à choix unique)

Un QCU : 
* affiche une **consigne**
* propose **plusieurs choix de réponses**
* permet à l'élève d'en choisir un seul

### QCM (Question à choix multiples)

Un QCM :
* affiche une **consigne**
* propose **plusieurs choix de réponses**
* permet à l'élève d'en sélectionner plusieurs

### QROC (Question à réponse ouverte courte, à tendance psychorigide)

Un QROC : 
* affiche une **consigne**
* permet à l'élève de saisir sa réponse dans un champ texte libre

Il valide la question uniquement si la réponse donnée est *exactement* la **réponse attendue**.

Par exemple, si la réponse attendue est `magnégné`.\
`magnégné ` ne sera pas une réponse valide (à cause de l'espace à la fin).\
`magnégne` ne sera pas une réponse valide (à cause de l'accent absent sur le dernier `e`).\
`Magnégné` sera validé (les minuscules majuscules sont traitées indifféremment).

Pour un attendu poétique (p. ex. une définition) --> Utiliser `Mots-clefs` 

Si maintenant on demande à l'élève comment s'écrit le nombre de type float "un virgule deux" en Python, `1,2` ne sera pas validé, tandis que `1.2` le sera (et ouais, la psychorigidité peut servir, quelque fois). 

### QROCM

Un QROCM est une question avec plusieurs champs texte libres pour répondre.

TODO --> Utiliser `Mots-clefs` ?

### Mots-clefs (à tendance bienveillante et dyscalculique)

Ce type de question convient bien pour demander, par exemple, une définition vue en cours.

Une question de type Mots-clefs : 
* affiche une **consigne**
* permet à l'élève de saisir sa réponse dans un champ texte libre

La réponse donnée est validée si elle contient un certain nombre de **mots-clefs**, évalués avec une certaine bienveillance.

Par exemple, si on attend une réponse qui contient `quand même`, `42`, et `bien Mieux`, la réponse `41 est quant meme bin vieux` sera accepté.\
Ainsi, fini les soucis d'ordre imposé, d'accents, de casse, et d'orthographe. 

**Attention, si la réponse est de type numérique**, utiliser le type `Numérique`, et non `Mots-Clefs` qui acceptera vraiment n'importe quoi (voir exemple ci-dessus) !

### Numérique

Un question de type "Numérique" : 
* affiche une **consigne**
* permet à l'élève de saisir sa réponse dans un champ de type nombre

À la **valeur attendue** est associée une valeur "**epsilon**" qui définie la précision attendue (dont la valeur par défaut est $0.000001$).

La réponse donnée est validée si sa valeur correspond à la valeur attendue ± epsilon.

Par exemple, si la réponse attendue est `1,2` :\
`1.2 `, `1,2`, `1.20`, `1.20` ou encore `1.200001` seront validés\
mais `1.2 km/h` ou `1.3` ne seront pas validés.

Ce type de question convient parfaitement à toute énigme demandant des calculs.

## Activité Python

### Les tests de validation des réponses

Syntaxe : 

`expression;valeur attendue;aide`

La valeur d'expression peut prendre plusieurs valeurs spéciales :

 * USER_OUTPUT dans ce cas la valeur correspond à la sortie standard du programme (`print`)
 * MAX_LINES le nombre maximum de lignes du programme

Exemples de base : 

|Test|Description|
|--|--|
|`a;True`|Teste si `a==True` et informe sur le test réalisé *(voir note 1)*|
|`a;Chaîne sans guillemets`|Teste si `a == 'Chaîne sans guillemets'` et informe sur le test réalisé *(1)*|
|`int(a);2`|Teste si `int(a) == 2` *(2)* et informe sur le test réalisé *(1)*|
|`ma_super_fonction(2);2`|Teste si `ma_super_fonction(2)`renvoie `2` *(2)* et informe sur le test réalisé *(1)*| 
|`decal;65;La variable decal doit contenir 65 ` *(3)* |Teste si `decal == 65`, informe sur le test réalisé *(1)*, et affiche l'aide "La variable decal doit contenir 65"|
|`decal;65;hide`|Teste si `decal == 65` mais n'affiche pas d'information sur le test réalisé|

Supplément au tableau : 

1. Indique la valeur attendu et la valeur obtenue.
2. De nombreuses possibilités puisque toutes les fonctions natives peuvent être utilisées, ainsi que les fonctions ou les méthodes programmées ou importées dans l'éditeur.
3. Pas de guillemets non plus pour les chaînes d'aide

Autres exemples : 

|Test               |Description|Alternative à |Remarque|
|--|--|--|--|
|`message;Message super important` ou `message=='Message super important';True`|Teste si `message == 'Message super important'`|`message;'Message super important'`|Si la chaîne est dans la valeur attendue, elle ne doit pas contenir de guillemets|
|`int(a)==int(b);True`   |Teste si `int(a) == int(b)`|`int(4);int(b)`|La valeur attendue ne peut pas utiliser de fonction, même si le résultat est une constante. Ainsi, `int(4);int(4)` ne fonctionnera pas.|
|`tab;[1, 2, 3]`|Teste si `tab == [1, 2, 3]`|`tab;[1,2,3]`|Il faut écrire la constante telle que renvoyée par l'interpréteur en respectant les espaces|
|`'a' in globals();True` |Teste si la variable `a` est déclarée (ne pas oublier les guillemets)|`'x' in locals();True` |Les variables ne sont pas dans le programme qui exécute les tests donc `'x' in locals()` vaudra toujours `False`|
|`isinstance(a, bool);True` |Teste si `a` est un booléen|`type(a);bool` ||
|`(a, b, c);('ABC', 3, 'Z');hide`|C'est un test masqué de l'égalité des deux triplets|`a;ABC;hide` ET `b;3;hide` ET `c;Z;hide`|Une astuce du moindre effort qui méritait d'être partagée; Dans ce cas mettre les guillemets aux *str*, sans oublier les espaces| 
 

|Test                   |Remarque   |
|--|--|
|`hash("a");-1727338940`   |`hash()` ne fonctionne pas et renvoie des valeurs différentes.|



## Activité Web

