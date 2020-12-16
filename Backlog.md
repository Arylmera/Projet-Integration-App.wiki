# Users stories : 

#### `US1` En tant qu'utilisateur j'ai accès à une page d'accueil au démarrage de l'application.
<details>
<summary> Detail </summary>

Description
----------

Lors du lancement de l'application, et que l'utilisateur est connecté l'utilisateur arrive sur la page de ses statistiques.
Elle possède un menu en bas de son écran lui permettant de naviguer vers les pages : 

- Statistiques
- Recherche
- Historique
- Tips
- Paramètres

par un simple clic sur leur icône respective.
Chacun de ces liens possèdent un icône représentatif de cette page ainsi que le nom de la page vers lequel il redirige.
La couleur de la barre inférieure est en inversée lorsque l'utilisateur ce trouve sur la dite page, afin d'avoir une représentation visuelle de sa position dans l'application.

De plus, en haut à droite de son écran, son icône de profil est affichée dans la bar supérieur de l'application
(ou une icône temporaire dans le cas contraire) lui permettant par un clique sur celle-ci d'arriver sur la page de son profil.

Prérequis
---------
- mise en place des vues temporaires pour chaque bouton de bas de page
- mise en place de la vue temporaire du profile

Acceptation
----------

- Étant donnée que je lance mon application, j'arrive directement sur la page de connexion.
- Étant donnée que j'ai cliqué sur une icône, je suis redirigé vers sa page.
- Étant donnée que je clique sur mon profil, j'arrive sur la page de mon profil.
- Quand je suis sur une page, la couleur de son bouton s'inverse

Tâches techniques
----------
- Mise en place des différentes vues pour chacune des pages
- Mise en place de la navigation inter-page
- Mise en place d'un menu en bas d'application
- Mise en place d'une bannière en haut d'application

remarque: La navigation ce fera grâce a "React-Navigationn V5" et sera implémenté pour toute l'application.
Dans le cas ou l'utilisateur n'est pas connecté il est directement rediriger la page de connexion.

(Le contenu des vues sont gérer dans les US qui leurs sont associées)

