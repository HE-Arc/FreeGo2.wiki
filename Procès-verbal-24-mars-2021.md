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
Le mockup contient une icône d'enveloppe pour le bouton des notifications. L'application doit contenir une icône de cloche à la place.

L'association ne contrôle pas qui utilise les Free Go, il faut donc rajouter la possibilité de créer un compte directement depuis l'application.

Deux Free Go distincts ne se trouvent pas à proximité immédiate l'un de l'autre et l'association n'a pas l'intention de changer cela (idée d'avoir un Free Go par village/quartier). Un Free Go créé sur la carte My Maps n'est pas déplacé après sa création. **La clé d'identification pour la mise à jour de la base de donnée est donc la position des Free Go**. Concrètement, cela signifie que les noms et descriptions des Free Go sur My Maps peuvent être modifiés sans autres par le comité. Par contre, si un Free Go est déplacé dans My Maps, ses données (photos, menu, gestionnaires, utilisateurs ayant "favorisé" le Free Go) sont perdues.

Un Free Go peut avoir plusieurs gestionnaires. Un gestionnaire peut avoir plusieurs Free Go.

Il faut faire en sorte que l'association soit gestionnaire de tous les Free Go (compte "admin" / gestionnaire de tous les frigos).

L'utilisation d'*Open Street Map* à la place de *Google Maps API* est approuvée (rien ne change avec la gestion des Free Go dans My Maps).

La mandante a fait parvenir textes, sponsors et palettes.

En court de vérification: `Ajout du logo du lieu sur la page de détail du frigo`

## Divers
L'étudiant contacte la mandante durant la semaine du 29 mars pour agender la prochaine séance durant la matinée du 7 avril.

*Procès-verbal établi par M. Laipe le 24 mars 2021*
