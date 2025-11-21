*Date*: 14/11/2025

J'ai continué sur mon petit projet basé sur les bin-packing. J'ai relu de près les algorithmes et j'ai corrigé les noms des variables pour rendre le code plus lisible.

J'ai demandé à l'agent s'il pouvait me proposer un alternatif à un des algorithmes avec un `while` à la place d'un `for`mais je n'ai pas aimé le résultat alors je ne l'ai pas adopté. J'ai noté que l'agent demande si on garde la modification ou pas.

`"can we improve on this by making a while loop instead of the for loop?@firstFit.ts (16-29)"`

J'ai relu le fichier server.ts utilisé comme point d'entrée à l'application back-end. J'ai noté qu'il n'y avait pas de cas pour l'erreur alors j'ai demandé à l'agent : 

`"Please add an error catcher to server.ts file" ce qu'il a fait de suite et j'ai accepté son changement.`

J'ai noté qu'il aime bien insérer des strings directement dans le champ concerné. J'ai modifié les strings en enum JS (Object.freeze) que Cursor m'a proposé automatiquement et que j'ai pu compléter avec un tab. J'ai pu remplacer les endroits dans le code (trois fichiers en tout) où on en avait besoin avec des tabs.

Temps de code : 1h (la majorité du temps était pris par moi-même pour relire et réfléchir au code généré).

---

J'ai eu deux petits soucis : j'ai noté que Cursor n'accepte pas exactement les mêmes raccourcis que VSCode, ce qui est un peu pénible. J'ai dû faire quelques rattrapages sur VSCode même mais rien de méchant.

J'ai perdu l'historique de ma conversation d'hier avec l'agent, alors j'ai dû la chercher directement dans la base de données. Je ne sais pas pourquoi elle est disparue : quelque chose à creuser.

Il faut regarder dans `HOME/.config/Cursor/User/workspaceStorage/` sur Linux.