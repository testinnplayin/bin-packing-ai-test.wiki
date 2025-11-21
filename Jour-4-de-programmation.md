*Date*: 16/11/2025

On a continué avec les tests après avoir configuré un `.env`. J'ai dû faire les manipulations directement dans ce fichier parce que l'agent n'y a pas accès, ce que je trouve intéressant pour éviter que ces types de données (et surtout des secrets potentiels) puissent disparaître dans le bot

Puis j'ai demandé

`Please write tests for @postPackingAlgorithm.ts to test each error case (400 and 500) and a success case`

`Please mock the firstFit, firstFitDecreasing, and nextFit functions so as to keep these as unit tests`

J'ai eu beaucoup moins de problèmes en étant très précise avec ce que j'attendais.

Je n'ai pas précisé des dépendances pour aider à faire les requêtes, alors le bot a généré un mock custom pour envoyer des requêtes.

Je suis passée à donner des commandes à demander des conseils. J'ai demandé 
`Can we simplify getCompareAlgorithmsHandler in @postPackingAlgorithm.test.ts ? Do we need to install a dev dependency to improve readability of the code?`

Je voulais voir ce que l'agent pouvait me proposer ou même s'il m'aurait proposé quelque chose. Il a proposé une lib que je ne connais pas : `supertest` si non, j'aurais installé `chaiHTTP` que je connais de longue date.

Après vérification de cette lib on l'a mise en place. Ce n'était pas une mauvaise chose parce que cette lib est maintenue assez régulièrement et me semble avoir un syntaxe plus léger que chai/chaiHTTP.

Pour tester encore un peu l'agent, j'ai demandé : 
`can we import app from @server.ts directly into @postPackingAlgorithm.test.ts ?`

La raison est parce que j'ai vu que l'IA avait emballé l'application dans un wrapper Jest qui a complexifié la relecture de ce fichier de test. Et bien-sûr la réponse est qu'il faut extraire app du serveur, ce qui est une bonne pratique.

L'agent m'a répondu non il faut faire ce découpage, ce qui était top. Dommage qu'il ne me l'a pas suggéré tout de suite au début de la création de l'appli !

On a soustrait tout et le code était plus lisible dans ce fichier de test.

J'ai eu un bogue sur et VSCode et Cursor en quoi le chemin vers `supertest` n'existait pas même si on l'avait installé déjà (il existait dans le package.json et je l'ai vu dans les node_modules) mais en demandant l'agent de l'installer, le problème était réglé. C'était un peu bizarre !

Temps pris : 1 h