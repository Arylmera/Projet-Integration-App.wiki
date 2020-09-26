# Users stories : 

#### `US1` En tant qu'utilisateur j'ai accès à une page d'accueil au démarrage de l'application.
<details>
<summary> Detail </summary>

Description
----------

Lors du lancement de l'application, l'utilisateur arrive sur la page de ces statistiques.
Il possède un menu en bas de son écran lui permettant de naviguer vers les pages : 
- Statistiques
- Recherche
- Historique
- Tips
- Pramètres

par simple click sur leurs icônes respectives.
De plus, en haut de son écran, son icône se profile et affiché 
( ou une icône temporaire dans le cas contraire) lui permettant par click sur celui-ci d'arriver sur la page se sont profilé.

Acceptation
----------

- Étant donnée que je lance mon application, j'arrive directement sur la page statistique.
- Étant donnée que j'ai click sur une icône, je suis redirigé vers sa page.
- Étant donnée que je click sur mon profil, j'arrive sur la page de mon profil.

Tâches techniques
----------
- Mise en place des différentes vues pour chacune des pages
- Mise en place de la navigation inter-page
- Mise en place d'un menu en bas d'application
- Mise en place d'une bannière en haut d'application

`Lemer Guillaume`

</details>

----------
#### `US2` En tant qu'utilisateur je possède un capteur qui enregistre le chant des oiseaux.
<details>
<summary> Detail </summary>

Description
----------

Acceptation
----------

Tâches techniques
----------

`auteur de la us` 

</details>

----------
#### `US3` En tant qu'utilisateur je dois pouvoir me connecter a mon capteur.
<details>
<summary> Detail </summary>

Description
----------

Acceptation
----------

Tâches techniques
----------

`auteur de la us` 

</details>

----------
#### `US4` En tant qu'utilisateur j'ai accès à ma page historique contenant mes données.
<details>
<summary> Detail </summary>

Description
----------

Acceptation
----------

Tâches techniques
----------

`auteur de la us` 

</details>

----------
#### `US5` En tant qu'utilisateur je veux avoir un onglet pour accéder a mon profil.
<details>
<summary> Detail </summary>

Description
----------

Quand je click sur mon icône de profil, je veux pouvoir accéder à la page de mon profil.

Reprenant mon image de profil,mon nom d'utilisateur et mes informations personnelles que j'ai de la rentrée lors de mon inscription.

Acceptation
----------
- Étant donné que je suis sur mon profil, je vois mon image de profil
- Étant donné que je suis sur mon profil, je vois mon nom d'utilisateur
- Étant donné que je suis sur mon profil, je vois mes informations

Tâches techniques
----------
- Mise en place de la page se profil
- Mise en place d'une image de profile
- Mise en place des champs textes

`Lemer Guillaume`

</details>

----------
#### `US6` En tant qu'utilisateur je dois pouvoir créer un profil.
<details>
<summary> Detail </summary>

Description
----------

Acceptation
----------

Tâches techniques
----------

`auteur de la us`

</details>

----------
#### `US7` En tant qu'utilisateur je veux pouvoir me connecter dans mon application.
<details>
<summary> Detail </summary>

Description
----------
En cliquant sur l'icone de profil en haut à droite de l'interface,
l'utilisateur est redirigé sur une page de connexion qui l'invite à entrer son adresse email 
et son mot de passe et à cliquer sur le bouton connexion afin d'être connecté avec son profil à l'application.
En dessous du bouton un lien est disponible pour la création d'un nouveau profil.
Une flèche en haut à gauche permet le retour en arrière à tout moment.
    
Acceptation
----------
- Etant donné que mon adresse email et mon mot de passe sont validés lorsque que je clique sur le bouton connexion alors je suis redirigé sur la page de profil.
- Etant donné que mon adresse mail et/ou mon mot de passe ne sont pas validés lorsque je clique sur le bouton connexion alors la page est rafraichie et je suis invité à entrer à nouveau mes informations.
- Etant donné que je n'ai pas de profil lorsque je clique sur le bouton de création d'un nouveau profil alors je suis redirigé vers la page d'inscription.
    
Tâches techniques
----------
- formulaire de connexion avec deux champs texte (email et mot de passe) et un bouton (connexion) liè à un appel sur l'API
- lien de redirection vers la page de création de profil
- flèche en haut à gauche pour un retour en arrière dans la navigation

