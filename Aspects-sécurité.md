# Généralités
Toutes les données qui ne peuvent pas être sur github sont indiquées dans un fichier ".gitignore" et les données sensibles sont placées dans des variables d’environnement via un fichier ".env"

## Versions utilisées
### Backend
`Node 10.19.0` `Express 4.17.1` `MySql 8.0.22`
### Application
`npm 6.14.5` `react-native 0.63.3`
### Site Web
`Angular CLI 9.0.5`

# Hébergement du VPS
En qualité d’hébergeur, OVH prend en charge une partie de la sécurité comme la sécurité physique des serveurs, le maintien du réseau, …).

L’ensemble des engagements de sécurité : https://www.ovh.com/fr/protection-donnees-personnelles/securite.xml#accordion_1872-21

# VPS
Le VPS est mis à jour (apt upgrade) régulièrement et est redémarré afin d’appliquer les dernières mises à jour de sécurité.

L’application fail2ban est installée ce qui permet de bannir les IP après un certain nombre de tentative de connexion trop important comme lors d’une attaque par force brut. Ce n’est pas un outil de sécurité en tant que tel puisque son but est d’éviter le surchargement des logs et de la bande passante mais cela constitue une barrière supplémentaire.

Le port SSH pour l’accès distant à été modifié pour éviter les attaques automatiques sur le port par défaut (port 22). Cela permet de réduire le nombre d’attaque.

L’accès à distance pour l’utilisateur « root » à été supprimé et donc aucune tentative de connexion via cet utilisateur possédant tous les privilèges n’est possible. Il faut d’abord ce connecté via un utilisateur intermédiaire et ensuite si besoin passer sur l’utilisateur root une fois connecté. Ces deux étapes nécessitent un mot de passe fort avec un nombre de caractères supérieur à 10 composés de chiffres, de majuscules, de minuscules et de caractères spéciaux. Le tout sans signification.

# Base de données
Lors de l’installation de MySql, nous avons utilisé la commande « mysql_secure_installation » permettant de rapidement sécuriser le serveur MySql mis en place. D’abord, on définit la force maximale pour le mot de passe de l’utilisateur root et on lui attribue un mot de passe avec les mêmes règles que pour le VPS. Ensuite, on est invité à supprimer l’accès root à distance, supprimer les utilisateurs anonymes et la base de données test.

Nous avons créé un utilisateur spécifique pour l’api avec un mot de passe fort et unique qui peut uniquement réaliser les opération SELECT, UPDATE, INSERT et DELETE sur les tables de la DB Menura et un utilisateur admin pour l’accès distant permettant la gestion rapide de la base de données avec également un mot de passe fort et unique.

# API
Pour ajouter une barrière supplémentaire au spam de requêtes nous avons défini une limite de 100 requêtes par 15 minutes par adresse IP avec le module « express-rate-limit ».

Nous avons également un certificat SSl obtenu via Cerbot et notre nom de domaine « menura.be » que nous utilisons pour sécuriser les requêtes en https.

L’API définit également des domaines d’origine autorisés pour le CORS (Cross-Origin Resource sharing) ce qui bloquera tous les domaines avec CORS qui ne sont pas répertoriés.

Enfin, un token d’identification est nécessaire pour la quasi-totalité des requêtes. Ce token est généré par notre serveur d’authentification sur Firebase (ainsi qu’un token de rafraichissement) et sa vérification sur l’API se fait à l’aide du SDK Firebase Admin. Chaque route passe donc par la fonction de d’authentification et si celle-ci valide l’utilisateur la fonction de service se réalise. La requête de création d’un historique par un capteur est protégée par une vérification d’adresse mac afin que seul un capteur existant dans la base de données avec une adresse mac valide puisse la mener à bien.

# Utilisateurs
Les utilisateurs sont créés via l’application en fournissant leurs informations. L’adresse mail doit être vérifiée via un lien de confirmation envoyé sur ladite adresse. 

Un seul compte par adresse email est possible (défini sur le serveur Firebase et dans notre Base de données Menura).

Les données sensibles comme le mot de passe sont stockées de manière cryptée (algorithme SCRYPT base64) sur le serveur Firebase. Personne n’a accès au mot de passe en dehors de l’utilisateur.

Pour protéger contre les utilisations abusives un quota de 100 inscriptions maximum par heure est défini.

L’utilisation du serveur d’authentification ne peut se faire que grâce à un fichier de configuration (clé d’API, domaine autorisé, ID d’application, …) placé dans l’environnement du code ce qui empêche tout utilisation en dehors de notre application.

Comme pour OVH, Firebase définit ses règles de sécurité et de confidentialités : https://firebase.google.com/support/privacy

# Outils utilisés
## Test du site Web
`Securi` https://sitecheck.sucuri.net/results/https/projet-int-ca671.web.app/home

![](https://github.com/Arylmera/Projet-Integration-App/blob/Profil/Images/Securite/Securi1.png)
![](https://github.com/Arylmera/Projet-Integration-App/blob/Profil/Images/Securite/Securi2.png)

`Qualys` https://www.ssllabs.com/ssltest/analyze.html?d=projet-int-ca671.web.app&hideResults=on

![](https://github.com/Arylmera/Projet-Integration-App/blob/Profil/Images/Securite/Qualys1.png)

## Test de l'application 
`SansDroid` http://sanddroid.xjtu.edu.cn/report?apk_md5=67749EE46604E7D9DC9386C98F9756B0

![](https://github.com/Arylmera/Projet-Integration-App/blob/Profil/Images/Securite/SandDroid.png)
