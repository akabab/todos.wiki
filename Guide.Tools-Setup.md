# Setup du projet

## Creation du `package.json`

On va créé un fichier `package.json` à la racine

```sh
echo '{ "private": true }' > package.json
```

Il est privé et va servir uniquement pour les outils partagé entre
le client et le serveur.

<div align="center"><img src="https://cdn.rawgit.com/standard/standard/master/sticker.svg" alt="Standard - JavaScript Style Guide" width="200"></div>

## Ajout de du linter `standard`
Un linter ça sert a verifier la norme et le style de votre code.  
Ça ne vous protège des erreurs evidentes.

C'est un peu comme un correcteur d'orthographe pour le code,
sauf que pour le code c'est bien plus important que pour le français.

On l'install avec npm

```sh
npm install standard
```

On ajoute un script

### package.json

```js
  "scripts": {
    "lint:js": "standard"
  },
```

On ajoute la badge dans le repo car on est super fier

### README.md

```md
[![JavaScript Style Guide](https://img.shields.io/badge/code_style-standard-brightgreen.svg)](https://standardjs.com)
```


## (Optionnel) On install snazzy pour le rendre plus lisible

```sh
npm install snazzy
```

On update le script

### package.json

```js
  "scripts": {
    "lint:js": "standard | snazzy"
  },
```

<div align="center"><img src="https://cdn.worldvectorlogo.com/logos/stylelint.svg" alt="Stylelint" width="200"></div>

## Ajout de du linter `stylelint`

```sh
npm install stylelint stylelint-config-recommended
```

Il faut lui dire d'utiliser la config recommandé.
On fait ça en créent un fichier `.stylelintrc.json`

### .stylelintrc.json

```js
{
  "extends": "stylelint-config-recommended"
}
```

On va rajouté le script pour lancé le lint du css

### package.json

```js
  "scripts": {
    "lint:js": "standard | snazzy",
    "lint:css": "stylelint 'client/style/**/*.css'"
  },
```

<div align="center"><img src="https://avatars0.githubusercontent.com/u/8569651?s=200&v=4" alt="htmllint" width="200"></div>

## Ajout de du linter `htmllint`

```sh
npm install htmllint-cli
```

On créé un fichier de config `.htmllintrc`

### .htmllintrc

```
{
  "plugins": [],
  "indent-width": 2
}

```

### package.json

```js
  "scripts": {
    "lint:js": "standard | snazzy",
    "lint:css": "stylelint 'client/style/**/*.css'",
    "lint:html": "htmllint 'client/**/*.html'"
  },
```

## Ajoute un alias pour tout lint

### package.json

```js
  "scripts": {
    "lint": "npm run lint:js && npm run lint:css && npm run lint:html",
    "lint:js": "standard | snazzy",
    "lint:css": "stylelint 'client/style/**/*.css'",
    "lint:html": "htmllint 'client/**/*.html'"
  },
```

<div align="center"><img src="https://cdn.travis-ci.org/images/logos/TravisCI-Mascot-pride.svg" alt="travis" width="200"></div>

## Ajouter travis

À chaques `PR` travis va lancer les tests et vérifier que votre code
passe bien les tests et le lint

![travis build](https://i0.wp.com/blog.fossasia.org/wp-content/uploads/2017/08/screenshot-github.com-2017-08-26-22-40-16.png)

C'est automatique, c'est fantastique.

Ajouter un script de test, pour le moment on va juste afficher qu'on fait pas
de tests.

### package.json

```js
"scripts": {
  "test": "echo 'no tests'",
  "lint": "npm run lint:js && npm run lint:css && npm run lint:html",
  "lint:js": "standard | snazzy",
  "lint:css": "stylelint 'client/style/**/*.css'",
  "lint:html": "htmllint 'client/**/*.html'"
},
```

Maintenant faut dire à travis quoi faire. Pour ça on créé un fichier `.travis.yml` qui est ça configuration

### .travis.yml

```yml
language: node_js
node_js:
  - "node"
branches:
  only:
    - dev
    - master
jobs:
  include:
    - stage: style
      script: npm run lint
    - stage: test
      script: npm run test
```

On peu maintenant rajouter des badges à notre `README.md` qui indique si nos tests passe ou pas.  
Biensur faut editer `REPO` par votre nom de projet

### README.md

```md
[![Travis master](https://img.shields.io/travis/WildCodeSchool/REPO.svg)](https://travis-ci.org/WildCodeSchool/REPO)
[![Travis dev](https://img.shields.io/travis/WildCodeSchool/REPO/dev.svg)](https://travis-ci.org/WildCodeSchool/REPO/branches)
```

<div align="center"><img src="https://user-images.githubusercontent.com/13700/35731649-652807e8-080e-11e8-88fd-1b2f6d553b2d.png" alt="Nodemon" width="200"></div>

## Redemarrer le serveur automatiquement avec `nodemon`

Un truc qui devient vite chiant c'est de devoir relancer le serveur
à chaques fois qu'on change un fichier.

Biensur il existe une solution pour ça, `nodemon`.

C'est une petite application qui s'occupe de regarder quand des fichiers change et de relancer votre application a chaques fois.

On l'install avec npm

```sh
npm install nodemon
```

On vas s'ajouter un script pour démarrer le serveur avec.

### package.json

```js
  "scripts": {
    "server": "nodemon server --ignore client",
    "test": "echo 'no tests'",
    "lint": "npm run lint:js && npm run lint:css && npm run lint:html",
    "lint:js": "standard | snazzy",
    "lint:css": "stylelint 'client/style/**/*.css'",
    "lint:html": "htmllint 'client/**/*.html'"
  },
```

![http-server](https://github.com/nodeapps/http-server/raw/master/screenshots/public.png)

## Servir le client avec `http-server`

http-server est un simple server de fichiers static http.  
Rien de fou, il en existe pleins de différents.

On l'install avec npm

```sh
npm install http-server
```

On vas s'ajouter un script pour servir le client avec.

### package.json

```js
  "scripts": {
    "client": "http-server client"
    "server": "nodemon server --ignore client",
    "test": "echo 'no tests'",
    "lint": "npm run lint:js && npm run lint:css && npm run lint:html",
    "lint:js": "standard | snazzy",
    "lint:css": "stylelint 'client/style/**/*.css'",
    "lint:html": "htmllint 'client/**/*.html'"
  },
```


<div align="center"><img src="https://panic.com/blog/wp-content/uploads/2015/02/edcon_color_transbg2.png" alt="EditorConfig" width="200"></div>

## Faire une config commune de votre éditeur avec `editorconfig`

Créé un fichier `.editorconfig` qui va contenir les preferences compatible un peu partout

### `.editorconfig`
```ini
# top-most EditorConfig file
root = true

# Unix-style newlines with a newline ending every file
[*]
end_of_line = lf
insert_final_newline = true

# Indentation override for all JS under lib directory
[*.{js,json}]
charset = utf-8
indent_style = space
indent_size = 2
trim_trailing_whitespace = true
max_line_length = 80
```

Il faut surement que vous installez le bon plugin sur votre editeur pour que ça marche localement http://editorconfig.org/#download


## Fini
