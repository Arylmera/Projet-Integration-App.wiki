# Approche légale

## GDPR

Depuis le 25 mai 2018, de nouvelles règles de gestions des données ont été mis en place obligeant de revoir entièrement la façon de garder les données des utilisateurs.
Nous allons donc vous proposer ci-dessous la façon dont nous en tiendrai compte pour notre propre base de donnée :  

* Premièrement, nous ne pouvons garder les informations personnelle de nos utilisateurs inactifs sur notre application plus de 36 mois. En effet, après ce délais nous devrons effacer les données de nos utilisateurs. Pour ce faire, nous réaliserions un script qui parcourra l'ensemble des utilisateurs de la base de donnée une fois par semaine à une heure d'inactivité. Si l'utilisateur est inactif depuis plus de 36 mois, alors son nom, prénom et email est mis en null pour pouvoir garder les données pour nos statistiques.  