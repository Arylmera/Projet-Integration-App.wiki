# Aspects importants du projet

## Difficultés

La prise en main de React et son passage en React-Native nous a pausé quelques soucis.

React nous a permis de lancer notre projet aussi bien sur IOS que sur Androïd. Commencer en React nous a permis de nous familiariser avec les méthodes de développement propres à React et fut pour un grand nombre d'entre nous, notre première approche au développement mobile.

Lors de notre passage en React-Native (_expo eject__), qui était nécessaire afin de pouvoir utiliser les quelques composents natifs dont nous avions besoin pour notre application, de nombreux problèmes on surgit. Effectivement, nous avons dû paramétrer nos simulateurs respectifs, aussi bien sur IOS que sur Android, et gérer les aspects respectifs de ceux-ci. Nous avons donc eu, pendant tout un sprint, des versions différentes de notre application et nous avons dû passer énormément de temps à tout remettre ensemble.

Egalement, la gestion des rafraichissement des vues interdépendantes via le state est une chose peu évidente en react native et nous avons parfois du adapter la construction de notre code pour contourner ce problème.

## Bugs restants
- retour en arrière navigation native
- rafraichissement de l'Icone d'avatar seulement avec reload
- pas de fin au quiz

## Aspects conséquents

Pour ce projet d'intégration, nous avons décider d'intégrer le projet de traitement de signal.
Certes des améliorations reste a apportées sur ce point (élaborées dans le rapport du projet de traitement de signal). Mais nous sommes capables de détecter un oiseaux par son chant.

La gestion des utilisateurs est efficace et sûre. Les comptes sont sécurisés et un bon nombre de fonctionnalités a pu être implémenté comme la récupération de mot de passe, la vérification des emails, la suppression des comptes ou encore la modifications des comptes.

La sécurité est présente sur tout les éléments du projet avec l'authentification Firebase, les tokens API, HTTPS, VPS sécurisé.

Pour conclure le projet, nous l'avons rendu disponible pour montrer que c'est un travail réalisé avec sérieux et en allant au bout des choses. Notre apllication est réellement passée en native et est suffisamment complète et sûre que pour être installée sur un smartphone. En effet, nous avons pu sortir un pka (android) et un ipa (ios) installable sur un smartphone et fonctionnel. Le pka est même disponible sur le Google store et donc validé par le système de vérification pré production du store.

<img src="https://github.com/Arylmera/Projet-Integration-App/blob/Profil/Images/Stores/StoreAndroid2.jpg" height="500"/>
<img src="https://github.com/Arylmera/Projet-Integration-App/blob/Profil/Images/Stores/StoreAndroid.jpg" height="500"/>

# Améliorations possibles

Diverses pistes sont envisageables pour une amélioration de notre produit

## Rajouter la migration

Une carte pourrait être disponible à un endroit de l'application.
Celle-ci recenserait les différents courants migratoires des oiseaux de la région de l'utilisateur.
Différentes informations pourrait lui être fournit sur ces migrations :
- L'oiseau concerné
- Le mode de vie de cette oiseau durant ca migration
- Les caractéristiques de ca migration
- La période et la durée de ca migration

