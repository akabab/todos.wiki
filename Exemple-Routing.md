# Les Routes

![](https://i.imgur.com/dlql6ao.jpg)

Avant de coder, vérifiez que tout est à jours et que vous travaillez sur la bonne branche.  
> *Voir le guide [Initier une issue](Guide-Initier-une-issue)*

### Créer une nouvelle page HTML

Vous savez faire je m'étale pas

### Les QueryStrings
Le routing est géré avec l'adresse de votre page.

On utilise une `QueryString` pour rajouté des informations dans notre adresse de page.

La syntaxe est la suivante:
```
?key1=value1&key2=value2&key3=value3
```

- On commence par un `?`
- Ensuite c'est un ensemble de propriété  séparé par des `&`
- Chaque propriété est un ensemble clé / valeur séparé par des `=`


Si on décompose la query string sur plusieurs lignes et qu'on espace un peu on à ça: 
```
? key1 = value1
& key2 = value2
& key3 = value3
```

ce qui equivaut au JSON suivant:
```js
{
  "key1": "value1",
  "key1": "value2",
  "key1": "value3"
}
```

> J'espère que vu ainsi, `?key1=value1&key2=value2&key3=value3` vous semble moins exotique 😄

### L'objet `window.location` 

Pour avoir des infos sur notre adresse, on utilise l'objet `location`

```js
console.log(window.location)
```

On à plusieurs propriétés intéressantes ici

`href` contient l'adresse complete `http://localhost:3247/todos?id=4`

```js
console.log(window.location.href)
```

la propriété `search` contient juste la query string `?id=4`

```js
console.log(window.location.search)
```

> Plus d'infos dispo dans la doc [mdn/window/location](https://developer.mozilla.org/en-US/docs/Web/API/window/location)

### Les objets `URLSearchParams`

On peu créé un objet `URLSearchParams` depuis notre `location.search`
```js
const params = new URLSearchParams(window.location.search)
```

En JSON ça serai un objet comme ça: `{ "id": "4" }`
On note que les valeur ne sont que des strings, on ne peu pas avoir de nombre
`URLSearchParams` n'étant pas un objet javascript simple
On utilise la méthode `get` pour accéder à ses propriétés

```js
const stringId = params.get('id') // ici je passe la string 'id'
console.log(stringId) // '4'
```

Si params était un simple objet (comme c'est le cas dans express)
L'equivalent de `params.get('id')` est `params['id']`
et vu que 'id' est un identifiant valide on pourrais écrire `params.id`

Pour convertir une string en nombre, on utilise la fonction `Number`

```js
const id = Number(stringId)
console.log(id) // 4
```

> Plus d'infos dispo dans la doc [mdn/URLSearchParams](https://developer.mozilla.org/fr/docs/Web/API/URLSearchParams)  
> À noté que cet objet est disponible dans nodeJS mais il faut le récupéré depuis le module `url` [node/url/class_urlsearchparams](https://nodejs.org/api/url.html#url_class_urlsearchparams)


## Les Créé la route dans node
### On récupère les parametres de la `queryString`