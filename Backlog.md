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

Le boîtier électronique (type Raspberry Pi) doit être capable grâce à un système de captation de son (type micro externe) d’enregistrer les sont ambiant et de pouvoir faire un traitement de signal sur la bande sonore dans le but de transférer à l’application le résultat des différentes espèces captées.

Acceptation
----------

- Étant donné que mon capteur est allumé et opérationnel, il capte les songs ambiants et effectue un traitement de signal sur ceux-ci.
- Étant donné qu’un traitement de signal a été effectué sur la bande sonore, je capteur est en mesure de fournir des données exploitable par une app des différentes espèces captées.

Tâches techniques
----------

A définir ...

`Florent Janssens ` 

</details>

----------
#### `US3` En tant qu'utilisateur je dois pouvoir me connecter a mon capteur.
<details>
<summary> Detail </summary>

Description
----------

Le boîtier électronique (type Raspberry Pi) doit me permettre de me connecter á mon capteur (type micro externe) pour pouvoir en utiliser les données.

Acceptation
----------

- Etant donné que je veux veux traiter les signaux que mon capteur récupère, je dois pouvoir me connecter á celui-ci.
- Etant donné que mon capteur est connecté, je dois pouvoir communiquer avec celui-ci

Tâches techniques
----------
A définir ...

`Cornil Jean` 

</details>

----------
#### `US4` En tant qu'utilisateur j'ai accès à ma page historique contenant mes données.
<details>
<summary> Detail </summary>

Description
----------

En cliquant sur l'icone historique en bas de l’application dans la bar de navigation tout à  gauche , l'utilisateur est redirigé sur une page historique. Sur cette page, l'utilisateur auras la possibilité de voir les différentes espèces captées récemment et d'avoir un historique sur ces dernières. 
Dans l’historique des espèces captées , le nom de l’oiseau, une photo et une brève description de celui-ci devra lui être présenté.
En cliquant sur le résultat de la recherche, l’utilisateur est redirigé sur une page présentant plus d’informations sur cette espèce.
Sur cette page, il aura accès à une plus grande photo, le nom de l’oiseau en français, le nom en latin et une plus longue description de celui-ci.

Acceptation
----------

- Étant donné que j'ai plusieurs espèces d'oiseaux captées, je dois pouvoir avoir un historique de ces dernières.

Tâches techniques
----------

- boite rectangulaire affichant l'historique des espèces captées 
- flèche en haut à gauche pour un retour en arrière dans la navigation

`Florent Janssens` 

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

En cliquant sur l'icone de profil en haut à droite de l'interface,
l'utilisateur est redirigé sur une page de connexion. En dessous du bouton de connexion et des champs texte de l'email et du mot de passe un lien est disponible pour la création d'un nouveau profil. En cliquant sur celui-ci je suis dirigé sur une page de création de profil me demandant de renseigner dans différents champs texte un email, un mot de passe, un prénom et un nom. Un bouton inscription est disponible en bas de la page pour valider les informations et créer un compte lié à l'adresse email de l'utilisateur.
Une flèche en haut à gauche permet le retour en arrière à tout moment.

Acceptation
----------
- Etant donné que j'ai fourni les informations nécessaires et qu'aucun compte lié à cette adresse email existe lorsque je valide l'inscription alors je redirigé vers ma page profil et mon compte utilisateur est créé.
- Etant donné que j'ai fourni les informations nécessaires mais que l'adresse email est déjà liée à un compte alors la page se rafraichi et je suis invité à entrer à nouveau des informations valables pour la création d'un nouveau compte.

Tâches techniques
----------
- Création du formulaire avec les champs texte (nom, prénom, email, mot de passe) et le bouton inscription
- flèche en haut à gauche pour un retour en arrière dans la navigation

`Crenier Amaury`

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

En cliquant sur l'icone de recherche en bas de l’application dans la bar de navigation,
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
#### `US11` En tant qu'utilisateur je peux accéder aux détails d'un oiseau.
<details>
<summary> Detail </summary>

