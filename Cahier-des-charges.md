# Cahier des charges - Free Go WebApp (projet n° 220) - version 1.0 (validée)

## Situation initiale
Free Go est une association neuchâteloise à but non lucratif qui à comme objectifs d'aider les personnes en situations de précarité, ainsi que de diminuer le gaspillage alimentaire.

Pour ce faire, ils mettent à disposition des frigos, mis en place grâce à des soutiens (entreprises, privés, sponsors, etc.), où il est possible de  donner les invendus ou de faire des dons alimentaires.

L'application développée dans le cadre de ce projet doit faciliter la gestion des frigos pour les bénévoles et promouvoir leur accès aux personnes en ayant besoin.

## Buts visés
Reprendre le développement de l'application Free Go afin de répondre aux nouvelles demandes et assurer la maintenabilité de l'application.

Les objectifs principaux et secondaires sont listés par ordre de priorité.

### Objectifs principaux
1. Séparer le backend (Django) du frontend (VueJS) en adaptant et en optimisant l’API déjà existante (voir la section "Contraintes")
2. Intégration de la carte Google My Maps pour afficher les frigos
3. Remplacer la liste des aliments par une liste de "menus" + photos du contenu du frigo
4. Améliorer l'expérience utilisateur en améliorant le confort de navigation (interface mais également en mettant en place un routage des urls cohérent)
5. Améliorer le système de notifications et sa configuration, notamment l'approvisionnement et les changements d'horaire des frigos "favoris". Éventuellement la création d'un nouveau frigo dans la région si cela dessert correctement l'utilisateur
6. Les administrateurs de l'association doivent pouvoir créer des frigos sans limitations
7. Documenter le projet en profondeur afin de faciliter l'ajout de nouvelles fonctionnalité par des développeurs futurs

### Objectifs secondaires
1. Afficher les informations allergéniques des menus et aliments
2. Mettre les sponsors en avant sur l'application
3. Ajouter la possibilité de faire des dons via Twint
4. Sectorisation des frigos selon un rayon paramétrable autour de la position de l'utilisateur
5. Déploiement de l'application chez un service d'hébergement (Infomaniak)
6. Rendre le mail de confirmation de création de compte plus compréhensible
7. Investiguer le problème d'échange de mail du bouton "nous contacter" (nature du problème, conséquences et mesures à prendre)
8. Analyser et éventuellement répondre aux autres demandes des mandantes

## Contraintes
L'objectif principal n°1 (séparation du frontend et du backend) n'est pas une nouvelle fonctionnalité mais est toutefois d'un grand intérêt pour le futur de l'application. En effet, la réalisation de cette tâche simplifiera et accélèrera le développement de nouvelles fonctionnalités, rendra le projet plus facilement accessible à de nouveaux développeurs qui ne sont pas familiers du projet, et aidera à corriger d'éventuels bugs. C'est pourquoi cet objectif figure en haut de la liste.