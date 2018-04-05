# Initier une issue

Vérifiez que vous n'avez pas de changements en cours
```sh
git status
```

Ensuite on s'assure de bien travailler à partir de la dernière version de dev

```sh
# On va sur la branche dev
git checkout dev
# On prend les dernières modification
git pull
```

> ⚠️ Si un fichier `package.json` à été changé, on fait un `npm install`
> ça va metre a jours les dependences des modules node

Enfin la dernière étape avant de coder c'est de créé votre branche.
Celle qui correspondra à ce changement.

```sh
# On note le -b qui permet de créé la branche
git checkout -b todo-list
```