Un tel service pourrait ce baser notamment sur des informations obtenu depuis des sites web existants tel que :
[EuroBirdPortal](https://eurobirdportal.org/be1/fr/#home/HIRRUS/r52weeks/CUCCAN/r52weeks/) (référencé par natagora)

## Rajouter les oiseaux blessés

Une page d'aide en cas de découverte d'un oiseau blessé pourrait également être mise en place.
Reprennent notamment les premiers soins pouvant être apporté a un oiseau blessé ou en détresse.
Mais également l'hôpital ou un centre de revalidation pour animaux sauvage le plus proche de l'utilisateur, par exemple [BirdsBay](https://www.birdsbay.net/) près de Louvain-la-Neuve.

Quelques références :
- [j'ai trouvé un animal blessé (natagora)](https://www.natagora.be/faqs/jai-trouve-un-oiseau-bague-que-faire)
- [Ligue Royale Belge pour la Protection des Oiseaux](https://protectiondesoiseaux.be/les-centres-de-revalidation/vous-trouvez-un-animal-sauvage-blesse-que-faire/)

## Rajouter les oiseaux baguées

Une mise en place de la gestion des oiseaux bagué pourrait également être développé.
Un système officiel est déjà présent par [INSTITUT ROYAL DES SCIENCES NATURELLES DE BELGIQUE](https://odnature.naturalsciences.be/bebirds/fr/report-a-ring/), mais une implémentation de leurs système dans notre application pourrait être implémenté si leur système nous le permet.

## Forum entre les personnes sur la page web

Une forum de discussion pourrait être mis en place sur le site web associé a notre application.
Celui-ci pourrait comporter différents parties tel que:
- une page personnelle gérée par l'utilisateur afin de mettre en avant ces découvertes ou moment avec les oiseaux- Des forums d'entraide entre les utilisateurs.- Des pages officiels des différents organismes publics voulant pouvoir toucher les internautes concernés et fournir des informations aux personnes intéressées.

## Amélioration de l'algorithme de détection des oiseaux

Un algorithme de détection plus poussé est envisageable, et défendu dans le projet de traitement de signal.
Le machine-learning permettrait une bien meilleure détection des oiseaux, mais n'est pas réalisable en prenant compte les limites temporels du projet.
Une telle approche augmenterait sensiblement la précision et le taux de détection de notre capteur.

# Bilan global

# Bilan personnel

### Crenier Amaury
Je suis fier du travail accompli et du résultat de notre projet. Tout n'est pas parfait mais le projet a été mené du début jusqu'à la fin en ne sautant aucune étape.

C'est clairement mon projet le plus abouti et celui dans lequel j'ai investi le plus de temps. J'ai appris énormément de nouveaux concepts et surtout j'ai appris le développement mobile ce qui était un objectif personnel.

D'un point de vue du travail d'équipe, j'ai rapidement touvé ma place en tant que motivateur bien aidé par mon rôle de product owner. J'ai continuellement proposé de nouvelles idées pour améliorer notre application et j'ai passé beaucoup de temps à essayer d'améliorer nos fonctionnalités et l'exppérience utilisateur.

Enfin, il n'a pas toujours été facile de travailler en groupe car la motivation, le rythme de travail et l'expérience de chaque étudiant peu grandement différer. Mais j'ai toujours pris la peine de discuter avec les membres du groupe à motiver et au final chacun à réussi à s'exprimer et trouver sa place.

____
### Lemer Guillaume

Personnellement, j'ai trouvé ce projet lourd. Beaucoup de temps de recherche a été nécessaire pour la mise en route de notre projet à proprement parler.

Nous avons eu énormément des tâches administratives pour la gestion du groupe à mettre en place. Le projet étant d'une grande envergure par rapport à ceux précédemment réalisé, et les compétences de base des différents membres du groupe n'étant pas identiques, un certain temps fut nécessaire afin de trouver la marche à suivre pour que le groupe puisse avancer à un rythme constant sans surcharger ou délaisser certains membres du groupe.

Je suis quand même ravi de l'application que nous avons pu fournir en finalité. J'ai pu apprendre un grand nombre de choses autant sur le plan de la gestion d'un groupe de développement, que sur le développement d'application mobile à proprement parler. Mais également sur les oiseaux et la manière de protéger notre écosystème et leurs espèces.

Un tel projet fut épuisant à côté des autres cours et projets que nous avions également. Mais le résultat fonctionnel et les connaissances que nous avons pu acquérir durant ce projet compensent le travail que nous avons dû accomplir en groupe et je trouve que le résultat que nous avons en vaut la peine.

____
### Nilens Arnaud
J'ai trouvé ce projet assez lourd. De plus il prenait énormément de temps, difficile à trouver au milieu de la charge de travail demandée dans tout les cours ce quadri-ci. 

Au bout de quelques semaines, j'ai totalement décroché du travail. Lors des 2 derniers sprints, j'ai pu retrouver ma place et une bonne ambiance de travail s'est réinstaurée au sein du groupe. Réaliser un projet en distanciel me semble vraiment compliqué.

Je suis également déçu de na pas avoir pu réaliser la partie électronique de notre outil de traitement de signal. Même si cela est normal vu les circonstances actuelles.

En conclusion, je pense avoir appris beaucoup de choses durant ce projet. Autant au niveau développement qu'au niveau organisationnel. Nous avons réussi à fournir un produit fini et nous pouvons, je pense, en être fiers.
____
### Janssens Florent
Ce projet d’intégration est arrivé à une période compliqué de notre vie étudiante. En effet, le confinement m’a demander de revoir entièrement ma façon de travailler.

Au début du projet, j’avais encore la chance de retrouver le groupe chaque jeudi en présentiel, mais le début du projet a été consacré a énormément de recherches vu que je connaissais rien aux technologies utilisées. En plus de toutes les formations que j’ai suivi, il a fallut faire pas mal de tache administrative. Nous avons donc passé nos quelques semaines en présentiel à réaliser ces différentes taches.

Ensuite, lorsque nous nous sommes retrouvé 100% à distance, les quelques problèmes ont commencé. J’ai eu du mal à géré le travail pour tous les cours et projets et j’avais l’impression de ne plus beaucoup avancé dans le projet d’intégration. En plus de cela, je pense également m’être trop focalisé sur une carte US (Test) que je n’arrivais pas à réaliser.  A cause d’un problème de communication au sein de notre groupe, je n’ai pas osé en parler.

Enfin, lors de notre dernier sprint review, nous avons eu une longue discussion avec le professeur car j’avais l’impression de ne plus être intégrer au projet. Cette discussion fut très constructive vu qu’après ça, j’ai retrouvé une grande motivation à m’exprimer dans le projet par des US que j’ai pu redéfinir. J’ai pu également remettre en question mon fonctionnement au sein de notre groupe pour trouver des pistes d’améliorations.

En conclusion, le projet d’intégration fut fatiguant à coté des autres cours mais je suis ravi du résultat de notre application. Nous sommes arrivé au bout et nous avons énormément appris que ce soit sur notre méthode de travail des nouvelles technologies utilisées.
____
### Cornil Jean

____
### Antoine Grégoire