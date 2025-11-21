*Date*: 18/11/2025

J'ai terminé ma petite expérience avec Cursor en lui demandant de réorganiser les fichiers back-end qui étaient à la racine du projet

```
We should clean up the root directory because we now have a dedicated back-end and front-end.

  

Please move the back-end node_modules folder to the back directory along with a dedicated package.json

  

Keep a package.json file at the root from which we can launch the scripts for the back and front as well as test scripts
```

Ceci a bien marché, il a fait exactement ce que j'avais demandé.

On a commencé à créer des tests `Vitest` avec `Vue` test components mais malheureusement j'ai éclaté la version gratuite de `Cursor` alors on a dû arrêter.

Le premier test est dans le git stash du projet.

Temps pris : 1h