Liens
----------
[maquette dans Trello](https://trello.com/c/nYrDYgjk/7-us1-accueil-application-sprint-1-8-points)

`Lemer Guillaume`

</details>

----------
#### `US2` En tant qu'utilisateur je possède un capteur qui enregistre le chant des oiseaux.
<details>
<summary> Detail </summary>

Description
----------

Le boîtier électronique (type Raspberry Pi) doit être capable grâce à un système de captation du son (type micro externe) d’enregistrer les sons ambiants et de pouvoir faire un traitement de signal sur la bande sonore dans le but de transférer à l’application le résultat des différentes espèces d'oiseaux captées.

Acceptation
----------

- Étant donné que mon capteur est allumé et opérationnel, il capte les sons ambiants et effectue un traitement de signal sur ceux-ci.
- Étant donné qu’un traitement de signal a été effectué sur la bande sonore, le capteur est en mesure de fournir des données exploitables par une app des différentes espèces captées.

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

Lorsque l'utilisateur met en place un capteur il doit pouvoir le lier à son application et donc à son compte utilisateur.

Acceptation
----------
- Etant donné que mon capteur est allumé lorsque je le lie à mon application alors le capteur apparait dans la catégorie mes capteurs de la page paramètres.
- Etant donné que mon capteur est lié à l'utilisateur alors l'application peut recevoir les données de celui-ci.

Tâches techniques
----------
- Communication entre le capteur et l'application

`Cornil Jean` 

</details>

----------
#### `US4` En tant qu'utilisateur j'ai accès à ma page historique contenant mes données.
<details>
<summary> Detail </summary>

Description
----------

En cliquant sur l'icone historique en bas de l’application dans la barre de navigation, l'utilisateur est redirigé sur une page historique. Sur cette page, l'utilisateur aura la possibilité de voir les différentes espèces captées récemment et d'avoir un historique sur ces dernières. 
Dans l’historique des espèces captées le nom de l’oiseau, la date ainsi que la position géographiquesont renseignés.
En cliquant sur le résultat de la recherche, l’utilisateur est redirigé sur une page présentant plus d’informations sur l'espèce selectionnée via la page de détails des oiseaux.

Acceptation
----------
- Étant donné que mon capteur a enregistré des oiseaux lorsque je me rend sur la page historique alors une liste s'affiche avec le résultat de détection d'oiseau du capteur.

Tâches techniques
----------

- Liste ordonnée par date présentant l'historique
- Flèche en haut à gauche pour un retour en arrière dans la navigation

Liens
----------
- Profile mis en place

`Florent Janssens` 

</details>

----------
#### `US5` En tant qu'utilisateur je veux avoir un onglet pour accéder a mon profil.
<details>
<summary> Detail </summary>

Description
----------

Quand je clique sur mon icône de profil, je veux pouvoir accéder à la page de mon profil reprenant mon image de profil, mon nom d'utilisateur et mes informations personnelles que j'ai rentré lors de mon inscription. Ainsi que la possibilité de me déconnecter ou de modifier mes informations personnelles.

Acceptation
----------
- Étant donné que je suis sur mon profil, je vois mon image de profil
- Étant donné que je suis sur mon profil, je vois mon nom d'utilisateur
- Étant donné que je suis sur mon profil, je vois mes informations
- Étant donné que je suis sur mon profil, je vois un bouton pour me déconnecter
- Étant donné que je suis sur mon profil, je vois un bouton pour changer mes informations

Tâches techniques
----------
- Mise en place de la page se profil
- Mise en place d'une image de profile
- Mise en place des champs textes
- Mise en place de la page de déconnection
- Mise en place de la page de modification des informations personnelles

Liens
----------
- Interface mise en place
- Profile mis en place
- DB mise en place
- Gestion Profiles dans la DB
- Gestion des Comptes dans la DB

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
En démarrant l'application, après un écran de chargement, l'utilisateur arrive sur une page de connexion s'il ne s'est pas déjà connecté auparavant. La page possède deux champs texte permettant de renseigner l'email et le mot de passe. Ensuite, 3 boutons sont positionnés sous les champs texte. Premièrement, un bouton connexion permettant de se connecter si les informations données sont exactes et qu'un compte utilisateur existe pour cette adresse mail. Deuxièmement, un bouton inscription qui redirige sur la page d'inscription. Enfin, un bouton "mot de pass oublié ?" qui nous redirige vers une page de reset du mot de passe. 
La page de connexion est aussi accessible si un utilisateur connecté se déconnecte via le bouton déconnexion de la page de profil ou si l'utilisateur se connecte à partir d'un autre appareil avec lequel il ne s'est pas encore connecté ou depuis trop longtemps.
Les bordures des champs texte sont claires et se foncent lorsque l'utilisateur sélectionne le champ en question.
Lorsqu'une erreur intervient (par exemple un utilisateur non existant), alors les bordures des champs texte deviennent rouge et un message indiquant l'erreur est affiché en dessous.
    
Acceptation
----------
- Etant donné que mon adresse email et mon mot de passe sont validés lorsque que je clique sur le bouton connexion alors je suis connecté et redirigé sur la page de statistiques.
- Etant donné que mon adresse mail et/ou mon mot de passe ne sont pas validés lorsque je clique sur le bouton connexion alors les bordures sont rouge et un message me signale l'erreur. Je peux alors corriger les informations fournies.
- Etant donné que je clique sur le bouton de création d'un nouveau profil alors je suis redirigé vers la page d'inscription.
- Etant donné que j'ai un profil mais que je ne connais plus mon mot de passe au moment de me connecter lorsque je clique sur le lien "mot de passe oublié ?" alors je suis redirigé sur la page de reset du mot de passe.
    
Tâches techniques
----------
- le nom du component est connexionProfilView
- la connexion se fait avec un appel (onPress) à une méthode de connexion avec email et mot de passe provenant de la librairie de firebase authentifcation (import firebase from 'firebase').
- lien de redirection vers la page de création de profil (redirection sur le component inscriptionProfilView)
- lien vers "mot de passe oublié" redirigant sur la page de reset du mot de passe (redirection sur le component ResetPasswordProfilView)
- le champ de mot de passe permet une saise discrète et les caractères sont remplacés par des points noir à l'exception du dernier pour que le mot de passe ne soit pas visible directement.
- Lors de la selection du champ email, le clavier se met en mode email (keyboardType="email-address")
- Les erreurs générées par firebase lors de l'action sur le bouton de connexion sont transmise à l'utilisateur via un message de même couleur que les bordures d'erreur (#c20000).
- de base les bordures des TextInput sont claires (#b8b8b8), une fois selectionnée par l'action onFocus elle se foncent (#000000) et redeviennent claires  avec l'action onBlur (#b8b8b8).

[lien vers la maquette dans Trello](https://trello.com/c/qGg8aM5j/26-us7-connexion-applicationsprint-3-13-points)

`Crenier Amaury` 

</details>

----------
#### `US8` En tant qu'utilisateur je veux pourvoir modifier mon profil.
<details>
<summary> Detail </summary>   

Description
----------

Sur la page profil je peux modifier les informations liée à mon compte utilisateur tel que mon mot de passe, ma photo de profil, mon adresse email, ...

Acceptation
----------

Tâches techniques
----------

`Crenier Amaury` 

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

En cliquant sur l'icone de recherche en bas de l’application dans la barre de navigation,
l'utilisateur est redirigé sur une page de recherche qui l'invite à entrer un mot clé qui correspond au nom de l’espèce.
En dessous de ce champ de recherche, nous avons les résultats correspondant à la recherche présentés l’un à la suite de l’autre dans le cas où l’utilisateur recherche avec un nom commun à plusieurs espèces différentes.

Si l’utilisateur recherche une espèce en entrant l’entièreté du nom de celle-ci , alors aucun ou un seul résultat lui sera proposé en fonction de l’existence ou non de cette espèce d’oiseau.
Pour chaque résultat, le nom de l’oiseau m'est affiché.

En cliquant sur le résultat de la recherche, l’utilisateur est redirigé sur une page présentant plus d’informations sur cette espèce.

Acceptation
----------
- Etant donné que le nom de l’espèce écrit dans le champ de recherche correspond bien à une espèce existante, alors le ou les résultats sont affichés sur cette page.
- Etant donné que le nom de l’espèce écrit dans le champ de recherche ne correspond à aucun résultat, alors aucun résultat n’est affiché sur la page.

Tâches techniques
----------
- Champ texte de recherche liè à un appel sur l'API _**/v1/api/oiseaux**_, l'API est mise en place dans des technical stories indépendantes.
Par exemple, si nous effectuons une requête sur l'API `http://146.59.195.248:3000/v1/api/oiseaux?recherche=moineau`, alors nous aurons le résultat suivant `{"success":1,"data":[{"idoiseaux":3,"nom":"Moineau domestique","espece":"Passer domesticus","details":"plus d'information"}]}`
- Liste affichant les résultats de la recherche

![Maquette ](https://github.com/Arylmera/Projet-Integration-App/blob/test/Images/Shearch.jpeg)
![Maquette avec résultat](https://github.com/Arylmera/Projet-Integration-App/blob/test/Images/Search2.jpeg)

`Janssens Florent` 

</details>

----------
#### `US11` En tant qu'utilisateur je peux accéder aux détails d'un oiseau.
<details>
<summary> Detail </summary>

Description
----------
Via la page historique ou recherche, l'utilisateur peut être redirigé vers une page présentant les oiseaux plus en détails. Pour chaque espèce, la page affiche une description spécifique chargée depuis l'internet ainsi que des caractéristiques de celui-ci si présentes.

Acceptation
----------
- Etant donné que j'ai cliqué sur une ligne de l'historique alors je suis redirigé vers la page avec les détails de l'espèce correspondante.
-  Etant donné que j'ai cliqué sur une ligne des résultats de recherche lorsque je suis sur la page recherche alors je suis redirigé vers la page avec les détails de l'espèce correspondante.

Tâches techniques
----------
- Page reliée à l'API de wikipédia
- Photo assez grande que pour voir les particularités physiques ou du plumage de l'oiseau
- Flèche en haut à gauche pour un retour en arrière dans la navigation historique ou recherche en fonction de l'origine de la redirection de départ)

`Antoine Grégoire` 

</details>

----------
#### `US12` En tant qu'utilisateur je peux obtenir des Tips sur les oiseaux.
<details>
<summary> Detail </summary>

Description
----------
En cliquant sur l'icone Tips en bas de l’application dans la bar de navigation, l’utilisateur est redirigé sur une page tips. Sur cette page, l’utilisateur a la possibilité de voir les différents conseils pour bien s’occuper des oiseaux en fonction des saisons. Dans cette page il trouvera donc un tips donné par saisons que l'utilisateur pourra sélectionné à son goût grâce à 4 boutons situé sur le dessus de l'écran. A noter que quand l'utilisateur arrive sur la page tips, la saison actuelle est directement sélectionnée. Il trouvera également un bouton pour avoir plus d'information sur la saison spécifique. S'il clique dessus, alors il sera redirigé vers une page comprenant les détails sur l'alimentation pour la saison choisis et les différentes nourriture a donner aux oiseaux. Ensuite l'utilisateur trouvera en dessous de la description de la saison, 2 items avec un bouton a chaque fois où il lui sera proposé de construire un nichoir ou un mangeoire pour oiseaux. S'il clique dessus il arrivera sur une page comprennent une liste d'item illustrés et décris avec la possibilité d'accéder aux détails de la construction spécifique. Lorsqu'il cliquera pour accéder aux détails spécifiques, l'utilisateur sera rediriger vers une page plus détailler de l'item en question avec des mesures détaillés, des astuces, le matériel nécessaire à la construction et le plan détailé.

Acceptation
----------
- Etant donné que j'ai cliqué sur tips alors je suis redirigé vers la page correspondante.
- Etant donné que je n'ai pas de connexion internet, je peux quand meme accéder aux différentes informations.
- Étant donné que je suis sur la page tips, les tips de la saisons actuel m'est proposé.
- Étant donné que je suis sur la page tips et que je désire avoir plus d'information correspondante à la saison, alors je suis redirigé vers une page avec plus d'information sur l'alimentation en fonction de la saison.
- Étant donné que je suis sur la page tips et que je désire avoir plus d'information sur la construction et le choix de nichoirs, alors je suis redirigé vers la page correspondante aux différents plan de construction de nichoirs.
- Étant donné que je suis sur la page tips et que je désire avoir plus d'information sur la construction et le choix de mangeoires, alors je suis redirigé vers la page correspondante aux différents plan de construction de mangeoires.
- Étant donné que je clique sur un nichoir en particulier, je suis rediriger vers une page plus spécifique, celle-ci comprend les différentes mesures, astuces, matériels et plan de construction.
- Étant donné que je clique sur un mangeoire en particulier, je suis rediriger vers une page plus spécifique, celle-ci comprend les différentes mesures, matériels et plan de construction.
 


Tâches techniques
----------
- Mise en place de la page de tips
- Mise en place automatique de la saison
- Mise en place des pages détaillés de chaque saisons avec l'alimentation recommandé
- Mise en place de la page avec touts les nichoirs 
- Mise en place de la page avec touts les mangeoires 
- Affichage de la liste avec touts les nichoirs 
- Affichage de la liste avec touts les mangeoires 
- Mise en place des pages détaillés de chaque nichoirs (mesures, astuces, matériels, plan)
- Mise en place des pages détaillés de chaque mangeoires (matériels, plan)
- Ajout d'un quizz sur les oiseaux


`Florent Janssens et Antoine Grégoire` 

</details>

----------
#### `US13` En tant qu'utilisateur je peux voir un résumé de mes données.
<details>
<summary> Detail </summary>

Description
----------
En cliquant sur l'icone Statistiques en bas à gauche de l’application dans la bar de navigation, l’utilisateur est redirigé sur une page Statistiques. Sur cette page, l’utilisateur a la possibilité d’accéder à un résumé des données collecté par son propre capteur. Ces données devront lui être présentés sous forme de résumé textuel et de graphique. Le résumé textuel devra lui présenté le nombres d'oiseaux capturés, l'oiseau le plus capturé autour de chez lui, le premier et le dernier oiseau détecté. Le premier graphique sera un pourcentage des oiseaux les plus capturés. Le second sera une évolution du nombre d’oiseaux capturés par mois.


Acceptation
----------
* Etant donné que j'ai cliqué sur Statistiques alors je suis redirigé vers la page correspondante.
* Etant donné que j'ai des oiseaux capturés dans mon capteur, alors un résumé m'est présenté
* Etant donné que je n’ai aucun oiseaux capturés dans mon capteur,  alors aucune info m'est affiché.
* Etant donné que j'ai des oiseaux capturés dans mon capteur,  alors un pourcentage des oiseaux les plus capturés m’est présenté 
* Etant donné que j'ai des oiseaux capturés dans mon capteur,  alors une évolution du nombre d’oiseaux par mois m’est présenté.

Tâches techniques
----------
* Mise en place de la page Statistiques 
* Récupération de l'historique de mon capteurs
* Traitement des données 
* Affichage du résumé sous forme de texte
* Affichage des données récupérer dans des graphique



`Florent Janssens` 

</details>

----------
#### `US14` En tant qu'utilisateur je souhaite pouvoir personnaliser mon capteur.
<details>
<summary> Detail </summary>

Description
----------
Dans la section "Mes Capteurs" de la page paramètres, il est possible de personnaliser en cliquant sur le lien edit des capteurs liés au compte utilisateur. On peut donner un nom au capteur ainsi que lui ajouter une image.

Acceptation
----------
- Etant donné que l'utilisateur a un capteur relié à son compte lorsqu'il va dans la page paramètrealors il a accès au lien edit de celui-ci.
- Etant donné que l'utilisateur clique sur le lien edit alors il peut modifier le nom et l'image du capteur en question.

Tâches techniques
----------
- Création du lien edit
- Flèche en haut à gauche pour un retour en arrière dans l'application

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
#### `US18` En tant qu'utilisateur je peux choisir un thème pour mon application
<details>
<summary> Detail </summary>

Description
----------
Quand je vais dans les paramètres de mon application, un menu déroulant me permet de choisir le theme a appliquer sur mon application.

Acceptation
----------
- Menu déroulant dans les paramètres
- Quand je change de thème dans ce menu, le thème de mon application change

Tâches techniques
----------
- 4 thèmes mis en place, 1 par saison
- Lien de ces thèmes dans les components
- Menu déroulant dans les paramètres pour le changement de thème

`Lemer Guillaume` 

</details>

----------
#### `US19` En tant qu'utilisateur je veux avoir un site vitrine pour la promotion de mon produit
<details>
<summary> Detail </summary>

Description
----------
Un site internet contenant toutes les informations sur le produit, l'application ainsi que le projet.
Celui-ci est composé d'une barre de navigation fixe à chaque page ainsi que de 3 pages:
- Une page d'accueil contenant un bref résumé du projet 
- Une page de présentation du projet, de l'équipe et de l'application
- Une page de statistiques du nombre d'oiseaux recensés, du nombre de capteurs actifs et du dernier oiseau recensé

La barre de navigation est composée de 3 parties:
- Un menu (à gauche de la barre)
- Une icone 'App Store' (à droite de la barre)
- Une icone 'Play Store' (à droite de la barre)

Lorsqu'on clique sur le menu de la barre de navigation, un menu déroulant s'ouvre avec 4 options:
- Accueil
- A propos
- Statistiques
- Forum

Prérequis
----------
- Mise en place du déploiement continu du site.

Charte Graphique
----------
- Utilisation de Bootstrap
- Couleur primaire : #41B3A3
- Les titres doivent appliquer la couleur primaire
- Les éléments des pages doivent être centrés
- Toutes les pages doivent avoir la barre de navigation
- La barre de navigation est fixe en haut de la page
- La barre de navigation est transparente tant que l'utilisateur n'a pas scrollé vers le bas

Acceptation
----------
- Etant donné que je clique sur le lien 'Accueil', je suis redirigé vers la page d'accueil.
- Etant donné que je clique sur le lien 'A propos', je suis redirigé vers une page d'information.
- Etant donné que je clique sur le lien 'Statistiques', je suis redirigé vers une page de statistiques.
- Etant donné que je sur le lien 'Forum', je suis redirigé sur le forum.
- Etant donné que je sur l'icone 'Apple Store', je suis redirigé vers une page de téléchargement de l'application pour les appareils IOS.
- Etant donné que je sur l'icone 'Play Store', je suis redirigé vers la page de téléchargement de l'application sur le Play Store pour les appareils Android.

Tâches techniques
----------
- Mise en place des pages.
- Mise en place d'une barre de navigation.
- Mise en place du routage inter-pages.
- Mise en place d'un site en responsive design.

Liens
----------
[Maquettes dans Trello](https://trello.com/c/lAtDsyoD/39-us19-site-vitrine-sprint-3-8-points)

`Nilens Arnaud` 

</details>

----------
#### `US19.1` En tant qu'utilisateur je veux avoir un forum pour joindre d'autres utilisateurs
<details>
<summary> Detail </summary>

Description
----------

Prérequis
----------

Acceptation
----------

Tâches techniques
----------

`Nilens Arnaud` 

</details>


----------
#### `US20` En tant qu'utilisateur je peux m'entrainer à la reconnaissance des oiseaux par leur photo
<details>
<summary> Detail </summary>   

Description
----------

Sur la page tips je trouve un bouton quiz qui me redirigera vers la page tips. En cliquant sur celui-ci je me vois proposer plusieurs questions de reconnaissance visuel d'oiseau. Ces questions se composeront de une photo comme base de question et de quatre propositions qui seront des noms d'oiseaux différents dont un seul sera valide à chaque question. Il ne sera possible que de choisir une fois une des quatres réponses pour chaque questions. Le seul moyen de refaire les questions est de quitter le quiz et revenir ensuite dessus.

Acceptation
----------
- Etant donné que je clique sur le lien d'une page, je suis redirigé sur celle-ci.
- Etant donné que je clique sur le lien d'une page, je me trouve fasse à une liste déroulante de 10 questions.
- Etant donné que je clique sur une réponse je sais si elle est bonne ou non.
- Etant donné que j'ai coché une réponse je ne peu plus la refaire sauf si je quitte le quiz.
- Etant donné que j'ai cliquer sur une mauvaise réponse, la case de la questions se remet avec un air rouge.
- Etant donné que j'ai cliquer sur une bonne réponse, la case de la questions se remet avec un air vert.
- Etant donné que je veux refaire le quiz je dois revenir à la page précédente et ensuite revenir sur le quiz.


Tâches techniques
----------
- centralisation des questions.
- mise en page de chaque questions.
- mise en place du système de vérification grâce à un code couleur.
- mise en place des 10 questions.
- mise en place des 4 possibilités de choix de chaque questions.
- mise en place des images de références pour les questions.


`Antoine Grégoire` 

</details>

----------
# Technical stories : 

1. Base de données
2. API
3. Capteur
4. Traitement des signaux
5. Tests