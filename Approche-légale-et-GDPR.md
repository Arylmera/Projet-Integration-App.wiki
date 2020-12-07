# Approche légale

## GDPR

Depuis le 25 mai 2018, de nouvelles règles de gestions des données ont été mis en place obligeant de revoir entièrement la façon de garder les données des utilisateurs.
Nous allons donc vous proposer ci-dessous la façon dont nous en tiendrai compte pour notre propre base de donnée :  

* Premièrement, nous ne pouvons garder les informations personnelle de nos utilisateurs inactifs sur notre application plus de 36 mois. En effet, après ce délais nous devrons effacer les données de nos utilisateurs. Pour ce faire, nous réaliserions un script qui parcourra l'ensemble des utilisateurs de la base de donnée une fois par semaine à une heure d'inactivité à partir du premier décembre 2023. Si l'utilisateur est inactif depuis plus de 36 mois, alors son nom, prénom et email sera mis en null pour pouvoir garder les données pour nos statistiques.

* Deuxièmement, pour la partie forum de notre site vitrine, nous devons tous les 13 mois redemander le consentement des visiteurs pour le traitement des cookies. Il faudra mettre à jour via nos formulaires avec l’ajout de cases à cocher, et des mentions claires afin que les utilisateurs donnent leur accord ou non pour chaque utilisation de données (email, profilage, revente de données à un tiers…).