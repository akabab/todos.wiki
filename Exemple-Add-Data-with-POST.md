On ajoute une route POST au serveur qui affiche juste notre URL.
Ça sera la route pour écrire une nouvelle todo:

```js
app.post('/todos', (request, response) => {
  console.log(request.method, request.url)
  response.json('OK')
})
```

On test notre route:

```sh
curl -X POST http://localhost:3247/todos
```

On en fait pas plus pour le moment niveau du serveur, on va voir comment on peu
utiliser le client pour envoyer un formulaire sur notre route.

On va créé notre formulare en HTML en fonction de notre mock.
On va regarder chaques champs pour savoir si ça doit etre fournis par le client
ou si le serveur peu s'en occuper.

```js
{
  "id": 3, // à générer par le serveur
  "title": "Mon titre", // Fourni par l'utilisateur
  "description": "Ma Description", // Fourni par l'utilisateur
  "stars": [ ], // Toujours vide au début ?
  "createdAt": 1522142635871 // Date de création, définie par le serveur
}
```

### ⚠ never trust the client ! ⚠

On à juste besoin de `title` et `descrition`, voici donc mon form :

```html
<form id="add-todo">
  <label for="add-todo-title">Title:</label>
  <input id="add-todo-title" type="text" name="title">
  <label for="add-todo-description">Description:</label>
  <textarea id="add-todo-description" name="description"></textarea>
  <input type="submit" >
</form>
```

J'ai utilisé `textarea` pour le form car il peu y avoir plusieur lignes.

> montrer à quoi sert le `for` du label

On intercepte l'event submit en JS

```js
const form = document.getElementById('add-todo')
form.addEventListener('submit', event => {
  event.preventDefault()
  console.log(event.target)
})
```

ici `event.target` c'est mon formulaire, on va voir comment récupérer la donnée
de nos fields

```js
form.addEventListener('submit', event => {
  event.preventDefault()
  const body = {
    title: document.getElementById('add-todo-title').value,
    description: document.getElementById('add-todo-description').value
  }
  fetch('http://localhost:3247/todos', {
    method: 'post',
    body: JSON.stringify(body) // on l'encode en string JSON
  }).then(/* ... */)
})
```

Retournons sur notre serveur voir comment on recupere tout ça

```js
app.post('/todos', (request, response) => {
  console.log(request.method, request.url)
  let accumulator = ''
  // notre requete à un event data qui est appeler a chaque chunk de donnée
  // envoyée dans notre requete
  request.on('data', data => {
    // on va rajouté chaques chunk dans notre accumulateur
    accumulator += data
  })

  // une fois toute la donnée passé on à un event 'end' qui est déclanché
  request.on('end', () => {
    // On va parser le contenu de notre accumulateur
    const body = JSON.stringify(accumulator)

    // Et voila on peu finalement avoir notre titre et notre description !
    console.log('title', body.title)
    console.log('description', body.description)
    response.json('OK')
  })
})
```

Vu qu'on va souvent avoir des requetes on peu ce faire un middleware qui
parse notre body

Attention de bien le placé avant vos routes ! sinon il sera executé après.

```js
app.use((request, response, next) => {
  let accumulator = ''
  request.on('data', data => accumulator += data)
  request.on('end', () => {
    try {
      request.body = JSON.parse(accumulator)
      next()
    } catch (err) {
      next(err)
    }
  })
})

// du coup parser le body est pris en charge par notre middleware et on peu
// juste écrire le code qui nous interesse dans notre requete :
app.post('/todos', (request, response) => {
  console.log('title', request.body.title)
  console.log('description', request.body.description)
  response.json('OK')
})

// Les middlewares, c'est ça la magie d'express, mangez-en !
```

> middlewares existants:  
> - [body-parser](https://www.npmjs.com/package/body-parser) (parse JSON & URLEncoded)
> - [multer](https://www.npmjs.com/package/multer) (parse formdata/multipart)


Il nous reste plus qu'à faire un truc plus utile avec notre donné que juste
l'affiché dans la console, c'est la qu'intervient le filesystem.

```js
const fs = require('fs')
const path = require('path')
const util = require('util')

const writeFile = util.promisify(fs.writeFile)

app.post('/todos', (request, response, next) => {
  // On genere une ID, moi j'ai juste fait un truc aléatoire la:
  const id = Math.random().toString(36).slice(2).padEnd(11, '0')

  // On prend le chemin absolu du fichier
  const filepath = path.join(__dirname, '../mocks', `${id}.json`)

  // On créé la string JSON de son contenu
  const content = JSON.stringify({
    id: id,
    title: request.body.title,
    description: request.body.description,
    stars: [ 'le.mikmac@gmail.com' ],
    createdAt: Date.now()
  })

  // On écris notre fichier avec writeFile
  writeFile(filepath, content, 'utf8')
    .then(() => response.json('OK')) // une fois que c'est bon on repond 'OK'
    .catch(next) // en cas d'erreur on la passe à next pour qu'express la gere
})
```


![the-more-you-know](https://vignette.wikia.nocookie.net/prettylittleliars/images/f/fb/The_more_you_know_banner.jpg/revision/latest?cb=20131224233033)
***


Il existe 3 standard pour envoyer de la donnée en post
- Multipart FormData *(Optimisé pour l'envois de fichiers binaire ex: images)*
- URL Encoded *(c'est des querystring, a=1&b=2, simple mais ne peu envoyer que des strings)*
- JSON *(Le bon vieux JSON)*

Seules les 2 premieres sont nativement supporté par les navigateur,
faire un post en JSON demande un peu plus de code.

Le plus simple pour le client est `Multipart FormData`

On peu juste faire notre fetch ainsi:

```js
form.addEventListener('submit', event => {
  event.preventDefault()
  const data = new FormData(event.target)
  fetch('http://localhost:3247/todos', {
    method: 'post',
    body: data
  }).then(/* ... */)
})
```

Le soucis c'est que coté du serveur c'est un format assez complexe, c'est un peu
overkill pour notre simple titre et description
On va donc voir comment faire avec URL Encoded:

```js
form.addEventListener('submit', event => {
  event.preventDefault()
  const data = new FormData(event.target)
  fetch('http://localhost:3247/todos', {
    method: 'post',
    body: new URLSearchParams(data) // on l'encode en queryString
  }).then(/* ... */)
})
```

Sauf qu'on perd le type de notre donné (nombre etc).
Bon la c'est pas important, on passe que des strings

