# Versioning

### Utilisation du workflow [GitFlow](https://www.atlassian.com/fr/git/tutorials/comparing-workflows/gitflow-workflow#:~:text=Le%20workflow%20Gitflow%20global%20est,cr%C3%A9%C3%A9es%20%C3%A0%20partir%20de%20develop%20.)

Le workflow Gitflow global est le suivant : 

- Une branche de développement (develop) est créée à partir de master.
- Une branche de version (release) est créée à partir de develop.
- Les branches de fonctionnalité (feature) sont créées à partir de develop.
- Lorsqu'une branche de fonctionnalité (feature) est terminée, elle est mergée dans la branche de développement (develop).
- Lorsque la branche de version (release) est terminée, elle est mergée dans les branches de développement (develop) et principale (master).
- Si un problème est identifié dans la branche principale (master), une branche de maintenance (hotfix) est créée à partir de master.
- Une fois la branche de maintenance (hotfix) terminée, elle est mergée dans les branches de développement (develop) et principale (master).

# Rôles

- <u>Product Owner</u> : Crenier Amaury<br>
- <u>Scrum Master</u> : Changement à chaque sprint

# Mise en pratique Scrum

Chaque sprint à commencé par un sprint planning pendant lequel on a défini le travail à réaliser en priorité. On a attribué à chaque tâche technique ou user story un nombre de points suivant le suite de Fibonacci (3, 5, 8, 13, 21) pour estimer le temps nécessaire au développement de cette tâche. Après cela, on séparait le travail entre nous.

En milieu de sprint, nous profitions du coaching pour réaliser une réunion de mi-sprint afin de déterminer l'avancement des tâches et communiquer entre nous au sujet d'un éventuel problème technique ou d'un difficulté dans le développement.

En fin de sprint, nous avons réalisé une sprint review afin de lister l'avancement et de faire un petit bilan de l'état du projet ainsi que du fonctionnement du groupe.

# Difficultés

Il n'a pas toujours été évident de faire fonctionner notre groupe selon la méthode scrum de manière efficace car nous manquons simplement d'expérience dans cette manière de fonctionner. Il n'est pas facile d'attribuer des points aux tâches à réaliser tant nous ne savons pas toujours l'ampleur des recherches à effectuer pour apprendre les éventuels nouveaux concepts mais également par la différence de connaissance ou de motivation entre les étudiants en fonction des affinités pour certains cours ou du temps à consacrer au projet. Sortir du cadre scolaire pour se mettre dans la tête d'un professionnel n'est pas forcément facile et donc prendre les réunions scrum au sérieux est un certain challenge.
