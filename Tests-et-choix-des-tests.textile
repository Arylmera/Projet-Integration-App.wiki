# Tests et choix des tests

Les tests ont été effectué avec le frameworks JEST. Un type de test effectué est le test par matchers communs. Qui est la façon la plus simple de tester une égalité commune. comme dans l'exemple si dessous on l'on test la function de connexion par email. donc ce test fonctionne de la façon suivante. Il récupère la valeur du component email ici qui se présente sous le nom de "_emailTextInputChanged" avec la valeur "Gregoire@gmail". Nous pouvons donc facilement à l'aide de cette fonction traiter et tester tous les autres champs à remplir lors de la connexion.

Ensuite Nous avons aussi tester le style des props grâce à la fonction suivante. Ici nous testons la couleur du props ayant l'id 'text'. Pour que le test soit valider il faut que la couleur annoncer dans le test soit la même que celle du props en l'occurrence rouge dans ce cas ci. A l'aide de ce type de test on peut facilement tester toutes les propriété de nos props en changent très peu de choses. 

Enfin nous avons aussi tester l'inégalité dans nos tests. Afin d'être sur que notre programme prenait bien en compte le fait d'une égalité ou non. Dans ce cas si nous testons que le programme reconnait bien qu'il y a une différence entre le mot 'mésange' et le mot 'moineau'.



