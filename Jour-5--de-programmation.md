*Date*: 17/11/2025

On a commencé sur le front.

J'ai demandé à l'agent d'installer `Vue.js` et `Vite` :

```
Please set up file and folder structures to hold a Vue.js front-end

 

We will want to have a basic Vue.js app bundled with Vite to show the results from the bin-packing algorithms.

  

Please do not do much styling at first because we may want to use Tailwind or some other CSS framework to go more quickly with the styles.

  

We will want to have an SPA since we will only have one route that will be the landing page of the application
```

Il m'a créé un front avec quatre composants simples sans changer le nom du composant racine et il a mis des styles assez simples en noir et blanc dans chaque composant.

C'est une petite application web front qui fonctionne et traite plutôt pas mal les edges cases

Malheureusement, des conseils que j'ai demandés sur le nom d'un constant qu'on importe depuis le fichier .env pour la configuration Vite n'étaient pas valide pour communiquer avec le back. Il faut mettre VITE_ comme préfixe dans le nom or l'agent m'a dit que je pouvais l'enlever.

J'ai aussi eu un petit souci quand j'ai demandé de 'wire in the front-end with the back-end' comme avait proposé l'agent à la fin de son planning. Pour moi, ça voulait dire avoir un `package.json` à la racine du projet depuis lequel on pourrait lancer l'application, mais l'agent a compris qu'il fallait mettre la partie qui sert les fichiers statiques dans la partie qui sert l'API.

J'ai dû défaire certains changements en gardant d'autres en lui disant :
`Please keep the server serving front-end files separate from the API server`

J'ai arrêté un peu en avance car j'ai eu des 500 de Cloudflare qui ont enlevé la possibilité de regarder certains sites et d'installer certains outils de développement dans Cursor comme extensions (des outils Vue.js)

Temps pris : 1 h 15 