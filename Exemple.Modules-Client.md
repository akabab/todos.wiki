# Modules Client

## Git
Avant de codé, vérifiez que vous n'avez pas de changements en cours.
```sh
git status
```

Ensuite on s'assure de bien travailler à partir de la derniere version de dev

```sh
# On va sur la branche dev
git checkout dev
# On prend les dernieres modification
git pull
```

Enfin la derniere étape avant de codé c'est de créé votre branche.
Celle qui correspondra à ce changement

```sh
# On note le -b qui permet de créé la branche
git checkout -b todos-list
```

## Généré le HTML en JS

![generator](https://i.imgur.com/gBXV00i.jpg)
*(j'ai pas trouvé d'images plus pertinentes)*

### HTML
On va d'abord préparé le layout sans JS

```html
<div id="todos">
  <div class="todo">
    <h4>Titre de ma Todo</h4>
    <p>Description de ma todo</p>
    <div>⭐ 23</div>
  </div>
</div>
```

On dit que ce layout est static, car il ne change pas

### JS
Ensuite on va lui permetre de changé en fonction de la donné qu'on lui donne.

On fait ça en JS, il devient dynamique !


- faire la fonction qui créé le html

```js
// Donc la on déclare une fonction toute con qui nous retourne le HTML
// sans pour le moment y touché
const createTodoElement = () => `
  <div class="todo">
    <h4>Titre de ma Todo</h4>
    <p>Description de ma todo</p>
    <div>⭐ 23</div>
  </div>
`
```

- Ajouter un parametre à la fonction pour pouvoir modifier le rendu dynamiquement

```js
// On rajoute un parametre todo, c'est un objet qui contient les proprietés
// qui décrivent notre todo (title, description et stars)
// on utilise les ` qui permete d'inserer des valeur dans une String avec ${}
const createTodoElement = (todo) => `
  <div class="todo">
    <h4>${todo.title}</h4>
    <p>${todo.description}</p>
    <div>⭐ ${todo.stars.length}</div>
  </div>
`
```

- Appeller la fonction pour chaques element de notre `Array`

```js
// On télécharge la liste depuis notre server (API)
fetch('http://localhost:3247/todos')
  .then(response => response.json()) // Ensuite, On lui de lire ça en JSON
  .then(todos => { // Une fois qu'il a fini de tout telecharger en JSON
    // On trouve notre element id="todos" dans notre document HTML
    const todosElement = document.getElementById('todos')

    // On va mapper notre fonction `createTodoElement` pour chaque element
    // dans notre `Array` qu'on à reçu en parametre `todos`
    const generatedHTMLArray = todos.map(createTodoElement)

    // Avec ce resultat on va tout concaténer en une `String` avec la methode
    // `.join()` au quel on passe comme parametre le séparateur `''`
    // qui est juste une chaine vide, on lui dit de les joindre sans séparateurs
    const generatedHTMLString = generatedHTMLArray.join('')
    // On stock ce résultat dans notre variable `generatedHTMLString`

    // On prend notre résultat et assigne ça valeur à la proprieté `innerHTML`
    // de notre element du document HTML
    todosElement.innerHTML = generatedHTMLString
    // Quand on fait ça le navigateur s'occupe de créé le HTML qui correspond
    // dans notre element
  })
```

## Module

![modules](https://i.imgur.com/8luncpo.jpg)


Maintenant on va regardé comment architecturé notre application client.

Tout faire dans le meme fichier devient vite le bordel, on découpe donc tout
notre JS en module.

Dans `node`, coté serveur, vous les retrouvez avec `require` et `module.exports`
et dans le client vous avez `import` et `export`.

Voici comment exporter:

```js
// dans le fichier `/client/js/component/todo.js`
export const createTodoElement = (todo) => `
  <div class="todo">
    <h4>${todo.title}</h4>
    <p>${todo.description}</p>
    <div>⭐ ${todo.stars.length}</div>
  </div>
`
// On a juste rajouté le mot clé export avant notre déclaration de variable
// ce qui indique à notre module qu'il exporte la valeur de cette variable
// à sont nom
```

Ensuite on importe ainsi
```js
// dans le fichier `/client/js/app.js`
import { createTodoElement } from './component/todo.js'

fetch('http://localhost:3247/todos')
  .then(response => response.json())
  .then(todos => {
    const todosElement = document.getElementById('todos')

    todosElement.innerHTML = todos.map(createTodoElement).join('')
  })


// La c'est un peu plus compliqué, car on peu prendre plusieurs exports d'un
// meme module, ils sont déclaré entre les `{ a, b, c }`.
// Notez que le chemin est relatif `./` le point de départ est notre dossier
```


Voilà, il nous reste plus qu'a définir le style de notre classe `.todo` dans
un fichier css à part.

On peu etre fier de notre beau module.


## Un point sur la lisibilité du code

![readability](https://i.imgur.com/8OLVs03.png)

Je me permet de revenir sur le code que je vous ai montré au dessus.

Vous avez remarqué qu'il y à beaucoup de commentaire et que j'ai fait
beaucoup d'instructions pour chaque action.

En tant normal j'en aurais fait beaucoup moins et pas mis de commentaires.

C'est à vous de dosé combien d'instructions sont néscéssaire pour avoir
une bonne lisibilité de votre code.

Par exemple voici le meme code en 2 instructions :

```js
fetch('http://localhost:3247/todos')
  .then(response => response.json())
  .then(todos => {
    const todosElement = document.getElementById('todos')

    todosElement.innerHTML = todos.map(createTodoElement).join('')
  })
```

Ou une seule :

```js
fetch('http://localhost:3247/todos')
  .then(response => response.json())
  .then(todos => document.getElementById('todos').innerHTML = todos
    .map(createTodoElement)
    .join(''))
```

Pour un developpeur habitué 4 instructions semble etre un peu too much.
Le probleme parait plus compliqué qu'il ne l'est, mais en une seule instruction
il devient difficile de lire tout ce qu'il s'y passe.

Dans le doute faite TROP d'instruction plutot que de vouloir etre malin et faire
du code "stylé" en peu de ligne.

Le nombre de ligne n'a aucune forme d'importance. Privilégié ce qui vous semble
le plus clair et lisible.

N'hésitez pas, dans un premier lieu à commenter votre code.

C'est surtout important quand vous débutez, quand vous allez commencez à
travailler, il est normal de supposé que toutes les personnes qui vont lire
votre code savent ce que fait votre langage.
À partir de la, tout commentaire qui décris le comportement du code devient
superflue.

Dans la vrais vie, un commentaire doit décrire l'intention du code, et on en met
uniquement lorsque celle ci n'est pas explicite par le nom de la fonction.

Mais vous en etes pas la, n'hésitez pas à metre des commentaire qui aideron
les personnes qui font de la review a comprendre votre code.

Exemple d'un commentaire inutile :

```js
// Je déclare la variable b et je lui affecte la valeur 4
const b = 4
```

Exemple d'un commentaire plus pertinent

```js
// b représente la quantité de trucs
const b = 4
```

Mais dans ce cas, on aurais du écrire :

```js
const amountOfStuff = 4
```

Bien réfléchir à vos noms de variable vous évitera pleins de commentaires
superflue.

Parfois malgrès tout le but d'un code reste dur à comprendre, donc il faut
des commentaires.

Hélas tout est subjectif et depend beaucoup des habitudes de chacuns.

Discutez-en avec votre équipe pour vous assurez que tout le monde comprend
ce que vous écrivez.