`Crenier Amaury` 

</details>

----------
#### `US8` En tant qu'utilisateur je veux pourvoir modifier mon profil.
<details>
<summary> Detail </summary>   

Description
----------

Acceptation
----------

Tâches techniques
----------

`auteur de la us` 

</details>

----------
#### `US9` En tant qu'utilisateur j'ai accès sur la page paramètres aux info de mon capteur.
<details>
<summary> Detail </summary>

Description
----------

Acceptation
----------

Tâches techniques
----------

`auteur de la us` 

</details>

----------
#### `US10` En tant qu'utilisateur je peux exécuter une recherche sur les oiseaux.
<details>
<summary> Detail </summary>

Description
----------

Acceptation
----------

Tâches techniques
----------

`auteur de la us` 

</details>

----------
#### `US11` En tant qu'utilisateur je dois avoir accès à un champs de recherche sur les oiseaux.
<details>
<summary> Detail </summary>

Description
----------

En cliquant sur l'icone de recherche en bas de l’application dans la bar de navigation tout à  gauche ,
l'utilisateur est redirigé sur une page de recherche qui l'invite à entrer un mot clé qui correspond au nom de l’espèce.
En dessous de ce champ de recherche, nous avons les résultats correspondant à la recherche présenté l’une à la suite de l’autre dans le cas ou l’utilisateur recherche avec un nom commun à plusieurs espèces différentes.

Si l’utilisateur recherche une espèce en tapant l’entièreté du nom de celle-ci , alors aucun ou un seul résultat lui sera proposé en fonction de l’existence ou non de cette espèce d’oiseau.
Pour chaque résultat, le nom de l’oiseau, une photo et une brève description de celui-ci devra lui être présenté.

En cliquant sur le résultat de la recherche, l’utilisateur est redirigé sur une page présentant plus d’informations sur cette espèce.
Sur cette page, il aura accès à une plus grande photo, le nom de l’oiseau en français, le nom en latin et une plus longue description de celui-ci.

Acceptation
----------

- Etant donné que le nom de l’espèce écris dans le champs de recherche correspond bien à une espèce existante, alors le/les résultats sont affichés sur cette page.
- Etant donné que le nom de l’espèce écris dans le champs de recherche ne correspond à aucun résultat, alors aucun résultat n’est affiché sur la page.

Tâches techniques
----------

- Champs text de recherche liè à un appel sur l'API
- Boite rectangulaire affichant les résultat de la recherche
- Flèche en haut à gauche pour un retour en arrière dans la navigation

`Janssens Florent` 

</details>

----------
#### `US12` En tant qu'utilisateur je peux accéder les détails d'un oiseau.
<details>
<summary> Detail </summary>

Description
----------

Acceptation
----------

Tâches techniques
----------

`auteur de la us` 

</details>

----------
#### `US14` En tant qu'utilisateur je peux obtenir des Tips sur les oiseaux.
<details>
<summary> Detail </summary>

Description
----------

Acceptation
----------

Tâches techniques
----------

`auteur de la us` 

</details>

----------
#### `US15` En tant qu'utilisateur je peux voir un résumé de mes données.
<details>
<summary> Detail </summary>

Description
----------

Acceptation
----------

Tâches techniques
----------

`auteur de la us` 

</details>

----------
#### `US16` En tant qu'utilisateur je souhaite pouvoir personnaliser mon capteur.
<details>
<summary> Detail </summary>

Description
----------

Acceptation
----------

Tâches techniques
----------

`auteur de la us` 

</details>

----------
#### `US17` En tant qu'utilisateur je veux pourvoir récupérer mon profil si il est perdu.
<details>
<summary> Detail </summary>   

Description
----------

Acceptation
----------

Tâches techniques
----------

`auteur de la us` 

</details>

----------
#### `US18` En tant qu'utilisateur je dois pouvoir liée un ou plusieurs capteurs a mon application.
<details> 
<summary> Detail </summary>

Description
----------

Acceptation
----------

Tâches techniques
----------

`auteur de la us` 

</details>

----------
#### `US19` En tant qu'utilisateur je peux accéder aux informations depuis le web.
<details>
<summary> Detail </summary>

Description
----------

Acceptation
----------

Tâches techniques
----------

`auteur de la us` 

</details>

----------
# Technical stories : 
1. Base de données
2. API
3. Capteur
4. Traitement des signaux

