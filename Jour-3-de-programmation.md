*Date*: 15/11/2025

J'ai commencé sur les tests.

J'ai demandé en premier temps : `Please add Jest to this project with the correct configuration to be used with TypeScript`

Il a mis en place la configuration pour faire les tests Jest. Ce n'était pas trop mal, mais il a complexifié le fichier de configuration et n'a pas malheureusement vu qu'on va compiler nos fichiers 'back' dans un dossier `dist`que l'agent lui-même avait conseillé de créer.

Il se peut que c'est parce que j'ai perdu l'historique du premier jour en partie mais j'espérais qu'il allait regarder le `package.json` pour comprendre ça. Par contre, ce n'est pas très grave !

En utilisant ce que je sais sur le contexte, j'ai demandé à Cursor de créer un fichier de test qui allait être utilisé pour le firstFit algorithm.

`Please make a test file for @firstFit.ts in the tests folder, call it firstFit.test.ts`

`This file should be configured to work with the Jest configuration previously made so update @jest.config.js if required`

Cursor a pris l'initiative de créer tous les tests qu'il pensait être ce que je voulais même si je n'ai pas demandé de faire les tests. Je voulais tout simplement qu'il crée le fichier pour voir s'il allait me prendre littéralement ou pas. 

J'ai vu quelques problèmes avec les tests qu'il avait codé, mais il avait traité pas mal de cas dont un qui était dupliqué et un autre avec une description un peu bizarre à comprendre de premier abord. Les commentaires étaient un peu complexes à comprendre pour un être humain.

J'ai fait un peu de nettoyage et je vois que je pourrais peut-être créer une règle pour que l'agent de Cursor écrive les tests avec des 'expectedValues' plutôt que de les insérer directement dans assertions. J'ai aussi noté qu'il testait à chaque fois trois valeurs dans la liste or pour certains tests c'est mieux de ne tester qu'un seul, voire deux. Tout dépend du contexte du test.

Il a aussi préféré tester directement dans les tests le nombre de 'bins' sans regarder dans le résultat, ce qui était un peu dommage parce qu'on a une propriété `binCount` qui démontre ça et qu'il n'avait pas testé.

Il a mis pas mal de choses calculés rendant les tests complètement dynamique mais je suis partie du concept qu'il faut donner clairement une valeur attendue et d'éviter de calculer les choses dans les tests eux-mêmes.

Grâce aux tests unitaires, j'ai découvert un petit bogue de conception. Le firstFit permettait d'insérer des items trop gros dans chaque container. En vérifiant que ceci n'est pas bon, j'ai découvert que Wikipedia n'indique pas du tout quoi faire dans ce cas. Un être humain va bien-sûr dire que si une boîte ne peut contenir que 5 kilos, on ne va pas mettre un objet de 6 kilos dedans par exemple, mais l'agent de Cursor n'y a trouvé aucun problème ! Est-ce que cela veut dire que les agents d'IA de Cursor relisent Wikipedia ? :)

On a modifié ce cas non seulement dans l'algorithme mais aussi dans le test.

`@firstFit.ts lines 28 to 30 allow pushing an item that is larger than the binCapacity provided, please fix this and update the test lines 38 to 50 in @firstFit.test.ts`

Ma demande était un petit peu floue : si je codais par moi-même, j'aurais mis item <= binCapacity, mais l'agent a bien compris la demande.

On avait modifié le test qui testait la mise en container d'éléments trop gros alors on l'a rajouté après.

`Please add a test after the test lines 38 to 50 in @firstFit.test.ts that tests that you cannot add items with too large a capacity`

`An empty array is expected`

J'avais créé un bogue il y a deux jours que je n'avais pas vu. J'ai vu que les tests ne fonctionnaient pas tous, alors, comme j'avais presque atteint une heure, j'ai demandé à l'agent :

`Please run the tests and fix the ones that do not work`

Ce qu'il a fait. Il a corrigé mon bogue aussi et a rajouté les tests annexes sur une fonction helper qui calcule l'efficacité de l'algorithme.

Les dernières corrections qu'on avait faites étaient sur le fichier de config de Jest. J'avais vu un avertissement dans le terminal alors j'ai demandé à l'agent de mettre à jour le fichier de configuration, ce qu'il a fait.

On a gagné du temps parce que ces petits hics ensembles peuvent coûter chers en termes de temps d'un développeur et ils ne rajoutent pas beaucoup de valeur. C'est très bien d'avoir une IA qui peut s'occuper de ça.

Temps pris : 1 h