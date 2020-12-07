# Consignes
Une analyse du produit développé par rapport à cette description initiale, avec
une réflexion sur les différences obtenues.

Le Product Owner peut se baser sur
l’évolution du Backlog Produit pour mener cette discussion. L’accent sera mis sur
les échanges avec le client, afin de démontrer que le développement s’est fait en
phase avec les demandes de ce dernier.

Les fonctionnalités présentées doivent
être illustrées par des captures d’écran soigneusement choisies (ni trop, ni trop
peu) et adéquatement commentées dans le texte. 

# Publique Cible

* `Professionnel` : 
Toute personne travaillant pour une organisation d'étude du recensement des différents oiseaux par région.
* `Particulier` : 
Toutes personnes amoureuses de la nature ou voulant en connaitre plus sur les oiseaux de notre région.
Nous pouvons prendre pour exemple notre ancien prof de mathématiques et électricité, monsieur DE VLEESCHOUWER, amoureux de photographie. Tout excité d'en découvrir plus sur les oiseaux se trouvant dans son jardin, celui-ci aurait acheter notre capteur. Grace à lui, il va pouvoir voir sur son application menura, les oiseaux présents dans son jardin et de réaliser la plus belle photo de l'année.



# Amélioration du produit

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
