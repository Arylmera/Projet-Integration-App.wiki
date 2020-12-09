# Choix des serveurs

Pour notre projet nous utilisons 3 serveurs virtuels distincts. Soit 2 serveurs Firebase (Google) et un VPS (Virtual Private server) de chez OVH.

# Configuration

## Firebase
Un serveur Firebase est utilisé pour héberger le site vitrine et un autre est dédié à la base de données des utilisateurs permettant l’authentification des utilisateurs. La gestion technique des serveurs n’est pas de notre responsabilité. Nous devons simplement paramétrer les différentes fonctionnalités disponibles pour correspondre à nos besoins. On a choisi de séparé en plusieurs serveurs car avec des comptes gratuit certaines limites de déploiement nous sont imposées. Le grand avantage d’utiliser Firebase est qu’il fournit des services backend et des SDK (Software Development Kit) faciles à utiliser. Nous pouvons donc implèmenter des services facilement alors qu’il faudrait des mois pour développer par exemple un service d’authentification complet et le maintenir.

### SDK Firebase utilisés:
-	`Javascript`  8.1.2
-	`Admin Node.js`  9.4.1


## VPS OVH
Le VPS est lui utilisé pour héberger notre api et notre base de données principale contenant les informations notre core business (la détection d’oiseaux). Dans ce cas-ci, l’administration du VPS est totalement à notre charge. Nous avons également un nom de domaine « menura.be » lié à l’adresse IP du vps par un record de type A dans la zone DNS.

### Configuration de départ du VPS :
-	`Distribution`  Ubuntu 20.04
-	`Localisation serveur physique`  France
-	`Mémoire`  2 Go
-	`Stockage`  40 Go 

### Etat actuel :
-	Ubuntu 20.04.1
-	38 % de la mémoire est utilisée pour faire tourner l’API et la base de données
-	9.5 % du stockage est utilisé




