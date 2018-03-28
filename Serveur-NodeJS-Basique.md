# Serveur basique

## NodeJS

```sh
# On créé le dossier
mkdir server

# On va dedant
cd server

# On créé le fichier package.json pour npm (sinon faite npm init)
echo '{ "private": true }' > package.json
```

Ensuite on va créé notre fichier JS `index.js`

### `server/index.js`

```js
const http = require('http')
// https://devdocs.io/node/http

const handleRequest = (request, response) => {
  console.log('Got a request on', request.url)
  response.end('OK')
}

const server = http.createServer(handleRequest)

const afterServerStart = () => console.log('listening on port 4242')

server.listen(4242, afterServerStart)
```

Ouvrez votre navigateur à l'adresse [localhost:4242](http://localhost:4242/)

essayez [localhost:4242/pouet](http://localhost:4242/pouet/)

## Express

```sh
# On install express avec npm
npm install express
```

NPM le sauvegarde automatiquement dans votre fichier `package.json`

Ensuite on va modifier notre fichier JS `index.js`

### `server/index.js`

```js
const express = require('express')
// http://expressjs.com/fr/4x/api.html

const handleRequest = (request, response) => {
  console.log('Got a request on', request.url)
  response.json('OK')
}

const app = express()

app.get('/', handleRequest)

const afterServerStart = () => console.log('listening on port 4242')

app.listen(4242, afterServerStart)
```

<iframe width="560" height="315" src="https://www.youtube.com/embed/VU_Rn3e7WVI" frameborder="0" allow="autoplay; encrypted-media" allowfullscreen></iframe>