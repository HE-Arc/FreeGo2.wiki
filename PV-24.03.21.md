# Procès-verbal séance du 24 mars 2021
**Participants:** 
- Mme. Rebetez (mandante - Association Free Go)
- M. Laipe (étudiant)

## But de la séance
Le but de la séance est de présenter l'avancement du projet, de vérifier qu'il avance dans la direction souhaitée par l'association et, le cas échéant, de prendre les mesures nécessaires pour rectifier le tir.

## Point de situation
Une version minimale de l'application est fonctionnelle. Elle comporte une carte avec les Free Go, des pages avec le détail des Free Go et la possibilité de se connecter au site.

## Thèmes de la séance
1. **Utilisateurs:** L'association vérifie-t-elle la situation financière des utilisateurs des Free Go ? Est-ce que n'importe qui peut se servir dans ces derniers ?
2. **Mise à jour des frigos:** Est-ce que le comité déplace parfois les frigos sur la carte My Maps ? Deux frigos distincts peuvent-ils se trouver très proche l'un de l'autre (moins de 10 mètres) ?
3. **Textes de l'application et sponsors:** L'ajout d'un texte descriptif des objectifs de l'association sur la page d'accueil a été convenu lors de la dernière séance (cf. PV du 3 mars 2021). L'association doit fournir ce texte, ainsi que la liste des sponsors (logos et liens vers leur sites web, si souhaité) et les liens vers les réseaux sociaux de Free Go.
4. **Palette de couleurs de l'application:** L'association a-t-elle une ou plusieurs couleurs qui la représente ou souhaite utiliser ? Si oui, également fournir ces couleurs à l'étudiant.
5. **Carte:** Pour le moment la carte vient de *Google Maps API*, il est toutefois possible que l'utilisation de ce service soit facturée, une fois l'application rendue disponible (montant inconnu pour le moment). Il est peut-être souhaitable d'utiliser un service gratuit et open-source comme *Open Street Map* à la place. 

## Décisions
1. Le mockup contient une icône d'enveloppe pour le bouton des notifications. L'application doit contenir une icône de cloche à la place.

2. L'association ne contrôle pas qui utilise les Free Go, il faut donc rajouter la possibilité de créer un compte directement depuis l'application.

3. Deux Free Go distincts ne se trouvent pas à proximité immédiate l'un de l'autre et l'association n'a pas l'intention de changer cela (idée d'avoir un Free Go par village/quartier). Un Free Go créé sur la carte My Maps n'est pas déplacé après sa création. **La clé d'identification pour la mise à jour de la base de donnée est donc la position des Free Go, avec une marge de 10m**. Concrètement, cela signifie que les noms et descriptions des Free Go sur My Maps peuvent être modifiés sans autres par le comité. Par contre, si un Free Go est déplacé dans My Maps de plus de 10m, ses données (notamment les photos, menus, gestionnaires, et utilisateurs ayant "favorisé" le Free Go) seront supprimées de la base de donnée.

4. Un Free Go peut avoir plusieurs gestionnaires. Un gestionnaire peut avoir plusieurs Free Go.

5. Il faut faire en sorte que l'association soit gestionnaire de tous les Free Go (compte "admin" / gestionnaire de tous les frigos).

6. L'ajout de cette relation multiple pose la question qu'il faut ajouter la possibilité de choisir le Free Go à gérer depuis la "page d'options". Il est convenu d'avoir un menu déroulant avec le bouton "Gérer mon Free Go".

7. L'utilisation d'*Open Street Map* à la place de *Google Maps API* est approuvée (rien ne change pour la gestion des Free Go dans My Maps).

8. La mandante fait parvenir textes, sponsors et palettes à l'étudiant.

9. En cours de vérification: `Ajout du logo du lieu sur la page de détail du frigo`

## Divers
Concernant le point n° 6 des décisions, il pourrait être souhaité d'avoir des gestionnaires de secteur (secteurs créés sur My Maps). Ces secteurs pourraient être utilisés pour trier le menu déroulant, les Free Go, gestionnaires, etc. Ces points sortent toutefois du cahier des charges et planning établit en début de projet. S'il reste du temps à l'étudiant à la fin du projet, il analysera la demande dans l'optique d'une reprise du projet.

L'étudiant contacte la mandante durant la semaine du 29 mars pour agender la prochaine séance durant la matinée du 7 avril.

*Procès-verbal établi par M. Laipe le 25 mars 2021*