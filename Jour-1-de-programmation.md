*Date*: 13/11/2025

https://chatgpt.com/share/6915aa93-82b0-8007-b273-5ffafc9fa58d

J'ai commencé en demandant à ChatGPT dans Firefox comment monter en compétences rapidement sur l'utilisation de l'IA dans mes projets de code.

Le lien ci-dessus me donne la réponse.

J'ai noté que ChatGPT propose surtout lui-même, mais une deuxième recherche avec l'IA de Brave Browser m'a donné une réponse différente en suggérant Microsoft Copilot intégré avec OpenAI Codex comme extension de VSCode mais aussi Claude AI.

Pour revenir au prompt ChatGPT, en allant un peu plus loin, il m'a proposé deux plans que j'ai demandés : le premier pour faire un petit projet comprenant l'IA en une semaine et l'autre pour monter en compétences sur quatre semaines avec des ressources que je peux utiliser. Il m'a proposé un premier petit projet, mais avec une version pro de ChatGPT.

Je ne suis pas sûre sur quel outil IA je vais utiliser pour tous mes projets persos (ni pro) alors j'ai demandé trois nouveaux projets et j'ai le plan du premier, qui est un projet pour utiliser une IA pour expliquer aux utilisateurs la documentation technique.

Il a pondu : la structure des fichiers et des dossiers, l'utilisation de NestJS et Node. Un microfront avec Vue.js.

C'est assez clair comme résultat sauf la partie API key d'OpenAPI qu'il ne faut pas pusher sur un repo GitHub/Gitlab en ligne ! La gestion des secrets n'est pas bonne. Si non le reste est très correct comme qualité de code. Cela reste très simple !

J'ai demandé la même question à Leo AI de Brave, mais j'ai eu une réponse différente. Elle avait proposé Cursor, Qodo, et GitHub Copilot.

---
J'ai regardé le site de Cursor alors j'ai installé Cursor sur mon ordinateur de travail parce qu'il peut être utilisé avec n'importe quel IA dont ChatGPT si je veux avancer sur les projets que ChatGPT a proposés. J'aime bien l'idée éventuellement d'avoir plusieurs agents ouverts en même temps si je paie.

----
J'ai commencé à coder un projet avec Cursor.

Je suis intéressée par les algorithmes de 'bin-packing' alors j'ai posé la question à Cursor (avec tous les agents cochés).

Prompts que j'ai utilisés... je voulais tout simplement regarder la réponse de Cursor à une question très simple : `"How can I make a small and simple Node.js Express.js project to show three different bin-packing algorithms?"`

Je n'ai pas précisé les algorithms à adopter ni ce que je voulais comme input ni output. Je voulais voir sa première réponse à une question assez floue. J'étais étonnée par une réponse vraiment complète pour un petit projet simple même avec un petit front simple en JS ! L'agent a pensé tout de suite aux inputs et outputs que je n'ai pas précisés : sûrement on veut donne une liste de chiffres (des entiers) et une capacité à chaque "bin". Il a proposé un output avec trois algorithmes différents (des exemples simples) avec un calcul de l'efficacité de chaque algorithme.

Je voulais échanger un des algorithmes utilisés : BestFit à NextFit.
`"Please change best-fit to next-fit"`. L'agent a mis à jour le fichier d'algorithmes en remplaçant la fonction pour BestFit avec la fonction pour NextFit.

J'ai demandé à l'agent de traduire ces propositions en TypeScript.
`"Please translate files into TypeScript"`
L'agent a traduit tous les fichiers JS en TS et a proposé un fichier de configuration simple tsconfig.json. Il a même proposé un `tsconfig.json` séparé pour le petit front-end.

J'ai aussi utilisé l'agent pour débugger une ou deux petites erreurs.
La première était une erreur d'exportation dans un fichier. J'ai demandé à l'agent de le réparer et de m'expliquer clairement ce qu'était l'erreur : l'agent m'a répondu qu'il n'y avait pas de 'export' dans le fichier depuis lequel j'essayais d'exporter la fonction et j'ai corrigé avec un 'tab'

La deuxième était une erreur de configuration avec le `tsconfig.json` (parce que j'ai modifié l'architecture des fichiers et des dossiers). L'agent m'a proposé un chemin à rajouter pour que TypeScript compiler arrive à trouver les bons fichiers à compiler.
```
Specified 'include' paths were '[\"*.ts\"]' and 'exclude' paths were '[\"node_modules\",\"dist\",\"public\"
```

Qualité de code fournie : 80%
Correction des bugs : 100%

Ce que j'ai dû changer : la structure des dossiers et des fichiers mais c'est normal parce que je n'ai pas proposé un contexte à l'agent ; les noms des variables ce qui est normal parce que l'agent n'a aucune connaissance sur le style de code à adopter (aucune règle), je ne suis pas sûre sur sa proposition sur le calcul de l'efficacité des algorithmes parce qu'il a fait une bidouille avec des strings... à regarder

Temps pris : 1 heure

Ce que j'ai apprécie : Cursor est très, très pratique et en une heure j'avais déjà le squelette d'un petit projet sympa qui m'aurait pris une demie journée à faire. Je peux voir l'IA comme un grand débloqueur de créativité aussi tant qu'on reste maître de ses idées et de son code. 

Ce que j'ai apprécié un peu moins : il y avait quelques raccourcis dans le code qui ne suivent pas les bonnes pratiques de code facile à relire mais ce n'était pas super méchant. Par contre, je ne suis pas convaincue pas la solution du calcul de l'efficacité. 

Ce qui m'a étonnée : c'est clair que l'IA réfléchi comme un ordinateur alors sa façon de résoudre des problèmes est différente comparée à un être humain. J'ai beaucoup aimé voir une autre façon de faire alors c'est toujours rafraîchissant.



