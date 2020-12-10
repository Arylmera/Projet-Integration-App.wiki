# Tests et choix des tests

Les tests ont été effectué avec le framework JEST. C'est le framework le plus utilisé pour les tests en react native et il est déjà installé et prêt à fonctionner lors de la création d'un projet react native sur l'IDE WebStorm. Pour réalisé les tests il a fallu faire un mock (une copie fonctionnelle) du store, du storage ainsi que de la navigation.

### Différents tests ont été réalisés

- des tests par snapshot pour vérifier si le render s'effectue sans crash et également pour vérifier qu'il n'y ai pas eu de changement non volontaire dasn le render des components au fil du temps.

![](https://github.com/Arylmera/Projet-Integration-App/blob/Profil/Images/Tests/snapshot.png)

- des tests sur les fonctions et l'utilisation des components ainsi que des test sur la présence de tous les éléments désirés sur une vue.

![](https://github.com/Arylmera/Projet-Integration-App/blob/test/Images/screen%20tests/test1.PNG)

![](https://github.com/Arylmera/Projet-Integration-App/blob/test/Images/screen%20tests/test2.PNG)

![](https://github.com/Arylmera/Projet-Integration-App/blob/test/Images/screen%20tests/test3.PNG)

### Résultat de nos tests (npm test)

![](https://github.com/Arylmera/Projet-Integration-App/blob/Profil/Images/Tests/resultatTests.png)

### Test coverage
[rapport complet](https://github.com/Arylmera/Projet-Integration-App/blob/Profil/MenuraTest/coverage/lcov-report/index.html)

![](https://github.com/Arylmera/Projet-Integration-App/blob/Profil/Images/Tests/coverage.png)