Description
----------
Lorsque l'utilisateur ouvre son application il tombe sur la page d'historique qui lui indique tous les oiseaux que son capteur a entendu/détecté. Il peut à partir de là, cliquer sur un des oiseaux présent dans cette page. Cette action redirigera l'utilisateur vers une page où il y aura une plus ample description de l'oiseau, une photo de meilleure qualité, son nom en français, en latin, des anecdotes et tips sur cette espèce. Ainsi que des conseils pour mieux vivre avec et aider cette espèce. Cette page sera aussi accessible depuis la menu de recherche comme décrit dans la User Stories 10.

Acceptation
----------
- Etant donné que l'application est assez de ressources pour en faire une belle description. Claire et complète sans surcharger l'utilisateur d'informations inutiles.
- Etant donné que l'espèce dont l'utilisateur désir avoir de plus ample information existe dans l'application.

Tâches techniques
----------
- Page claire et correctement structurée. 
- photo assez grande que pour voir les particularité physique ou du plumage de l'oiseau.
- Page séparé en plusieurs partie afin que l'utilisateur sache toujours de quel sujet de l'oiseau l'application parle.
- Flèche en haut à gauche pour un retour en arrière dans la navigation.
- Flèche en haut à gauche pour un retour en arrière dans l'historique.

`Antoine Grégoire` 

</details>

----------
#### `US12` En tant qu'utilisateur je peux obtenir des Tips sur les oiseaux.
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
#### `US13` En tant qu'utilisateur je peux voir un résumé de mes données.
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
#### `US14` En tant qu'utilisateur je souhaite pouvoir personnaliser mon capteur.
<details>
<summary> Detail </summary>

Description
----------
Lorsque l'utilisateur ouvre l'application, il perçoit en bas de celle-ci une bar de navigation avec à sa droite un onglet paramètre symboliser par un engrenage en dessous du quel est écrit le mot paramètre. Lorsque l'utilisateur clique dessus il est redirigé vers une page contenant un rectangle par capteur synchronisé avec le téléphone avec un nom, un sous-titre, une image, un bouton éditer et un bouton pour définir l'image de ce rectangle. Ces rectangles se trouveront dans la moitié supérieur de l'écran. Dans la moitié inferieur de l'écran se trouveront différents boutons switchs autorisant ou non différentes choses tels que par exemple le partage de données avec d'autres utilisateurs qui pourraient captés le boitier.

Acceptation
----------
- Etant donné que l'utilisateur à bien en sa possession au moins un boitier.
- Etant donné que l'utilisateur est bien connecter au boitier lorsque il veut effectuer des modification effective sur le boitier.

Tâches techniques
----------
- Faire en sorte que le boitier à chaque connexion avec le téléphone se synchronise bien sur les mise à jour des ces données par l'utilisateur.
- l'application doit avoir accès à la caméra et à la galerie du téléphone pour changer la photo de profil du boitier.
- Mise en place des Boutons switchs
- Mise en place des rectangles à l'écran pour chaque boitiers différents
- Mise en place du nom du boitier dans le rectangle correspondant et affichage.
- Mise en place du sous-titre du boitier dans le rectangle correspondant et affichage.
- Mise en place des boutons de modification de nom et d'image pour chaque rectangle et affichage.
- Mise en place de la photo de profil dans le rectangle correspondant et affichage.
- Flèche en haut à gauche pour un retour en arrière dans l'application.

`Antoine Grégoire` 

</details>

----------
#### `US15` En tant qu'utilisateur je veux pourvoir récupérer mon profil si il est perdu.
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
#### `US16` En tant qu'utilisateur je dois pouvoir liée un ou plusieurs capteurs a mon application.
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
#### `US17` En tant qu'utilisateur je peux accéder aux informations depuis le web.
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

#### `TS0` En tant qu'utilisateur je peux naviguer dans mon application.
<details>
<summary> Detail </summary>

Description
----------
Lorsque je suis sur mon application, je suis en mesure de me déplacer sur chacune des pages voulues par des click sur des boutons de navigation

Acceptation
----------

- Etant donnée que j'ouvre mon application, je vois les accès
- Etant donnée que je click sur un bouton je change de page

Tâches techniques
----------

- Mise en place du corps de l'application
- Mise en place des différentes vues
- Mise en place de la navigation entre les vues

`Lemer Guillaume` 

</details>

1. Base de données
2. API
3. Capteur
4. Traitement des signaux

