# Objectifs de développement durable

* `ODD 15` : Préserver et restaurer les écosystèmes terrestres, en veillant à les exploiter de façon durable, gérer durablement les forêts, lutter contre la désertification, enrayer et inverser le processus de dégradation des sols et mettre fin à l’appauvrissement de la biodiversité
* `ODD 12`  : Établir des modes de consommation et de production durables

# Economie circulaire

Ici, nous laissons aux utilisateurs le choix en fonction d'un besoin ou non d'acheter un capteur. A savoir que si le capteur serait produit en masse pour pouvoir le proposer à la commercialisation, nous choisirions de le produire en Belgique dans une entreprise locale. Si par contre l'utilisateur choisirai de ne pas investir dans un capteur car celui-ci pourrait déjà avoir un appareil électronique capable de faire tourner l'application, alors l'utilisateur aurait la possibilité de réutiliser ses appareils électronique (ex: ancien ordinateur portable). Au niveau du recyclage, si notre capteur deviendrait défaillant (micro) ou user, nous pourrions lui redonner une seconde vie dans un domaine d'application ne demandant pas l'utilisation du composant défaillant.

# Impacts + et - sur l'environnement, sur l'être humain et sur la société

## Environnement :  
* moins de déchets (réutilisation des capteurs)
* pas besoin d'un appareil propriétaire
## Humain / société : 
* favoriser l'étude des oiseaux
* éducatif (conseil comment s'occuper des oiseaux)

# Synergie entre acteurs
## Site vitrine : 
* revente de capteur 

# Economie de la fonctionnalité
## Passer d'un produit à un service : 
* Notre produits (capteur) s’achète et permet de rendre service à l'utilisateur en recensant lui mêmes les oiseaux

## Les cibles : 
* `Professionnel` : 
Toute personne travaillant pour une organisation d'étude du recensement des différents oiseaux par région.
* `Particulier` : 
Toutes personnes amoureuses de la nature ou voulant en connaitre plus sur les oiseaux de notre région.
Nous pouvons prendre pour exemple notre ancien prof de mathématiques et électricité, monsieur DE VLEESCHOUWER, amoureux de photographie. Tout excité d'en découvrir plus sur les oiseaux se trouvant dans son jardin, celui-ci aurait acheter notre capteur. Grace à lui, il va pouvoir voir sur son application menura, les oiseaux présents dans son jardin et de réaliser la plus belle photo de l'année.




# Green IT

Le _**green IT**_, ou _**numérique responsable**_, est un ensemble de techniques visant à réduire l'empreinte sociale, économique et environnementale du numérique.

Dans le cadre de notre application, fortement axée sur la protection des oiseaux, de la nature et de leur habitat, il nous semblait évident de mettre en place quelques démarches afin de préserver la nature.

## Engagement énergétique de notre serveur (OVH)

OVH a entamé il y a plus de 10 ans un processus de réduction de sa consommation d’énergie. Cela a commencé en 2003, avec la mise en place du système de watercooling sur les serveurs de l’ensemble des centres de données du groupe, ce qui permet de disperser 70 % de la chaleur émise par le processeur des serveurs.

En 2007, la société a développé le concept d’ÉcoSalles : les climatiseurs y sont remplacés par un système de ventilation naturelle assurant, grâce à des allées chaudes et froides, la régulation des températures. L’association des ÉcoSalles et du watercooling permet aujourd’hui aux datacentres d’OVH d’atteindre un PUE (Power Usage Effectivess, un indicateur de référence mal standardisé, ndlr) compris entre 1 et 1,2.

## Diminution du nombre de requête a la base de donnée

Une diminution du nombre de requête lors de l'utilisation de notre application nous permet de diminuer le trafic vers notre base de données.

Une diminution du trafic, nous permet donc de diminuer l'impacte énergétique de notre application aussi bien du côté du transport de l'information que du côté du traitement de l'information sur les serveurs de notre base de données.

## Possibilité de ne pas utiliser du réseau mobile

La possibilité d'utiliser notre application et capteur sans connexion mobile itinérante permet de limiter également la consommation énergétique et la pollution numérique.

Effectivement, le réseau mobile étant beaucoup énergivore que le wifi, limiter simplement sont utilisation est bénéfique.

[Green IT Internet mobile](https://www.greenit.fr/2016/03/15/internet-mobile-la-4g-est-elle-une-abomination-energetique/)

## Absence de transfert de grandes quantités de données

Diminuer le nombre de transfert à notre base de donnée est un premier pas vers une consommation plus responsable, mais diminuer également la taille des données est un point également important.

nous avons par conséquentes décidé de ne pas envoyer de données "lourdes", tel que de l'audio, des vidéos ou des images. Les données de ce type, mis à par quelques exceptions où leurs tailles ont été réduites au maximum, sont stockées de manière locale dans notre application. Afin d'éviter de devoir recharger par internet ce type de donnée.

## Pas de support physique propriétaire pour notre capteur

Pour notre capteur, aucun support propriétaire est nécessaire.

Nous avons évidemment un support de base, étant une Raspberry-pi comprenant les éléments nécessaires au bon fonctionnement de notre capteur. Mais n'importe quel mini-ordinateur ou ordinateur de récupération peut faire tourner notre application. Celle-ci a été développée et paramétrée afin de pouvoir s'adapter au support sur le quelle elle opère.

## Pas de données superflues dans la base de donnée

Au niveau de la base de données à proprement parler de notre application, nous avons limité au maximum les données stockées. 

Diminuer le nombre de données stockées dans notre base de données s'inscrit également dans la diminution globale de l'empreinte énergétique de notre application, étant données que le fonctionnement et le traitement de l'information dans une base de données est énergivores.

# Accessibilité de l'application

[Lignes directrices de l'accessibilitée](https://developer.mozilla.org/fr/docs/Accessibilit%C3%A9/Checklist_accessibilite_mobile)

* Pour permettre une navigation plus agréable sur notre app, nous avons fait le choix de proposer à l'utilisateur de changer le thème de son application. Dès lors, il est assez facile de proposer des thèmes plus contrastés que d'autre pour les utilisateur malvoyants.
* Dans la partie tips, nous proposons à l'utilisateur un quiz sur les oiseaux. Celui-ci affiche la réponse correcte en verte en fausse en rouge mais pour les daltoniens , ce n'est pas possible donc c'est pour cette raison que nous avons rajouter un texte après chaque réponse pour permettre à ses personnes d'avoir les réponses.
* L'application affiche ce qui est nécessaire sans pop-up, animation ou autre.