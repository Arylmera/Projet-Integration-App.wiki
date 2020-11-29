# Consignes

Une analyse de la mise en pratique de Scrum et du travail d’équipe : Qu’est-ce
qui vous a le plus aidé, qu’est ce qui a posé problème, comment a évolué la
capacité du groupe, comment les différents rôles ont été tenus, etc. Cette section
sera typiquement sous la responsabilité du ou des étudiants qui ont tenu le rôle
de Scrum Master durant le projet.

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

# Rôles : 

- <u>Product Owner</u> : Crenier Amaury<br>
- <u>Scrum Master</u> : Changement à chaque sprint