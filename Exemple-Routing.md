# Les Routes

![](https://i.imgur.com/dlql6ao.jpg)

Avant de coder, vérifiez que tout est à jours et que vous travaillez sur la bonne branche.  
> *Voir le guide [Initier une issue](Guide-Initier-une-issue)*

### Créer une nouvelle page HTML

Vous savez faire je m'étale pas


### Ajouté une route a l'API (serveur)

```js
// dans express ':id' dans la route permet de spécifié un paramètre de route
app.get('/todos/:id', (request, response) => {
  response.json(request.params) // on le récupère dans l'objet params
})
```

On test notre route (avec votre outil favori: `cURL`, `fetch` ou `postman`)

```sh
curl http://localhost:3247/todos/1
```

On va vouloir l'utiliser pour trouvé que la todo qu'il faut:

```js
app.get('/todos/:id', (request, response) => {
  // On prend le param `id` qu'on converti en nombre au passage
  const id = Number(request.params.id) // avec la fonction Number

  // On utilise la méthode `find` pour trouvé le bon élément
  const todoFound = todos.find(todo => todo.id === id)

  response.json(todoFound) // On répond avec la todo trouvé
})
```

Si on refait notre test

```sh
curl http://localhost:3247/todos/1
```
On à bien notre todo

### Reliez ça avec notre nouvelle page

On reprend notre composant et l'utilise pour une seule todo

```js
import { createTodoElement } from './components/todo.js'

fetch('http://localhost:3247/todos/1')
  .then(response => response.json())
  .then(todo => {
    const todoElement = document.getElementById('todo')

    todoElement.innerHTML = createTodoElement(todo)
  })
```


### Les QueryStrings
Parfait, il ne manque plus qu'a changé dynamiquement le fetch pour chaque todo.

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

> Plus d'infos dispo dans la doc [mdn/URLSearchParams](https://developer.mozilla.org/fr/docs/Web/API/URLSearchParams)  
> À noté que cet objet est disponible dans nodeJS mais il faut le récupéré depuis le module `url` [node/url/class_urlsearchparams](https://nodejs.org/api/url.html#url_class_urlsearchparams)

```js
import { createTodoElement } from './components/todo.js'

const params = new URLSearchParams(window.location.search)

fetch(`http://localhost:3247/todos/${params.get('id')}`)
  .then(response => response.json())
  .then(todo => {
    const todoElement = document.getElementById('todo')

    todoElement.innerHTML = createTodoElement(todo)
  })
```

Voilà !