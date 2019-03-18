
















## # Cahier des charges 




***







## Sommaire





1. Contexte du projet
2. Description du projet
3. Description du réseau routier
4. Itinéraire
5. Simulation
6. Description technique
7. Les contraintes
8. émarches de réalisation
















# Contexte du projet

Ce projet est à réaliser dans le cadre de l’UE de Génie Logiciel Avancé du S6 de la troisième année de licence en informatique.

## Description du projet

L’objectif de ce projet est de réaliser un prototype capable de guider le conducteur d’un véhicule qui souhaite se rendre d’une ville à une autre et qui peut exprimer des préférences sur le trajet à suivre (le plus court chemin, le plus rapide…). On souhaite guider l’utilisateur durant son trajet, en le conseillant s’il se trompe de chemin. Le système n’est pas équipé d’une antenne GPS, c’est donc l’utilisateur qui indiquera le lieu où il se trouve. 
Le système doit également pouvoir générer un historique de navigation ainsi que des itinéraires favoris pour faciliter l’utilisation de l’interface.

## Description du réseau routier 

Le réseau routier est formé d’un ensemble de villes et de routes qui les relie.

Chaque ville est caractérisée par son nom, par le fait qu’elle possède ou non des atouts touristiques et par sa taille (grande, moyenne, petite).
 Chaque route a un type (elle peut être départementale, nationale, autoroute, chemin de campagne…) et un nom (N7, A6..).
 Elle est décomposée en tronçons qui relient deux villes : sur chaque tronçon, une route à une vitesse maximale autorisée, on peut savoir si des radars y sont présents. Un tronçon possède également une taille, exprimée en kilomètres et possède ou non des attraits touristiques. 
![Carte](https://zupimages.net/up/19/12/jhpf.png)


# Simulation 

Une fois que le conducteur a fait sa demande d’itinéraire, le système lui renvoie le premier trajet possible. 
Ensuite, le système indique au conducteur la prochaine étape du trajet puis il le questionne pour savoir si cette étape a été atteinte. Deux cas de figure peuvent alors se produire :

Si le conducteur est bien arrivé à l’étape, celui-ci répond OUI et le système pose sa question pour l’étape suivante.
Si le conducteur s’est perdu, celui-ci répond NON et le système doit le guider pour rattraper son erreur. Dans ce cas :
Le système demande à l’automobiliste d’indiquer la prochaine ville vers laquelle il se dirige.
Le système doit alors proposer à l’utilisateur un nouvel itinéraire (en rattrapant l’itinéraire initial ou en changeant d’itinéraire si besoin).
Ce nouvel itinéraire doit respecter les préférences de l’utilisateur. Si certaines d’entre elles ne peuvent plus l’être (par exemple "impossible d'éviter les radars"), l’utilisateur doit en être informé.


La simulation s’arrête lorsque la ville destination est atteinte.

![Carte](https://zupimages.net/up/19/12/f7ek.png) 
   
# Contraintes:

Lorsque le conducteur fait une demande d’itinéraire, il doit obligatoirement indiquer une ville de départ et une ville d’arrivée. Il peut, en outre, exprimer un certain nombre de contraintes fonctionnelles :

Trouver une station service : Le conducteur va avoir besoin d’une certaine quantité de carburant afin de pouvoir effectuer son trajet. En effet, il peut spécifier une préférence sur le trajet afin de trouver une station service en chemin.
Eviter les radars : Le conducteur peut définir une préférence sur le trajet afin d’éviter les radars sur son chemin.
Spécifier les villes intermédiaires (en nommant ces villes) à suivre ou à éviter.
indiquer le type de villes intermédiaires (grosses ville, villes touristiques…) à suivre ou à éviter.
Spécifier les types des routes (autoroute, route nationale, ...) à suivre ou à éviter.
Choisir le chemin optimum : le plus court (en kilomètres) ou le plus rapide (en temps).
Toute combinaison de ces préférences doit pouvoir être prise en compte.


En outre, les contraintes techniques suivantes doivent être respectées :

Langage de modélisation : UML 
Langage de programmation : JAVA
Langage de description des villes et du réseau routier : XML
Sécurité de l’application : Concevoir une application qui soit complètement sécurisée afin de préserver la confidentialité des données du client. L’application sera développée et utilisée sur ordinateur afin d’éviter tout risque de vol d’identité de l’utilisateur ou d’usurpation d’identité ou de détérioration de quelconque logiciel ou matériel.
Réactivité du système : Des opérations de calcul devront être faite rapidement afin de recalculer un éventuel nouvel itinéraire. 






# Démarches de réalisation 

Le projet sera réalisé selon le modèle en V avec documentation de toutes les étapes.

![Graphique](https://zupimages.net/up/19/12/jvfr.png)


