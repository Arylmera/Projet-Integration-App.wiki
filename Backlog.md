# Users stories : 
<details><summary>1. Acceuil</summary><p>En tant qu'utilisateur j'ai accès à une page d'accueil au démarrage de l'application.</p></details>
<details><summary>2. Page profil</summary><p>En tant qu'utilisateur je veux avoir un onglet pour accéder a mon profil.</p></details>
<details>
<summary>3. Création profil</summary>
<p>
<br>En tant qu'utilisateur je dois pouvoir créer un profil.<br>
</p>
</details>
<details><summary>4. Modification profil</summary><p>En tant qu'utilisateur je veux pourvoir modifier mon profil.</p></details>
<details><summary>5. Connexion</summary>
<p>
<br>En tant qu'utilisateur je veux pouvoir me connecter dans mon application.<br>
<h3>Description</h3>
En cliquant sur l'icone de profil en haut à droite de l'interface, l'utilisateur est redirigé sur une page de connexion qui l'invite à entrer son adresse email et son mot de passe et à cliquer sur le bouton connexion afin d'être connecté avec son profil à l'application. En dessous du bouton un lien est disponible pour la création d'un nouveau profil. Une flèche en haut à gauche permet le retour en arrière à tout moment.
<h3>Acceptation</h3>
Etant donné que mon adresse email et mon mot de passe sont validés lorsque que je clique sur le bouton connexion alors je suis redirigé sur la page de profil.<br><br>
Etant donné que mon adresse mail et/ou mon mot de passe ne sont pas validés lorsque je clique sur le bouton connexion alors la page est rafraichie et je suis invité à entrer à nouveau mes informations.<br><br>
Etant donné que je n'ai pas de profil lorsque je clique sur le bouton de création d'un nouveau profil alors je suis redirigé vers la page d'inscription.
<h3>Tâches techniques</h3>
* formulaire de connexion avec deux champs texte (email et mot de passe) et un bouton (connexion) liè à un appel sur l'API<br>
* lien de redirection vers la page de création de profil<br>
* flèche en haut à gauche pour un retour en arrière dans la navigation<br>
</p>
</details>
<details><summary>6. Statistiques</summary><p>En tant qu'utilisateur j'ai accès à un résumé de mes données.</p></details>
<details><summary>7. Recherche </summary>
<p>
<br>En tant qu'utilisateur je dois avoir accès à un champs de recherche.<br>
<h3>Description</h3>
En cliquant sur l'icone de recherche en bas de l’application dans la bar de navigation tout à  gauche , l'utilisateur est redirigé sur une page de recherche qui l'invite à entrer un mot clé qui correspond au nom de l’espèce. En dessous de ce champ de recherche, nous avons les résultats correspondant à la recherche présenté l’une à la suite de l’autre dans le cas ou l’utilisateur recherche avec un nom commun à plusieurs espèces différentes.
Si l’utilisateur recherche une espèce en tapant l’entièreté du nom de celle-ci , alors aucun ou un seul résultat lui sera proposé en fonction de l’existence ou non de cette espèce d’oiseau.
Pour chaque résultat, le nom de l’oiseau, une photo et une brève description de celui-ci devra lui être présenté.
<p>En cliquant sur le résultat de la recherche, l’utilisateur est redirigé sur une page présentant plus d’informations sur cette espèce.
Sur cette page, il aura accès à une plus grande photo, le nom de l’oiseau en français, le nom en latin et une plus longue description de celui-ci.</p>
<h3>Acceptation</h3>
Etant donné que le nom de l’espèce écris dans le champs de recherche correspond bien à une espèce existante, alors le/les résultats sont affichés sur cette page.<br><br>
Etant donné que le nom de l’espèce écris dans le champs de recherche ne correspond à aucun   résultat, alors aucun résultat n’est affiché sur la page.
<h3>Tâches techniques</h3>
* Champs text de recherche liè à un appel sur l'API <br>
* Boite rectangulaire affichant les résultat de la recherche <br>
* Flèche en haut à gauche pour un retour en arrière dans la navigation <br>
</p>
</details>
</p>
8. En tant qu'utilisateur je veux pouvoir voir le détail de mes données une par une.
9. En tant qu'utilisateur je peux obtenir les informations d'une espèce précise.
10. En tant qu'utilisateur je peux accéder aux informations depuis le web.
11. En tant qu'utilisateur je dois pouvoir liée un ou plusieurs capteurs a mon application.
12. En tant qu'utilisateur je dois pouvoir me connecter a mon capteur.
13. En tant qu'utilisateur je souhaite pouvoir donner un nom a mon capteur.
14. En tant qu'utilisateur je souhaite synchroniser mon capteur avec mon application.
<h1>Technical stories :</h1> 
1. Base de données
2. API
3. Capteur
4. Traitement des signaux
