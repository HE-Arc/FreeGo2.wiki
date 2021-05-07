# Journal de bord - FreeGo WebApp (n° 220) - Kevin Laipe

## Vendredi 07.05.21

### Rapport
Relecture finale et dernières corrections.

### Rendu
Dépôt des fichiers sur le disque de l'école et envoi de mail de confirmation aux mentor et à l'expert

## Jeudi 06.05.21

### Site admin custom
J'ai ajouté un lien vers une view Dajngo sur la page d'accueil de l'admin. Cette view lance simplement le script d'update de la base de données.

Pour connaître les noms des blocks à override dans les templates de l'admin, on peut aller regarder les fichiers [du repo Github de Django](https://github.com/django/django/tree/main/django/contrib/admin/templates/admin).

J'ai également ajouté des informations pour guider l'administrateur sur comment forcer l'update de la DB et ajouter/supprimer des gestionnaires

[[/images/adminpage.png|alt=Page admin|width=360px]]

## Mercredi 05.05.21

### Rapport
Fin du rapport

### Correction de quelques petites choses sur l'application
- Line break de la description My Maps
- Redirect après avoir submit le formulaire de gestion de frigo

### Séance avec la mandante
On a fait une revue de l'application et présenté comment ajouter un gestionnaire de frigo depuis le page admin (info-bulle / guide utilisateur et bouton de mise-à-jour intégrés dans la page admin). Également,ça leur convient que le déploiement chez Infomaniak se fasse après le vendredi 7 mai.


## Mardi 04.05.21

### Rapport
Prise en compte des remarques du mentor.

### Séance avec le mentor et l'expert
La soutenance sera le mercredi 26 mai de 9h à 11h par Teams.


## Lundi 03.05.21

### Rapport
J'ai eu les premières remarques de l'expert qui m'ont permis de corriger quelques éléments du rapport (niveau de langue, position de l'abstract après la page de titre, utilisation d'antidote, etc.)


***


## Dimanche 02.05.21

### Rapport
Fini la rédaction. Il reste à relire, paufiner, faire relire et corriger selons les remarques du mentor et de l'expert.


## Vendredi 30.04.21

### Rapport
Il reste encore les deux derniers chapitres (améliorations et conclusion), le reste est fait.

J'essaierai de finir ça ce weekend.

### Export de la doc Swagger
C'est [ici](https://github.com/HE-Arc/FreeGo2/wiki/Documentation-de-l'API).

### Droits d'API
Je me suis rendu compte que certes, l'update de frigo (méthodes POST, etc) était autorisé uniquement pour les gestionnaires, mais un type authentifié pouvait écrire dans la table des managers et donc s'ajouter les droits...

Donc j'ai ajouté une règle en plus sur la table des managers pour qu'elle soit read-only, sauf pour les administrateurs.

### Déploiement
J'ai également envoyé un mail à Gaël pour lui demander comment il avait fait avec l'hébérgement Infomaniak. C'est un serveur non managé et je n'ai pas encore trouvé comment me connecter en SSH dessus, mais j'ai [cette piste](https://www.infomaniak.com/fr/support/faq/1973/serveur-cloud-non-manage-linux-premiere-connexion-en-ssh) à creuser.


## Jeudi 29.04.21

### Rapport
Fini le chapitre "Problèmes rencontrés"

### Déploiement
J'ai relancé les mandantes, elles ont pu ajouter mon compte Infomaniak au compte pour gérer le nom de domaine application-freego.ch. Je regarde comment si connecter mais j'ai rien trouvé pour SSH pour le moment (mis à part la possibilité d'ajouter une clé SSH mais c'est pas utilisé pour se connecter au serveur... c'est pour les paiements apparement). J'ai essayé aussi la console VNC intègrée mais il y a une maintenance chez infomaniak ce soir donc il faudra réessayer demain.

En attendant j'en discute avec Jordy comme il connait.


## Mercredi 28.04.21

### Séance avec la mandante
Elle m'envoit les credentials Infomaniak ce soir avec les disponibilités des co-présidentes pour la soutenance.

Prochaine séance avec les co-présidentes mercredi 5 mai pour "clôturer" le projet. Faire en sorte d'avoir le guide utilisateur fini pour ce jour là.

### Rapport
Manque la dernière sous-section de la conception. Moitié du chapitre Problèmes rencontrés fait

## Mardi 27.04.21

### Rapport
Premières versions de l'introduction et de l'analyse terminées. 2 sections sur 3 de la conception sont écrites.

### Séance avec le mentor et l'expert
Les priorités pour la dernière semaine sont:
1. Rapport
2. ~~Dons~~
3. Export de la doc
4. Déploiement

Je rappellerai encore une fois à la mandante que la fin du projet est le 7 mai et qu'il faut se dépècher pour avoir les credentials pour le déploiement lors de la séance de demain.

### Paiements TWINT
La mandante a reçu la réponse de RaiseNow qu'on peut sans autre réutiliser le code pour faire des dons depuis deux sites différents. Elle m'a également fait suivre quelques liens qui lui ont été transmis ([Integrate the Widget into your Page ](https://support.raisenow.com/hc/en-us/articles/360001586658-Integrate-the-Widget-into-your-Page)).

En examinant le code source de [https://www.association-freego.ch/dons](https://www.association-freego.ch/dons), je n'ai rien trouvé concernant tamaro (le widget fournit par RaiseNow). En regardant la doc, j'ai pu intégrer le widget tamaro de test avec 

```html
<div class="rnw-widget-container"></div>
<script src="https://tamaro.raisenow.com/rnw/latest/widget.js"></script> 
<script>
    window.rnw.tamaro.runWidget('.rnw-widget-container', {language: 'fr'})
</script>
```

Je suis allé fouiller dans les requêtes faites à l'ouverture de la page de dons du site de Free Go pour voir s'il n'y a pas quelque chose qui se passe de ce côté là. J'ai trouvé un GET vers le host `tamaro.raisenow.com` avec un fichier `/assoc-8c1f/latest/widget.js`.

J'ai donc essayé:

```html
<div class="rnw-widget-container"></div>
<script src="https://tamaro.raisenow.com/assoc-8c1f/latest/widget.js"></script> 
<script>
    window.rnw.tamaro.runWidget('.rnw-widget-container', {language: 'fr'})
</script>
```

Et ça m'affiche le bon formulaire, donc ça me parait bien


## Lundi 26.04.21

### Rapport
Le gros de l'introduction et de l'analyse est écrit, la rédaction de la conception a été commencée.


***


## Vendredi 23.04.21

### Panneau des notifications
On aurait souhaité que les notifications soient un peu plus jolies (groupées en une seule carte par frigo, par exemple) mais je ne vois pas d'implémentation suffisamment rapide à mettre en place avec le temps qu'il reste pour les afficher plus joliment. Je crée donc une issue pour plus tard.

### Liste des bugs connus
J'ai ajouté des issues pour tous les bugs que j'ai pu trouver dans le projet


## Jeudi 22.04.21

### Rapport
J'ai fait la structure de base du [rapport](https://www.overleaf.com/read/tyztsjgmnydj).

### TWINT et hébergement
Comme je n'ai pas eu de nouvelles de la mandante, je l'ai relancée pour savoir si ça avance.

**A faire:**
- [x] Créer des issues pour tous les petits bugs que j'ai pu trouver et que je ne corrigerai peut-être pas d'ici la fin du projet

## Mercredi 21.04.21

### Cronjob du container
J'ai remarqué que mon script d'update de DB n'est pas appelé par cron sur le container.

Je pense que le problème vient de settings.py
```python
CRONJOBS = [
    ('0 0 * * *', 'freego.cron.updatedb')
]
```

En faisant `python manage.py crontab show` j'ai  bien mon job "activé" `4352ef0f6fe98d93b9d2faed8b627705 -> ('*/1 * * * *', 'freego.cron.updatedb', '>> cronjobs.log')`

Mais en tentant de run le cronjob avec `python manage.py crontab run 4352ef0f6fe98d93b9d2faed8b627705`, j'ai l'erreur `ModuleNotFoundError: No module named 'freego.cron'`

J'ai essayé différentes noms de modules. Sachant que ma commande cutom `updatedb` se trouve à `/backend/management/command/updatedb.py` j'ai essayé `backend.management.command.updatedb`, glisser un `.cron` dedans. Aussi essayé `django.core.management.updatedb` et autres mais ça ne marche pas.

Par contre lancer le script avec `python manage.py updatedb` fonctionne.


## Mardi 20.04.21

### Séance avec le superviseur
Il faut un peu accèlérer au niveau du rapport. Je vais essayer d'avoir au minimum la structure du rapport avec les grandes lignes d'ici la fin de la semaine pour avoir un premier retour.

### Rapport
J'ai commencé avec Overleaf [ici](https://www.overleaf.com/read/tyztsjgmnydj)


## Lundi 19.04.21

### Frontend
J'ai utilisé `nextTick()` pour essayer d'améliorer l'affichage des pages. Lorsqu'une page est chargée, une requête est faite sur l'API mais la réponse (et donc changement du DOM virtuel) arrive en "retard" et met l'affichage à jour après coup. Ce qui n'est pas très agréable pour l'utilisateur. `nextTick()` corrige en partie le problème.

### Envoi d'e-mails
J'ai ouvert un compte gmail pour envoyer des mails avec l'application. Ça se passe depuis le formulaire de contact, l'utilisateur écrit son message, renseigne son mail s'il souhaite un jour peut-être reçevoir une réponse. J'ai retiré le mail de la création de compte d'un commun accord avec la mandante. Il est seulement utilisé pour contacter la personne ayant déjà pris contact et certains utilisateurs sont perturbés par le nombre de champs à remplir en créant un compte.


***


## Vendredi 16.04.21

### Authentification JWT
Tout bon pour l'accès aux endpoints avec l'authentification JWT

### Intercepteurs axios pour refresh le JWT
J'ai remplacé la solution bricolage de faire une requête refresh toutes les 5 minutes par l'usage d'intercepteur axios. Maintenant quand le client reçoit une `401 (Unauthorized)`, un refresh est lancé puis la requête qui donnait le 401 aussi.

### Permissions pour l'API
Les endpoints utilisent désormais le token d'authentification pour vérifier que la requête est émise par un utilisateur ayant l'autorisation de faire l'action (POST, PATCH, DELETE).

### Déploiement sur le container
Pour bien finir la semaine !


## Jeudi 15.04.21

### Images du formulaire
POST et DELETE marchent correctement.

J'ai voulu faire une UI qui affiche toutes les images (celles déjà sur la DB + celles qui viennent d'être ajoutées par l'utilisateur) et l'utilisateur peut cliquer sur les images pour les griser. Seules les images non-grisées se retrouveront sur la DB une fois le formulaire envoyé, les autres seront supprimées ou simplement pas postées.

Il a fallu donc un affichage réactif. Et j'ai opté pour quelque chose qui, à postériori, me parait casse-gueule: des arrays. Les arrays ne sont pas vraiment réactifs, si je change une valeur à l'intérieur par `array[1] = x`, Vue.JS ne met pas l'affichage à jour. Il faut à la place faire `Vue.set(array, 1, x)`. De plus mon component Vue pour ce formulaire est devenu un peu monstrueux.
Si c'était à refaire, je tenterais avec des [dynamic props](https://jwkicklighter.com/posts/pass-props-to-dynamic-vue-components/).

### Formulaire - menus et allergènes
J'avais cassé quelque chose quand j'avais touché au formulaire la semaine passée. C'est réparé mais ça ressemble à un hotfix sale. Le two-way binding posait problème avec mes props. J'ai gardé l'ancienne solution, mais avec `.sync` ça serait certainement mieux et plus compréhensible...

### JWT sessionStorage
sessionStorage me parait un bon compromis, le token est accessible dans l'onglet de l'application jusqu'à ce qu'il soit fermé.

J'ai fait en sorte de protèger les endpoints `/manager/` et `/favorite/`, il reste encore le `/notification/` où axios n'est pas d'accord pour une raison obscure de manger le token pour le mettre dans l'en-tête de la requête.


## Mercredi 14.04.21

### Séance avec la mandante
J'ai présenté les derniers avancements. Nous avons discuté des dons via TWINT, elle va demander à RaiseNow si c'est possible d'utiliser leur formulaire (option "free") sur un deuxième site. Si oui, elle m'enverra le snippet de code pour ajouter ce formulaire. Si non, nous aviserons avec par exemple le plan de secours de faire un lien "dur" vers [https://www.association-freego.ch/dons](https://www.association-freego.ch/dons).

La demande du logo de l'emplacement du frigo est comme je l'avais comprise: ajouter le logo de l'établissement qui hébèrge le frigo sur la page de détails et éventuellement sur les notifications pour que l'utilisateur ait une aide visuelle supplémentaire pour reconnaître les frigos.

Elle me donnera les accès pour l'hébérgement chez Infomaniak une fois qu'elle les aura récupèrés. À savoir que Gaël m'a forward un mail concernant l'expiration du/des certificats SSL/TLS du domaine "application-freego.ch" (22 avril).

Nous avons passé en revue les objectifs du cahier des charges ainsi que les autres points relevés hier avec le superviseur:

1. ~~POST des images~~
2. ~~Gestionnaires (doc, rôle...)~~
3. ~~Droits d'API (se servir du JWT pour protèger les endpoints)~~
4. ~~Envoi de mails avec le bouton "Nous contacter"~~
5. Panneau des notifications
6. 404 lors qu'on revient sur le site depuis un des sponsors
7. Dons TWINT
8. ~~Overlay~~
9. Rapport
10. Export de la doc Swagger
11. Affichage des notifications lorsque l'utilisateur est connecté
12. ~~Refresh du JWT avec les intercepteurs axios~~
13. Sectorisation des frigos
14. Popups décentrés
15. Treeviews qui s'ouvrent tous quand on clique sur le premier
16. Centrer la carte sur la position de l'utilisateur

Avec le déploiement chez Infomaniak en suspens/parallèle.

Cette liste est également ordrée sur le kanban du projet.

La prochaine séance est agendée pour le mercredi 28 avril à 10h.

### POST des images
Je n'ai plus le problème du CSRF token et je peux POST des images avec mon frontend.

L'idée que j'avais de base était de delete toutes les photos du frigo et de les remplacer avec celle du formulaire. Comme le formulaire est rempli avec les anciennes données, ça me semblait être un plan pas trop mal.

Toutefois j'ai remarqué que le GET des images pour remplir le frigo me donnait l'url de l'image et non l'image encodée en base64. J'ai fait pas mal de recherches pour essayer de faire que la réponse soit en base64 ou alors d'encoder l'image en base64 via l'url (côté frontend). Mais je n'y suis pas arrivé.

Je suis ensuite tombé sur [cette issue](https://github.com/Hipo/drf-extra-fields/issues/22#issuecomment-253253086) qui dit que c'est quelque part voulu que le GET ne retourne pas quelque chose que l'ont peut POST derrière pour update et que c'est un "problème" connu et qu'ils sont prenneurs de PR.

Donc workaround: ne pas POST les vieilles images. Ne pas DELETE tout et seulement les id qui ne seront plus dans la liste des vieilles images.

Morale de l'histoire: **aller voir les issues de la bibliothèque utilisée dès que y a quelque chose qui n'est pas résolu en 15 min**

**A faire:**
- [x] Faire du frontend pour que l'utilisateur comprenne comment les photos sont sauvegardées (ajout de photos grâce au bouton d'appareil photo => preview directement en dessous, clic sur les preview pour les griser/entourer de rouge => pour les DELETE ou ne pas les POST)


## Mardi 13.04.21

### Séance avec le superviseur
On a décidé qu'il faut mettre un ordre de priorité et en discuter avec la mandante, vu qu'on se rapproche de la fin du projet.

J'ai ajouté et ordonné les tâches dans le [kanban du projet github](https://github.com/HE-Arc/FreeGo2/projects/1).

Également, il est temps de commencer la rédaction du rapport pour que je puisse donner un premier jet aux superviseur/expert et avoir ainsi un retour avant la fin.

### Création de compte
J'ai ajouté une page de sign up pour faire de la création de compte basique. Il y a moyen de faire bien mieux, comme par exemple faire valider l'adresse email à l'utilisateur avant "d'activer" son  compte. Mais pour le moment ce sign up basique me convient.

Avec django_rest_framework_simplejwt, on ne peut pas supprimer un utilisateur depuis le panneau admin si ce dernier a un outstanding token. Pour contourner ce problème, on peut les supprimer à la main comme c'est [suggéré ici](https://github.com/jazzband/django-rest-framework-simplejwt/issues/201#issuecomment-597061624).

### Treeview des allergènes
Je me suis un peu perdu dans ce que je voulais faire (corriger le POST des images et ce problème de CSRF) et j'ai corrigé le parsing des allergènes pour les afficher correctement dans le treeview et sans casser le formulaire du gestionnaire du frigo.

### POST des images
Je me suis replongé dans le problème et j'essaie différentes approches (formData(), base64...). Je verrai pour régler ça demain.

**A faire:**
- [x] POST de photos


## Lundi 12.04.21

### Paiements TWINT
Je me suis renseigné comment implémenter les [paiements TWINT sous forme de dons](https://www.twint.ch/fr/clients-prives/fonctions/don/) et testé comment ça marche sur les site de Caritas et de la REGA smartphone/desktop (point de vue UX). Certaines grandes oeuvres de bienfaisance se trouvent directement dans TWINT+ (dans l'application smartphone TWINT), peut-être ça pourait être une possibilité pour Free Go ? Par curiosité je suis allé voir comment le site de l'association faisait pour les dons (me souvenant que l'application faite par Gaël avait simplement un IBAN pour faire un virement "à la main") et je vois que le site de Free Go implémente déjà la [possibilité de faire un don](https://www.association-freego.ch/dons) avec [RaiseNow](https://support.raisenow.com/hc/en-us/articles/115005287689-How-to-use-the-Pay-API). 

De ce que je comprend dans les grandes lignes, RaiseNow fournit une API à laquelle on envoit une requête POST depuis notre frontend avec notre clé d'API (fournie par RaiseNow, ou alors c'est notre clé de notre backend ? dans tous les cas c'est quelque chose qui identifie l'Association Free Go pour un paiement via RaiseNow). Ensuite l'API RaiseNow pratique la sorcellerie auprès du "payment provider" (la banque de Free Go, ou une couche d'abstraction de cette banque), dans notre cas l'application TWINT s'ouvre et invite l'utilisateur à confirmer le don. Ensuite l'application TWINT se ferme et on reçoit une réponse à notre POST avec le statut du paiement, qui nous permet de rediriger l'utilisateur sur une page de confirmation que son don à bien été reçu.

En examinant leur offre, je vois que l'option "free" (5% de frais divers + 0.25CHF par transaction) est limitée à un seul formulaire. Je ne suis pas sûr de ce qu'ils entendent par formulaire... Peut-être que le formulaire qui envoit le POST sur l'API RaiseNow doit être un formulaire sous forme de widget fourni par RaiseNow ? Le même "formulaire" peut-il être utilisé depuis plusieurs site différents ?

Egalement la doc parle à quelques endroit d'epik mais je trouve pas vraiment d'infos. Google me trouve le [package npm](https://www.npmjs.com/package/@raisenow/epik) mais y a pas de readme ou de doc... un peu ironique pour un E-Payment _Integration Kit_...

Comme l'association semble déjà avoir fait les démarches pour l'implémentation des dons sur leur site, je demanderai à la mandante ce qu'ils ont du faire et faire le nécessaire pour transporter ça sur l'application.

**A faire:**
- [x] Investiguer le problème CSRF pour le POST de photos


***


## Vendredi 09.04.21

### Frontend
J'ai pu corriger la taille des popups mais maintenant le premier popup ouvert est décentré. Le suivants par contre sont corrects...

### Authentification - JWT
L'idée que j'ai adopté est de générer le token access/refresh au moment de la connexion du client. L'access est valable 5 min avant d'être invalidé par le backend, le refresh permet de regénérer un access et refresh est valide pour 24h (par défaut). Le frontend lance un setInterval au moment de la connexion (réussie -> réponse 200) pour lancer une requête refresh toutes les 5 minutes.

Cela permet au client de ne pas se prendre une 401 au milieu de son utilisation du site (sauf s'il reste sur le site jusqu'à ce que son refresh périme -> 24h), sans devoir ré-entrer ses identifiants. Après 24h, il est obligatoire de se reconnecter avec ses identifiants.

**L'autre idée est de faire une requête refresh avant chaque requête qui nécessite une authentification... c'est peut-être une meilleure idée mais pour le moment je pars sur la première.**

Pour l'instant je garde l'option de stocker le token dans le store Vuex, l'inconvénient est que F5 la page (ou fermer (kill) le navigateur sur smartphone) va clean le store Vuex et donc l'utilisateur doit se reconnecter. Le refresh est peut-être acceptable comme c'est une SPA ? Et peut-être que PWA peut maintenir le store Vuex correctement sur smartphone ? (j'ai pas encore touché au PWA pour le moment)

### Déploiement
Les derniers avancements sont tous déployés sur le [container](https://tb220.srvz-webapp.he-arc.ch) (username et password: test)

**A faire:**
- [x] Investiguer le problème CSRF pour le POST de photos


## Jeudi 08.04.21

### Frontend
- [x] Page d'accueil responsive comme il faut
- [x] Amélioration de l'affichage des sponsors sur desktop (ajout de breakpoints)
- [x] Fix le routing des liens entre la carte et les pages de détails de frigos (mais j'ai cassé les popups)

Le fichier geojson est lu pour chaque marker (frigo) à l'intérieur, une requête est faite pour obtenir l'id du frigo et donc obtenir la route et faire le lien. Ça ne marchait pas à 100% avant parce que j'avais court-cicuité Vue.js en injectant du html directement dans les popups leaflet, et ça forçait un rechargement de la page comme ça ne passe pas par le router Vue.js qui s'occupe de la partie SPA.

```javascript
onEachFeatureFunction() {
  return (feature, layer) => {
    if (feature.geometry.type == "Point") {
      getAPI.get('/fridge/', {
        params: {
          name: feature.properties.name
        }
      })
      .then(response => {
      // Yikes, html...
        layer.bindPopup(
          "<h3>" +
          feature.properties.name +
          "</h3><a href=\"http://localhost:8080/fridge/" +
          response.data[0].id +
          "\">Voir le Free Go</a>",
          { permanent: false, sticky: true }
        )
      })
      .catch(err => {
        console.log(err)
      })
    }
  }
}
```

```javascript
onEachFeatureFunction() {
  return (feature, marker) => {
    if (feature.geometry.type == "Point") {
      marker.bindPopup(
        () => this.$refs.popup.$el // Better, popup is a custom vueJS component that we feed with this.fridge
      )
      marker.on('click', () => {
        this.showPopup = true
        getAPI.get('/fridge/', {
          params: {
            name: feature.properties.name
          }
        })
        .then(response => {
          this.fridge.name = response.data[0].name
          this.fridge.id = response.data[0].id
        })
        .catch(err => {
          console.log(err)
        })
      })
    }
  }
}
```

Maintenant c'est mieux.

### Authentification JWT
Je me suis repenché sur la question de JWT. Pour le moment je n'utilise que le champ `access` du token. Ce qui fait que l'utilisateur n'est plus authentifié après 5 min (`access` est valable pendant 5 minutes par défaut). Le deuxième champ que je n'utilise pas encore est `refresh`. Il est valable 24h et permet de refresh son `access`. Passé 24h, il faut à nouveau se login avec ses identifiants. [Source](https://simpleisbetterthancomplex.com/tutorial/2018/12/19/how-to-use-jwt-authentication-with-django-rest-framework.html)

J'ai la route et la logique, me reste encore à décider quand et comment l'utiliser. Après quelques recherches je vois qu'axios à quelque chose qui s'appelle des interceptors, en survolant je comprend que l'idée est quand l'utilisateur reçoit une réponse 401 (parce que son `access` n'est plus valide) on envoit un `refresh` pour réobtenir son `access` avant de refaire la requête qui avait répondu 401. [Ça](https://stackoverflow.com/questions/53442693/where-should-i-store-jwt-token/53442835) et [ça](https://blog.bitsrc.io/setting-up-axios-interceptors-for-all-http-calls-in-an-application-71bc2c636e4e)

Également, le token est actuellement enregistré sur le store Vuex, ce qui veut dire qu'un refresh de la page va supprimer le token et donc déconnecter l'utilisateur. Ce qui me parait le mieux serait d'enregistrer le token dans un cookie http only mais il faut encore que j'aille chercher plus d'infos là-dessus...


**A faire:**
- [x] Les popups des markers de la maps ont une taille foireuse avec le bouton qui dépasse
- [x] Déployer les derniers avancements sur le container
- [x] Investiguer le problème CSRF pour le POST de photos

## Mercredi 07.04.21

### Backend sert correctement le fichier geojson
J'ai overwrite la méthode get pour le geojson dans le serializer DRF. L'idée vient [d'ici](https://stackoverflow.com/questions/42874638/django-rest-framework-how-to-download-image-with-this-image-send-directly-in-t) et pourra aussi être utilisée pour les images comme c'est ça base64 dont Maël avait parlé au début du projet !

```python
class KmlFileSerializer(serializers.ModelSerializer):
    create_time = serializers.DateTimeField(read_only=True, format='%Y-%m-%d %H:%M:%S')
    geojson_file = serializers.SerializerMethodField()

    class Meta:
        model = KmlFile
        fields = '__all__'

    def get_geojson_file(self, obj):
        f = open(obj.geojson_file.path, 'rb')
        geojson = File(f)
        data = geojson.read()
        f.close()
        return data
```

### Markers leaflet
Le problème vient de l'icône qui est encodée `data:image/png;base64,iVBORw0K[...]RK5CYII=")marker-icon.png`. Il faut s'arrêter après le `=` et avant la `)` pour pouvoir afficher l'icône.

Un commentaire de cette [issue leaflet](https://github.com/Leaflet/Leaflet/issues/4968#issuecomment-483044484) propose ça comme solution avec vue2-leaflet et ça marche.

### Navigation vers les pages de détails des frigos depuis la map
Je peux comparer les données du geojson avec celles de l'API pour mettre des liens vers les pages de détails dans les popups de la map.

### Vuetify
Le bouton d'info est maintenant affiché par-dessus la map et la map est recouverte par l'overlay (quand il est actif). Je continuerai demain sur cette lancée en faisant en sorte que la map soit toujours "fullscreen moins header/footer/slider" et que ça soit proprement responsive.

**A faire:**
- [x] Investiguer le problème CSRF pour le POST de photos
- [x] Faire en sorte que le component de la map prennent l'entièreté de l'espace restant, ni plus ni moins


## Mardi 06.04.21

### Leaflet et geojson
J'essaie de trouver ce qui va pas avec le geojson.

Ça ça marche (sauf les markers), c'est ce qui est utilisé dans la [doc de vue2-leaflet](https://vue2-leaflet.netlify.app/components/LGeoJson.html#demo).
```javascript
const response = await fetch('http://127.0.0.1:8000/backend/media/kml/2021/04/06/myMaps.geojson')
this.geojson = await response.json()
```

En appelant l'endpoint pour avoir le fichier à jour de l'API...
```javascript
const response = await fetch('http://127.0.0.1:8000/backend/kmlfile/');
console.log(response)
```
... ça donne une réponse un peu inattendue
```
Response
  body: ReadableStream { locked: true }
  bodyUsed: true
  headers: Headers {  }
  ok: true
  redirected: false
  status: 200
  statusText: "OK"
  type: "cors"
  url: "http://127.0.0.1:8000/backend/kmlfile/"
  <prototype>: ResponsePrototype { clone: clone(), arrayBuffer: arrayBuffer(), blob: blob(), … }
```

En essayant avec axios (au lieu de fetch), en allant chercher directement le geojson, cela fonctionne (sauf les markers):
```javascript
getAPI.get('/media/kml/2021/04/06/myMaps.geojson')
.then(response => {
    this.geojson = response.data
})
.catch(err => {
    console.log(err)
})
```

Et en passant par l'endpoint...
```javascript
getAPI.get('/kmlfile/')
.then(response => {
    console.log(response.data[0].geojson_file)
    this.geojson = JSON.parse(response.data[0].geojson_file)
})
.catch(err => {
    console.log(err)
})
```
...le console.log(...) retournant le lien pour `http://127.0.0.1:8000/backend/media/kml/2021/04/06/myMaps_lJ0RAEs.geojson`. J'ai essayé de mettre ça dans un `JSON.parse(...)` mais ça retourne une `SyntaxError: JSON.parse: unexpected character at line 1 column 1 of the JSON data`

Je vais encore voir demain si c'est pas quelque chose côté DRF qu'il faut changer pour servir le fichier correctement et si ça ne donne rien je demanderai de l'aide et passerai sur la question des markers cassés en attendant.

Une chose qui me fait penser que le backend ne fait pas le travail comme il faudrait est que, selon l'exemple de vue2-leaflet, https://rawgit.com/gregoiredavid/france-geojson/master/regions/pays-de-la-loire/communes-pays-de-la-loire.geojson sert les données "brutes". Là où mon backend sert un fichier (wizard pour télécharger myMaps.geojson).

Toutefois, c'est le même wizard lorsque je vais chercher le fichier avec http://127.0.0.1:8000/backend/media/kml/2021/04/06/myMaps.geojson...

**A faire:**
- [x] Investiguer le problème CSRF pour le POST de photos
- [x] Vérifier que le backend sert correctement le fichier geojson
- [x] Afficher les markers du geojson

## Lundi 05.04.21

### Apparence de l'application
J'ai customisé le [thème Vuetify](https://vuetifyjs.com/en/features/theme/) avec la palette fournie par la mandante, changé le texte d'accueil et ajouté un component pour les sponsors.

### Frontend - Open Street Map / Leaflet
Après avoir essayé Leaflet et leaflet-omnivore et m'être rendu compte que les icônes dans le fichier kml ne voulaient pas s'afficher, je suis passé sur vue2-leaflet. 

vue2-leaflet par contre n'aime pas le kml donc j'ai ajouté un fichier geojson généré à partir du kml au backend, en utilisant kml2geojson (utilitaire python).

Ça ne marche pas encore, quand je get l'API pour avoir le fichier geojson, vue2-leaflet pense que je lui passe un string. Ça devrait pas prendre trop long à résoudre mais je regarderai ça demain.

**A faire:**
- [x] Investiguer le problème CSRF pour le POST de photos
- [x] Apprendre à vue2-leaflet qu'il faut ouvrir l'url du geojson pour avoir le geojson


***


## Vendredi 02.04.21

### Prochaine séance
J'ai envoyé un mail à la mandante pour agender la séance du 7 avril à 11h.

**A faire:**
- [x] Investiguer le problème CSRF pour le POST de photos


## Jeudi 01.04.21

### Notifications
Le nombre de notifications s'affiche à côté de la cloche. Je ne gère pas encore la mise-à-jour de ce nombre dans le cas où une notification arrive pendant que l'utilisateur est connecté ([issue 30](/HE-Arc/FreeGo2/issues/30)).

### Documentation API
J'ai une page de doc Swagger [drf_yasg](https://drf-yasg.readthedocs.io/en/stable/readme.html) et une Redoc pour la documentation de l'API

### Milestone du 1er avril
Je pense que le minimum syndical est atteint au niveau des features, il faudrait faire des tests par contre...
Il y a aussi des features lacunaires (par exemple les photos qui ne peuvent pas être uploadées pour le moment) mais la base me parrait bonne.

### Hébergement chez Alter&Go
Jordy me dit qu'ils sous-traitent l’hébergement chez Infomaniak ou SwissCenter et qu'ils n'ont pas d'expérience avec la gestion d'app Django (ils bossent surtout avec des backends PHP, parfois Node.js) et qu'ils ne seront par conséquent pas les mieux placés pour gérer l'application une fois déployée.

### Secondary Key pour la table des favoris ?
L'idée était de garantir au niveau de la DB (SQL) que chaque couple fridge/user soit unique.

Après quelques [recherches](https://stackoverflow.com/questions/20668291/foreign-keys-vs-secondary-keys/20669172), je me dis que c'est pas tout à fait ce à quoi je pensais et que je m'éparpille peut-être un peu...

**A faire:**
- [x] Investiguer le problème CSRF pour le POST de photos


## Mercredi 31.03.21

### Formulaire
J'ai un problème avec le POST des photos. `CSRF token not set` alors qu'il est dans le header de la requête.

### Notifications
C'est fait avec une table qui ressemble très fort à celle des managers et celle des favoris.

La page des notification affiche des cartes avec le nom du frigo, la description du manager et un bouton pour supprimer la notif.

Je pourrais encore améliorer ça avec l'image du lieu (à discuter avec la mandante si j'ai bien compris cette demande), afficher les informations concrètes qui ont changé, éviter d'avoir 30 notifs pour le même frigo si le gestionnaire se trompe 30 fois dans l'update de son frigo...

Mais ça me parait pas mal pour un premier jet.

**A faire:**
- [x] Changer le skin du bouton des notifications lorsqu'on en a
- [x] Investiguer le problème CSRF pour le POST de photos


## Mardi 30.03.21

### Favoris
Concernant le GET retournant un queryset vide pour signaler l'absence du favori user/fridge et le code de retour REST, je pense que 404 n'est pas bon dans le sens où la requête n'est pas un _échec_. L'objet "favori" étant conceptuellement une valeur booléenne, il est quelque part défini par son absence (ou sa présence). C'est donc un _succès_ (2xx).

Le choix reste donc entre 200_OK et 204_NO_CONTENT. Je penche plutôt vers 200 avec un queryset vide (donc la réponse en elle-même n'est pas vide... eh) car 204, conceptuellement n'a pas de contenu tout court et sert plutôt à notifier le succès d'une requête qui n'a pas de réponse (un DELETE, typiquement)

Sources: [requête sans paramètres](https://stackoverflow.com/questions/13366730/proper-rest-response-for-empty-table), [requête pour un id précis](https://stackoverflow.com/questions/11746894/what-is-the-proper-rest-response-code-for-a-valid-request-but-an-empty-data)

### Formulaires
Pour le pré-remplissage du formulaire avec les données JSON qui posaient problème (ajout de reactive getters/setters dans la structure du JSON), j'ai l'impression que le problème venait du fait que j'utilise l'objet JSON comme v-model dans le template VueJS. J'ai contourné le problème en lisant le json et extrayant les données intéressantes dans des tableaux avant de passer ces derniers au template.

Le formulaire est entièrement pré-rempli avec les anciennes données.

Le PATCH des frigos depuis le formulaire du gestionnaire est fait pour les menus/allergènes et la description.

### Séance avec le superviseur
Discussions autours des codes de réponse REST, de ce JSON vueJS étrange et l'unicité d'une clé secondaire dans la DB.

La séance de la semaine prochaine (6 avril) est déplacée à 11h.

**A faire:**
- [x] Ajouter les photos dans le PATCH
- [x] Et après on est enfin bons pour s'attaquer aux notifs !
- [x] Vérifier pour faire une secondary key unique pour la DB (table _Favorite_)
- [x] Demander à Jordy si Alter&Go fait de l'hébérgement


## Lundi 29.03.21

### Favoris
J'ai mis un peu de temps à comprendre comment faire ça de la manière la plus "élégante" possible.

Au final j'ai simplement un POST ou un DELETE qui est appelé lorsqu'on clique sur le bouton "favori". Lorsqu'on created() la page (cf [cycle de vie VueJS](https://v3.vuejs.org/guide/instance.html#lifecycle-diagram)), il y a un GET sur la table des Favorites avec les paramètres "user" eet "fridge" afin de vérifier si la table contient déjà cette entrée. Si oui, l'icône du bouton "favori" est "allumée" et le clic provoque l'envoi du DELELTE. Si non, "éteint" et envoi le POST.

**Trucs certainement à améliorer:**
- [x] Si c'est possible, garantir au niveau de Djang que deux lignes identiques (couple user/fridge) ne peuvent pas se trouver dans la table Favorites
- [x] Le GET retourne un queryset (tout ce qui match le couple user/fridge). Retourner un seul objet Favorite directement à la place _Edit (01.04.21): Je pense que c'est mieux de le laisser comme ça niveau API et laisser le frontend s'occuper de gérer le queryset lui-même_
- [x] Le GET retourne un queryset vide s'il n'y a pas de Favorite correspondant au couple user/fridge. Peut-être renvoyer une 404 serait plus sage ?

### Déploiement 
J'ai pull les changements de la matinée sur le container. Du coup maintenant on peut mettre et enlever des frigos des favoris.

### Formulaires
J'essaie d'améliorer le formulaire de gestion du frigo en pré-remplissant les champs. C'est bon pour la description mais j'ai de la peine à unpack les menu (du JSON). Je n'ai pas encore essayé les photos.

Je pense reprendre demain en commençant plutôt par du backend et gérer un PUT avec ce formulaire.


***

## Vendredi 26.03.21

### Favoris
Ajouté l'ID du user au token d'authentification.

Fait en sorte que le backend réponde à une requête avec des paramètres user et fridge sur les favoris ([...]/favorites/?user=1&fridge=23).

Ceci pour pouvoir changer le skin du bouton favori. Mais je me dis que j'ai mal pensé mon truc parce qu'il y a qq frames où le skin n'est pas forcément le bon (le temps que la promesse axios soit remplie). J'ai ajouté une issue au projet pour corriger ça.

**A faire:**
- [x] Finir la requête PUT quand on clique sur le bouton favori


## Jeudi 25.03.21

### [Déploiement](déploiement) - config
On a fait le déploiement sur le container à deux avec Jordy hier soir. Un des problèmes venait effectivement de uwsgi et de l'environnement virtuel python. On l'a contourné en réinstallant uwsgi dans le venv avec `pip install uwsgi`. 

Un autre problème était les permissions sur le fichier de log de uwsgi. Il faut que ça appartienne à poweruser.

Une mauvaise manip nous a fait `rm /tmp/uwsgi.sock` qui voulait pas se regénérer en faisant `sudo sv restart uwsgi`. L'astuce "bête qui marche" était de `touch /tmp/uwsgi.sock` pour créer ce "fichier/socket" avant de restart uwsgi.

De plus, on a pompé la solution de [Perroquet](https://github.com/HE-Arc/Perroquet/wiki/D%C3%A9ploiement#configuration-du-serveur) pour mettre frontend et backend dans le même container.

### Déploiement - correction de bugs
La page de détail des frigos reçevait une 404 de la part de l'API et le mapState vuex cassait l'affichage.

Pour la 404, c'était un "/" final qui manquait (`host/backend/fridge/x` vs `host/backend/fridge/x/`). En local, l'url sans "/" était redirect sur l'url avec "/". Donc j'avais une 301 puis une 200. Sur le container c'était direct 404.

Pour le mapState de vuex, c'est surtout que je connais pas vuex et que il n'y avait pas lieu d'utiliser mapState. Simplement store les données dans data du component vuejs est suffisant comme j'en ai pas besoin à l'extérieur du component (justement ça qui explosait les données à afficher - le state global était modifié sans que je comprenne ce qu'il se passe).

Également, ne pas oublier de désactiver le cache du navigateur et de spam ctrl-shift-r pour vider le cache.

Du coup ça marche sur le [container](https://tb220.srvz-webapp.he-arc.ch/). De ce que je sais, il reste encore à gérer correctement les variables d'environnement correctement (le .env de django-environ ne marche pas sur le container, et côté vuejs j'ai pas réussi à faire marcher le .env... [issue 27](/HE-Arc/FreeGo2/issues/27)). Mais pour le moment j'ai eu ma dose de problèmes de config.

**A faire:**
- [x] Favoris


## Mercredi 24.03.21

### Déploiement
J'ai pris contact avec Jordy Crescoli qui me propose son aide pour le déploiement. J'ai demandé au labinfo de me recréer le container. J'ai un peu graillé dans le container pour voir si j'arrive à relancer uwsgi en m'inspirant de ce que d'autres groupes ont fait ([Perroquet](https://github.com/HE-Arc/Perroquet) ou [Menu Finder](https://github.com/HE-Arc/menu-finder/) par exemple) mais sans succès.

### Séance avec la mandante
Le [PV](PV-24.03.21) est disponible. J'ai toutefois oublié d'éclaircir un point avec la mandante, je le fais par mail et j'enverrai ensuite le PV par mail à tout le monde.

**A faire:**
- [x] Refaire le déploiement quand le nouveau container sera dispo
- [x] Envoyer le PV une fois finalisé
- [x] Favoris


## Mardi 23.03.21

### Déploiement - séance avec le superviseur
Il faut installer postgres sur mon container (pas possible de lancer l'extension postGIS sur le container postgres commun). J'ai fait ça, ça semble marcher, le migrate est passé.

Je peux lancer `python manage.py runserver` et `npm run serve` (ou plutôt `npm run build` puis `npm run serve`), mais après ça je suis perdu sur ce qu'il reste à faire (toujours une 502 sur [https://tb220.srvz-webapp.he-arc.ch/](https://tb220.srvz-webapp.he-arc.ch/)). J'ai donc demandé de l'aide aux superviseur/expert et également à Jordy comme peut-être il a une idée de ce qu'il se passe comme il a également installé postgres/postGIS sur ces containers (si le problème est lié).

### Ajout d'une page avec des notes de déploiement
C'est pas propre mais c'est les grandes lignes de ce qu'il faut faire (qui devrait marcher) pendant le déploiement.


## Lundi 22.03.21

### Script d'update de la DB
Le script d'update de la DB (qui devra être lancé toutes les nuits pour update la DB en fonction du kml) est un peu plus intelligent qu'avant. Il récupère les frigosDB se trouvant à moins de 10m du frigoKML:
* s'il n'y en a pas, le frigo est créé dans la DB
* s'il y en a un, les nom et description sont mis à jour

Enfin, toutes les entrées de la table Fridge qui n'ont pas été touchées par le script sont supprimées

### Déploiement
Erreur avec la DB après l'installation de geos, proj4, gdal, postgis depuis les sources: `django.db.utils.OperationalError: could not open extension control file "/usr/local/share/postgresql/extension/postgis.control": No such file or directory.`

Certainement que quelque chose est mal installé. J'ai demandé de l'aide au mentor/expert.

**A faire:**
- [x] Déploiement - DB


***

## Vendredi 19.03.21

### Config Django
J'ai ajouté une configuration minimale pour ne pas donner la clé secrète du projet en utilisan [django-environ](https://django-environ.readthedocs.io/en/latest/). J'ai également lu quelques [articles](https://djangostars.com/blog/configuring-django-settings-best-practices/) sur le sujet comme c'est un sujet important auxquel je ne me suis pas encore spécialement intéressé.

### Début de déploiement
J'ai clone le projet sur le container et install les packages via pipenv, gdal pose encore problème. Il faut aussi set up la DB.

**A faire:**
- [x] Déploiement - DB
- [x] Modifier le script de la commande custom pour vérifier la présence de frigos et uniquement modifier ce qu'il faut dans la DB


## Jeudi 18.03.21

### Frontend
Problème du treeview résolu, il faut que les keys du json/dict soient *items* à la racine puis *name* et *children* dans les noeuds en dessous.

Ajout de champs dynamiques au formulaire de gestion du frigo pour ajouter les menus et allergènes.

### Backend
Ajout d'une table Favorite et exposition via l'API. Je me suis également rendu compte qu'il faudrait ajouter un champ "manager" pour les frigo, parce que la vue ManageFridge (formulaire du gestionnaire) aurait besoin d'être pré-remplie avec les données déjà présentes sur la DB.

**A faire:**
- [x] Déploiement
- [x] Modifier le script de la commande custom pour vérifier la présence de frigos et uniquement modifier ce qu'il faut dans la DB


## Mercredi 17.03.21

### Frontend
Révision de la structure DOM de la partie vuetify pour corriger les problèmes de components qui se retrouvaient derrière l'app-bar ou la navbar. Le frontend utilise maintenant correctement v-container/row/col pour afficher les components.

Ajout d'un file input pour les photos dans le formulaire du gestionnaire, il y a également une preview de l'image mais pour le moment une seule photos est visible en preview (même si le champs accepte plusieures photos).

J'ai essayé pour le moment sans succès d'utiliser des treeviews vuetify pour afficher les menus. Je suspecte que le problème vient de la façon dont les json sont stockés sur la DB.

### API REST
J'ai commencé à réfléchir concrètement quels endpoints sont nécessaires par rapport aux pages affichées par le frontend.
1. /fridge/x et /manage doivent taper dans un endpoint qui expose toutes les informations du frigo x ou géré par l'utilisateur
2. /favorites doit exposer name et éventuellement une des deux descriptions de tous les frigos "favoris"
3. /images/x certainement nécessaire mais à voir comment ça se passe avec base 64
4. /notifications ? Je pense qu'il y aura une table "favorites" dans la DB avec id d'un utilisateur et id d'un frigo, puis une autre table "notifications" avec id d'un favoris (couple user-fridge) et la notif. Chaque notification sera dans cette table
5. /home ? Avec la sectorisation des frigos, il faudra un endpoint pour exposer ceux qui sont dans un certain rayon

**A faire:**
- [x] Modifier le script de la commande custom pour vérifier la présence de frigos et uniquement modifier ce qu'il faut dans la DB

## Mardi 16.03.21

### Séance avec le superviseur
Ce qui a été fait lors de la dernière semaine:
- Vuetify
- Images exposées par l'API
- Utilisation de Google Maps API pour la carte
- DB postgis avec coordonnées géographiques
- Ecriture d'un script python pour récupèrer le .kml de My Maps et peupler la DB
-> Première milestone (MVP) atteinte

Ce qui a été discuté:
- Utiliser Open Street Map à la place de Google Maps API
- Pour identifier les frigos lors de l'update des données de la DB avec le .kml, il ne faut pas faire une égalité stricte mais un seuil
- Eclaircir avec la mandante comment se passent les changements de frigos lorsqu'elle modifie la My Maps
- Est-ce que deux frigos peuvent être très proches ? A voir avec la mandante

La suite du projet:
- Déploiement (script à la main ?, Github actions ?, Capistrano ?)
- Vuetify (correction des bugs, utilisation des v-container, treeview pour le json...)
- Système de notifications
- Documentation de l'API avec Swagger, APIary (tâche à décomposer: comment faire mieux qu'avant ?)

### Google Maps API
J'ai continué à chercher des infos pour me faire une idée du nombre de chargements de cartes et de quelles cartes seraient utilisées dans notre cas mais je n'arrive pas vraiment à comprendre et me faire une idée. Je pense plutôt passer à Open Street Map.

### Planification de la prochaine séance avec la mandante
L'[ordre du jour du jour](ordre-du-jour-24-mars-2021) a été envoyé à la mandante. La séance est proposée pour le mercredi 24 mars.

### Ajout d'issues
J'ai ajouté des issues pour les différents bugs à corriger et amélioration à faire après avoir atteint ce MVP.

**A faire:**
- [x] Formulaire de gestion du frigo - photos
- [x] Modifier le script de la commande custom pour vérifier la présence de frigos et uniquement modifier ce qu'il faut dans la DB


## Lundi 15.03.21

### Mise à jour de la DB selon fichier kml
La question est "Comment identifier quel frigo du fichier kml correspond à quel frigo de la DB ?"

Les données du kml pour chaque frigo sont: nom, description, coordonnées. La description change régulièrement, je suspecte le nom de changer également (pas à l'abri de mal orthographier le nom du lieu). Je pense que les coordonnées sont le moins susceptibles de changer donc j'aurai tendance à utiliser ça comme identifiant, peut-être avec un [geohash](https://docs.djangoproject.com/en/3.1/ref/contrib/gis/functions/#django.contrib.gis.db.models.functions.GeoHash).

Ce que je pense faire: Utiliser les coordonnées comme identifiant pour modifier nom et description des frigos qui matchent. Ajouter les frigos du KML n'existant pas dans la DB. Supprimer les frigos de la DB qui ne sont pas présents dans le kml. **Inconvénients:** Un frigo qui se déplace est "perdu" (il faudra lui remettre un gestionnaire, et le gestionnaire devra re-remplir sa description, le contenu et les photos), il ne peut pas y avoir deux frigos au mêmes coordonnées (précision dépend du geohash, le cas échéant).

### Frontend: formulaire du gestionnaire
On a un formulaire avec les champs des menus et de description (text areas). Il reste à faire le champs pour les photos.

### Frontend: vue du frigo
Le carousel permet de swipe d'une image à l'autre. Il restera encore à pouvoir cliquer dessus pour l'avoir en plein écran et revoir les v-container/row/col pour avoir un affichage propre.

[[/images/fridgeVueCarousel.png|alt=FridgeVueCarousel]]

**A faire:**
- [x] Formulaire de gestion du frigo - photos
- [x] Préparer l'ordre du jour pour la prochaine séance avec la mandante
- [x] Modifier le script de la commande custom pour vérifier la présence de frigos et uniquement modifier ce qu'il faut dans la DB

***


## Vendredi 12.03.21

### Frontend - overlay sur la homepage
Ajout d'un ovelay pour afficher le texte de présentation de l'association. Il est encore buggé dans le sens où il s'affiche encore par défaut pour un utilisateur connecté et où le bouton n'est pas placé au bon endroit (en-dessous de la map pour le moment, mais je le veux par-dessus la map) (cf. [issue 19](/HE-Arc/FreeGo2/issues/19) et [issue 20](/HE-Arc/FreeGo2/issues/20)).

### Gestionnaire de base de données
Je suis passé à postgres en local. En fait côté django il faut just modifier settings.py et `pip install psycopg2`, le plus compliqué c'est limite d'installer postgres et créer la db en local. Je pense qu'il sera possible de commencer à écrire un script de déploiement pour la semaine prochaine.

### Fichier kml
J'ai fait un script python qui utilise les modules requests et pykml pour attraper le fichier kml de My Maps puis le parser pour récupèrer les données des frigos et enfin modifier la DB en utilisant l'ORM Django.

L'idée est d'executer ce script avec cron (toutes les nuits me semble un bon compromis) pour que les données de la DB correspondent aux données de My Maps et éviter une manipulation supplémentaire aux mandantes lors de l'ajout de nouveaux frigos ou modifications d'horaires sur la My Maps. L'inconvénient est qu'il faut attendre une journée avant que le changement soit visible dans l'application.

Fast forward 3h plus tard, je comprends qu'il faut créer une [commande django custom](https://docs.djangoproject.com/en/dev/howto/custom-management-commands/) pour pouvoir utiliser l'ORM depuis ce script dont je souhaite faire une cron task. Autrement le script me dit que les settings django ne sont pas configurés.

**A faire:**
- [x] Formulaire de gestion du frigo
- [x] Préparer l'ordre du jour pour la prochaine séance avec la mandante
- [x] Modifier le script de la commande custom pour vérifier la présence de frigos, uniquement modifier ce qu'il faut dans la DB


## Jeudi 11.03.21

### Frontend
J'ai fait le formulaire de la page de contact (pour envoyer un mail à l'association) en utilisant vuelidate. La page de login a également été refaite de la même manière.

### Intégration My Maps
J'ai suivi [cette vidéo](https://www.youtube.com/watch?v=KARBEHUyooM) pour pour utiliser l'API Google Maps et embed correctement une carte. Le problème en voulant embed la carte My Maps directement est que on a accès à rien, la carte est zoomed out, pas centrée, une entête envahissante...

[[/images/screenshotMyMaps.png|alt=MyMaps]]

Alors que la version avec l'API et vue2-google-maps est bien plus propre.

[[/images/screenshotMaps.png|alt=Maps]]

Je pense qu'il devrait être possible de transposer les informations du .kml de My Maps pour les afficher sur la carte Maps via l'API mais c'est à creuser.

Je me pose également la question d'une facturation éventuelle pour l'[utilisation de l'API Google Map](https://cloud.google.com/maps-platform/pricing/sheet). Je suis un peu confus sur ce qu'on a besoin dans ce projet et les SKU de l'API. Je pense qu'on aura de toutes façons pas besoin de quelque chose de plus évolué que "Dynamic Maps" (si ça se trouve "Embed" suffirait) donc 28'000 chargements mensuels avant d'être facturé. À tester/réfléchir combien de chargements un utiisateurs lambda représente et combien d'utilisateurs l'application a/aura.

Sinon, l'[issue de l'API MyMaps](https://issuetracker.google.com/issues/35820262) a été ré-ouverte il y a quelques semaines. Peut-être que dans le futur on pourra faire plus direct pour afficher la carte de l'association directement avec une potentielle API My Maps.

Pour finir, j'ai commencé à essayer d'importer un kml avec vue2-google-maps. Ça commence à marcher. Les Free Go sont "cliquables" et ouvrent une petite fenêtre avec les noms et descriptions de My Maps.

[[/images/screenshotKML.png|alt=MyMaps]]

### Divers
Jusqu'ici je n'ai travaillé que sur la branche main. Comme je suis seul à coder et que je pars de zéro je ne vois pour le moment pas d'intèrêt à créer d'autres branches. Cela changera quand j'aurai une MVP où je créerai des branches dépendant l'issue sur laquelle je travaille pour le moment, ou lorsque je commencerai l'intégration continue, dépendant ce qui arrivera en premier. J'ai également pu me connecter au container mis à disposition par le labinfo mais je n'y ai pas encore plus touché que ça.

**A faire:**
- [x] Formulaire de gestion du frigo
- [x] Préparer l'ordre du jour pour la prochaine séance avec la mandante
- [x] Import du .kml sur la DB


## Mercredi 10.03.21

### Séparation frontend/backend
J'ai trouvé un moyen d'afficher les images de la DB en passant par l'API qui fournit l'url de l'image. Il y aura certainement des choses à revoir mais ça me va pour une MVP

### Vuetify
J'ai pris en main le framework et ai pu faire une grande partie des components de l'interface pour avoir une utilisation et navigation agréable. 

### Repo github
J'ai ajouté des issues concernant les points discutés hier lors de la séance.

**A faire:**
- [x] Formulaire de contact
- [x] Formulaire de gestion du frigo
- [x] Préparer l'ordre du jour pour la prochaine séance avec la mandante


## Mardi 09.03.21

### Séance avec le superviseur et l'expert
- [x] Ajouter les pdf et images (planning, mockup...) envoyés jusqu'ici par mail au wiki du repo
- [x] Prévoir de contacter la mandante d'ici la semaine prochaine pour convenir d'une séance (à priori le 24 mars)
    - Lui fournir l'ordre du jour avec notamment la validation du mockup par les co-présidentes, la liste des textes descriptifs de l'application (toast de la homepage, etc.)
    - Qui a accès aux Free Go ? Tout le monde ou bien seulement des gens ayant contacté l'association et fourni des justificatifs pour y avoir accès ?
- [x] Documentation de l'API -> se renseigner sur Swagger, apiary
- [x] Faire attention à protéger les accès POST, UPGRADE et DELETE de l'API
- [x] Framework CSS -> Utiliser Vuetify (material design pour Vue)
- [x] Pour le gestionnaire de DB, prendre quelque chose qui supporte la géolocation (certainement postgres)

### Backend
J'ai un peu avancé sur la gestion des images dans la DB mais je n'ai pas encore compris comment les fournir au frontend via l'API. A voir demain matin avec un peu de recul, et demander de l'aide si les pistes que j'explore ne donnent rien.

**A faire:**
- [x] Affichage des images des frigos
- [x] Formulaire de contact
- [x] Formulaire de gestion du frigo
- [x] Faire le CSS


## Lundi 08.03.21

### Réflexions CSS
J'ai commencé à me poser la question du CSS et à faire quelques recherches sur les frameworks possibles. J'en ai retenu 3, dans l'ordre d'intérêt.

**[Materialize](https://materializecss.com/):**

**Avantages:**
- Mobile-friendly / PWA
- Fait pour un développement rapide

**Désavantages:**
- Material design

**[Bulma](https://bulma.io/):**

**Avantages:**
- Apparemment facile à utiliser même pour quelqu'un qui n'y connait rien en design
- Pas de javascript donc pas de débordements avec VueJS
- Assez populaire

**Désavantages:**
- Apparement moins complet que Bootstrap, notamment au niveau de l'accessibilité
- Aspect bulma

**[Bootstrap 5](https://getbootstrap.com/docs/5.0/getting-started/introduction/):**

**Avantages:**
- Populaire => grosse documentation et communauté s'il y a besoin d'aide
- Bootstrap 5 n'est plus dépendant de jQuery donc il ne devrait pas y a voir de problèmes avec VueJS
- J'ai un peu d'expérience avec Bootstrap 5 d'un précédant projet en novembre. Je devrai donc être capable d'être à peine plus rapide avec

**Désavantages:**
- Bootstrap 5 est pour le moment en beta
- Populaire => "sur-utilisé" et aspect bootstrap
- Potentiellement lourd à inclure pour un site mobile first / PWA

Je me suis également souvenu du nom du widget auquel je pensais pour répondre à la demande d'avoir le texte d'informations de l'association sur la homepage: un [toast](https://materializecss.com/toasts.html) !

### Séparation frontend/backend
La navigation des vues basiques VueJS sont toutes faites selon mockup et le frontend accède au frigos fournis par l'API pour afficher quelques données. Il reste à faire du CSS et faire des formulaires pour la page de contact et la page de gestion du frigo du gestionnaire pour avoir un MVP du frontend.

Le backend fournit les données des frigos "nom, descriptions My Maps, description gestionnaire, liste des menus avec allergènes" au frontend. Il faut encore voir comment accèder aux images et "câbler" un update de la DB avec le formulaire de gestion de frigo du gestionnaire.

**A faire:**
- [x] Séance hebdomadaire: Discussion: quel framework CSS serait le plus adapté ?
- [x] Affichage des images des frigos
- [x] Formulaire de contact
- [x] Formulaire de gestion du frigo
- [x] Faire le CSS

***


## Vendredi 05.03.21

### Création d'un nouveau repo Github
Import du wiki et des issues, création d'un projet/kanban, etc

### Authentification avec djangorestframework-simplejwt
J'ai ajouté l'authentification de l'utilisateur en suivant cette [vidéo](https://www.youtube.com/watch?v=iuZViCeW0JM) sans la partie idle pour déconnecter un utilisateur inactif. Pour le moment cette option ne me semble pas quelque chose de souhaitable pour l'application.
L'utilisateur connecté a un affichage différent de la navbar que l'utilisateur non-connecté (le bouton "favoris" n'est pas affiché pour les non-connectés).

**A faire:**
- [x] Faire les autres vues selon mockup, les router et ajouter des boutons pour naviguer
- [x] Tester le KML de lien réseau My Maps

## Jeudi 04.03.21

### Séparation frontend/backend
J'ai suivi ce [tutorial](https://www.youtube.com/watch?v=KFO8atMJ4Eg) pour créer une app frontend et une app backend.

- Le backend a pour le moment seulement un modèle Fridge simple avec son FridgeSerializer et une FridgeView qui hérite de RetrieveAPIView de Django REST Framework. J'ai confirmé que l'API fonctionne en testant avec Postman dans un premier temps, puis avec axios pour afficher ces données dans le frontend
- Le frontend a une home page basique, un début de page affichant les frigos (pour l'affichage des frigos favoris) et 3 components:
    1. Head: "bannière" avec le nom de l'application et un bouton pour les notifications
    2. Map: la My Maps de base
    3. Navbar: avec 3 boutons (Home, Favoris, Options)

Les components ont un props booléen pour afficher des choses différentes selon si l'utilisateur est connecté ou non.

**A faire:**
- [x] Création de compte pour faire marcher les components en situation "réelle". Peut-être la [partie 2 de la vidéo](https://www.youtube.com/watch?v=iuZViCeW0JM) sera utile ?
- [x] Faire les autres vues selon mockup
- [x] Tester le KML de lien réseau My Maps


## Mercredi 03.03.21

### Séance avec la mandante
Le procès-verbal se trouve [ici](PV-03.03.21).

### Notes supplémentaires pour la présentation du mockup
#### Scénarios d'utilisation
Il y a trois scénarios d'utilisation:
1. Utilisateur non-connecté
2. Utilisateur connecté
3. Gestionnaire

L'utilisateur non-connecté arrive sur la page d'accueil et voit la carte avec les frigos proche de sa position. Il peut cliquer sur ces frigos pour accèder à la page de détail des frigos (contenu, adresse, horaire...).

L'utilisateur connecté a en plus la possibilité de mettre des frigos en favoris, il reçevra ainsi des notifications lorsque le frigo est rempli par le gestionnaire ou que le gestionnaire poste quelque chose sur son panneau d'affichage.

Le gestionnaire est la personne en charge d'un frigo. Il peut modifier les photos du contenu de son frigo, la liste des menus et informations allergéniques et le panneau d'affichage.

#### Séparation entre horaires "normaux" et "spéciaux"
La page "Détails frigo" du mockup a deux boîtes de texte sous le titre. La première est la description issue de google My Maps, modifiable uniquement par le comité de l'association. Elle renseigne notamment les horaires "normaux" du frigo. La seconde est le panneaux d'affichage modifiable par le gestionnaire du frigo. Elle permet au gestionnaire de notifier les utilisateurs ayant mis ce frigo en favoris d'un changement d'horaire exceptionnel.

#### Procédure d'ajout de frigo
Une personne souhaitant devenir gestionnaire d'un frigo s'annonce auprès de l'association et crée un compte sur l'application. Après validation par le comité et ajout du frigo dans la carte My Maps, l'administrateur de l'application augmente les droits de cette personne pour lui attribuer le rôle de gestionnaire du nouveau frigo (via le panneau admin de l'application Django).

#### Mise à jour de la base de données avec les infos de la carte My Maps
My Maps propose un "KML de lien réseau" qui permet d'avoir la carte à jour sans changement dans le code de l'application. Il doit être possible de récupèrer automatiquement les infos de la carte My Maps avec une tâche cron (toutes les nuits par exemple) pour maintenir la cohérence des données de la base de données et de My Maps. Si besoin est, il devrait également être possible d'ajouter un bouton sur le panneau admin de l'application Django pour effectuer cette tâche immédiatement.

### Divers
Le cahier des charges et le planning ont été validés par le superviseur. Je les ai déposés sur le disque de l'école.

**A faire:**
- [x] Faire fonctionner l'application séparée front/back avec des données fictives dans un premier temps
- [x] Tester le KML de lien réseau My Maps


## Mardi 02.03.21

### Google My Maps API
Apparemment [y en a pas](https://issuetracker.google.com/issues/35820262).

Il est suggéré [ici](https://support.google.com/maps/thread/22025555?hl=en) d'importer la My Maps en KML. Ça serait une idée pour automatiser au moins partiellement le peuplement/mise à jour de la DB de l'application. Si toutefois on reste sur la My Maps embeded dans le site, on ne pourra pas rediriger vers la page du frigo quand l'utilisateur clique dessus sur la carte.

Je vois deux solutions:
1. Avoir un lien vers l'url du frigo dans la description du lieu (i.e. du free go) dans My Maps
2. Utiliser une autre carte que My Maps. Une qui permettrait de créer des lieux dessus, et de modifier le comportement lors d'un clic sur ces lieux 

Je n'ai jamais travaillé avec des .kml/kmz, ce qui me fait dire qu'il faudra faire attention au temps que prendra cette tâche dans la planification (2 jours selon planification originale).

### Séance avec le superviseur
#### Planning
Il faut améliorer la capacité de suivi de l'avancement:
- Ajouter des milestones
- Prévoir 1 jour tampon après ces milestones pour corriger les bugs 
- Alternative pas retenue: Fractionner entre un MVP minimal "quick & dirty" puis revenir dessus plus tard pour polir.
- Raccourcir le temps prévu pour la préparation de la soutenance

#### Mockup
L'application est voulue mobile, du coup il faut faire un mockup mobile. Pas desktop.

#### Séparation frontend/backend
Il faudra sûrement recommencer de zéro pour pouvoir correctement séparer frontend et backend. Le fait que le but de l'application est passé de "gestionnaire de frigo" à "vitrine de frigos", qu'on souhaite utiliser My Maps comme "interface administrateur" et que la mandante est peu satisfaite de l'application actuelle vont également dans le sens de reprendre de zéro.

Les Vue components monopages (fichiers .vue) sont effectivement ce qu'il faut utiliser pour le frontend.

Il y aura 2 app distinctes:
- backend: Django REST Framework qui mettra à disposition les données de la DB
- frontend: Vue JS qui génère le code html via javascript (côté client) et viens taper dans l'API REST (le backend) avec des requêtes AJAX (par exemple [axios](https://github.com/axios/axios)) pour avoir des données à afficher

En [image ça donne ça](https://bezkoder.com/wp-content/uploads/2020/03/django-vue-js-tutorial-rest-framework-crud-architecture.png).

#### My Maps
Malgré l'absence d'API, il vaut mieux chercher à utiliser My Maps au maximum comme la mandante utilise et connait déjà cet outil.

Il est possible d'exporter la carte au format kml/kmz, c'est un moyen de peupler la DB sans devoir faire le travail à double (ajouter les frigos à la fois sur My Maps _et_ sur l'application). Toutefois il faudrait que l'import du nouveau fichier .kml soit fait à chaque changement de la carte. Trois possibilités:
1. La mandante se souviens d'importer le .kml après chaque changement de la carte My Maps, puis l'exporte dans l'application manuellement (voir avec elle pour lui faire faire la manip et voir si elle serait prête à faire ça à chaque fois)
2. Trouver un moyen de récupérer le fichier kml à jour automatiquement (flux RSS lors d'un changement ? URL fixe pour download le kml  via tâche cron/lors de changement ?)
3. Trouver un autre service de carte ([uMap](https://umap.openstreetmap.fr/en/), [MapHub](https://maphub.net/)...) avec une API fournie pour nos besoins

Il serait également souhaitable de pouvoir cliquer sur les frigos sur la carte et d'être redirigé vers la page avec le contenu. Peut-être il y a moyen d'intercepter le clic en JS et d'afficher la page du contenu du frigo ? Une autre option est de mettre un lien vers la page de l'application dans la description du frigo My Maps (dans ce cas, faire gaffe lors de mise à jour des tables de ne pas casser tout les liens...).

#### Administratif
Proposer à la mandante une séance que lorsque il y a suffisamment de nouvelles choses à montrer pour les retours. Selon le planning, une fois toute les 2-3 semaines devrait être une bonne option.

Confirmer à la mandante que le cahier des charges et PV son validés puisqu'elle n'a pas donné de nouvelles.

### My Maps
L'option 2 ci-dessus (_Trouver un moyen de récupérer le fichier kml à jour automatiquement (flux RSS lors d'un changement ? URL fixe pour download le kml  via tâche cron/lors de changement ?_) me semble être possible avec une tâche cron. My Maps propose un "fichier KML de lien réseau" qui permet de retrouver le KML de la carte My Maps à jour via ce lien réseau.

### Planning
J'ai changé le [planning](https://www.casimages.com/i/210302025041959781.png.html) selon la discussion avec le superviseur.
- Ajout de milestones avec 1 jour de battement derrière
    1. MVP le 16 mars: communication des app frontend et backend fonctionnelles, affichage de la carte et affichage avec les contenus
    2. Fin des objectifs principaux le 1er avril
    3. Fin de l'implémentation des fonctionnalités le 20 avril. Le reste est la correction des bugs déjà existants, les nouveaux, le déploiement et la rédaction du rapport
    4. Rendu du projet le 7 mai
- J'ai raccourci le temps pour la préparation de la soutenance, ce qui a permis de faire de la place pour les jours tampons après les milestones

### Mockup
J'ai fait un mockup version mobile plus complet que le précédant. Notamment l'ajout des notifications (mise à jour du contenu du frigo et horaires spéciaux par les gestionnaires) et des informations allergéniques.

Faire ce mockup a encore fait surgir la question des horaires et des notifications. L'horaire normal est dans la description My Maps (donc pas modifiable par le gestionnaire en l'état), j'ai donc ajouté pour le gestionnaire un champ supplémentaire "panneau d'affichage" qui s'affichera en plus de la description My Maps sur la page de son frigo.

Lorsqu'on se connecte, on a un compte "standard": le seul + est de pouvoir "favoriser" un frigo et ainsi être notifié du changement de contenu et du changement du "panneau d'affichage". L'administrateur du site peut promouvoir un utilisateur "standard" en "gestionnaire" d'un frigo: le gestionnaire peut modifier le contenu du frigo ainsi que son panneau d'affichage. L'administrateur fait cette manipulation sur l'interface admin de Django.

**A faire:**
- [x] Séance pour discuter du mockup avec la mandante et confirmer la validation du cahier des charges
- [x] Recommencer le projet de zéro en commençant par les deux app frontend/backend

## Lundi 01.03.21

### Gestion de projet
Ajout des issues au projet github et début de la [première issue](/HE-Arc/FreeGo/issues/169).

### Séparation backend/frontend
J'ai réfléchi à l'approche des single files components (fichier .vue) vs vue components "normaux" (fichiers .html). Après quelques tests et recherches, l'approche single file me parait la meilleure pour une séparation claire. J'ai encore un peu de peine à trier ce qui a déjà été fait niveau frontend Django (ce qu'il faut enlever, modifier, garder presque tel quel) et de comment transposer ça en Vue.js. 

### Mockup
J'ai fait un [mockup](https://www.casimages.com/i/210301052101986144.png.html) minimaliste du site (version desktop) qui m'a permis de me poser quelques questions auxquelles il faudra répondre:
- Il est facile d'intégrer la map My Maps dans le site, mais est-il possible de pomper les frigos inscrits sur cette map pour peupler la DB ? Si oui, c'est un immense gain de temps pour l'association comme toutes leurs infos seraient directement récupérées depuis My Maps. Dans ce cas, il y a 4 use cases:
    1. Visiteur non-connecté: voir les frigos et leur contenus
    2. Visiteur connecté: idem + favoriser des frigos
    3. Gestionnaire de frigo: idem + modifier le contenu de son/ses frigos
    4. Administrateur: promouvoir le visiteur connecté au statut de gestionnaire
- Si ce n'est pas possible, il faut soit rajouter une fonctionnalité à l'administrateur (donc toute l'interface qui va avec): Créer des frigos

Après quelques essais, j'ai constaté qu'on peut ajouter également des photos sur My Maps. Ainsi une autre possibilité est que les photos soient directement mises sur My Maps. Dans ce cas même pas besoin d'une table pour les frigos dans la DB, mais il faut faire confiance que les gestionnaires ne cassent pas la carte My Maps.

**A faire:**
- [x] Discuter avec le superviseur de l'intégration my maps lors de la séance hebdomadaire
    - Faire suivre aux mandantes si le gain d'ergonomie leur est bénéfique
- [x] Suivre pas à pas [la vidéo de vendredi](https://www.youtube.com/watch?v=7GWKv03Osek) pour accèder le backend depuis le frontend

***


## Vendredi 26.02.21

### Séparation frontend/backend
Cette [vidéo](https://www.youtube.com/watch?v=7GWKv03Osek) est exactement ce qu'on veut faire pour séparer le frontend (Vue.js) du backend (Django) avec une API Django REST Framework.

J'ai pas mal feuilleté la [documentation de Vue.js (v2)](https://vuejs.org/v2/guide/) et ai commencé à comprendre comment créer/utiliser des Vue components "monopage" (html, js, css dans un seul fichier .vue). Je cherche comment transposer correctement les templates html de Django dans ces Vue components (le langage de template ('{% %}', etc...) n'est pas interprété dans le .vue)

### API REST
L'API déjà existante interface les **frigos** ainsi que les **notifications** pour le moment. La vidéo linkée ci-dessus montre comment taper dans l'API depuis le frontend

**A faire:**
- [x] Finir la Vue component pour la homepage
- [x] Trouver un "bon" moyen de passer des templates html Django au frontend Vue.js


## Jeudi 25.02.21

### Planning
Planning fixé avec ce [diagramme de Gantt](https://ibb.co/Ns3QMTB).

- 2 premières semaines utilisées pour la partie "administrative" du projet (prise de contact, cahier des charges, planning...)
- l'idée est de montrer un premier état d'avancement le mercredi 17 mars aux mandantes (séparation front/back, carte My Maps intégrée, photos et menus) sur le container préparé par le labinfo (le cas échéant)
- Ensuite de faire de l'intégration continue des différents objectifs jusqu'au 23 août
- L'application sera déployée chez Infomaniak durant la semaine du 26 au 30 août 
- Du 19 au 30 août, rédaction du rapport avec pré-version le 23 (minimum structure du rapport et quelques paragraphes et schémas)
- la semaine du 3 au 7 avril est exclusivement réservée à la préparation de la soutenance (date à déterminer), éventuellement quelques hotfix de dernière minute...

### Vue.js 
J'ai installé Vue.js, Node.js, npm... sur ma machine et ai commencé à mettre les mains dans le projet pour séparer le frontend et backend.

J'ai notamment utilisé [cet article](https://www.sitepoint.com/web-app-prototype-django-vue/) pour m'aider à comprendre les tenants et aboutissants de Vue.js, et donc ce qu'il faut concrètement faire pour accomplir ce premier objectif:

- Faire des Vue Components
- Créer des Vuex.Store() pour accéder à la DB
- Adapter les templates pour utiliser ces Vuex.Store()
- S'il y a le temps, utiliser Vue Router (matching de routes nestés dynamiques, donc Single Page Application), mais je voulais d'abord revoir la config url avec Django-REST-Framework

**A faire:**
- [x] Regarder un tutorial Vue.js
- [x] Commencer la séparation frontend/backend


## Mercredi 24.02.21

### Séance avec les mandantes
Le [procès-verbal](PV-24.02.21) de la séance explique les décisions prises lors de la séance.

Le cahier des charges mis à jour et le procès-verbal ont été transmis aux mandantes pour validation.

### My Maps
La mandante m'a transmis la carte [My Maps de Free Go](https://www.google.com/maps/d/u/1/viewer?mid=1hc3fe23eojoXxayFh9kONc6v6ezx558u&ll=46.5560291417113%2C6.539986505267148&z=11).

Visiblement, il est possible de l'intégrer dans un site web comme n'importe quelle [carte Google Map](https://www.businessinsider.fr/us/how-to-embed-google-map).


### Planning
Mise en place presque finie du [diagramme de Gantt](https://www.casimages.com/i/210224045635280668.png.html).

### Hébergement pour le site
Demande de container Django envoyée au labinfo

**A faire:**
- [x] Finir le diagramme de Gantt, éventuellement trouver un outil mieux pour le faire


## Mardi 23.02.21

### Lecture de [DjangoRestFramework(ViewSets)](https://www.django-rest-framework.org/api-guide/viewsets/)
Confirmation de mes observations sur la vidéo du lundi 22 avec ajout que la config url est également gérée automatiquement.

J'ai repéré des inconsistances à ce niveau (la configuration url) dans le projet. La liste des frigos se trouve à /list tandis que le frigo 1 se trouve /food/1/list/ (vue utilisateur) et /store/1 (vue administrateur)... Il faudra certainement revoir cette configuration url pour avoir une structure propre.

Ajout de l'[issue #168](/HE-Arc/FreeGo/issues/168) sur le repo.

### Séance avec le mentor
- Suggestion de donner un type (admin, dev, doc...) et un temps à chaque entrée du journal de bord
    - Je l'avais fait lors du premier TB et ne suis pas convaincu d'un avantage concret à le faire au niveau du suivi de l'avancement, mis-à-part les stats, monitoring, etc.
- Poser des questions moins ouvertes/plus ciblées afin d'éviter les oublis sur des questions ouvertes et faciliter le partage de la vision du projet
    - Très bonne remarque. Je formulerai mes questions pour les rendre plus ciblées
- Établissement de PV après les séances à faire valider par les mandantes
    - Rédiger un PV de chaque séance à faire suivre par mail aux mandantes pour validation des décisions prises au cour de la séance. "En l'absence de demande de modification du PV d'ici 7 jours, celui-ci sera considéré comme validé"

### Préparation à la séance avec les mandantes
**P** = objectifs principaux, **S** = objectifs secondaires
- Demander une présentation rapide de l'association et une explication un peu plus détaillée du fonctionnement au niveau des frigos (qui fait quoi, comment les frigos sont gérés, etc)
- Pour quelle raison avoir arrêté de payer l'hébergement du site ?
- Quand est-ce que le site pourra être hébergé ?
- Demander si elles ont les credentials du serveur d'hébergement, sinon voir avec Gaël
* **P2** Quel est le rôle du bénévole ? A quoi doit-il avoir accès ou non ?
* **P3** Quels informations doivent figurer sur la feuille de nettoyages ? Date, personne qui nettoie
* **P4** Le gestionnaire du frigo _confirme_ la prise d'aliment par un utilisateur qui a dit avoir récupéré cet aliment ? (l'aliment ne disparait qu'après la confirmation du gestionnaire)
* **P5** La liste des aliments était trop longue et ennuyeuse à remplir, donc on remplace par une photo et des menus. Quid des aliments "standalone" restant ? Les photos suffisent-elles ?
* **S2** De quoi souhaite-t-on notifier chaque rôle ? 
    * Admin: Prise d'aliment par un utilisateur ?
    * Bénévole: demande de nettoyage envoyée par l'utilisateur ?
    * Utilisateur: Remplissage d'un frigo 'favori', changement d'horaire ?
- A laquelle des mandantes s’adresser en cas de question ?

**Séances:**
- [x] Mercredi 24 février 10h: séance avec les mandantes

**A faire:**
 - [ ] Fixer le planning


## Lundi 22.02.21

### Lecture diagonale de la [documentation Travis](https://docs.travis-ci.com/user/for-beginners/)
Travis est un outil d'intégration continue. Il sert à déployer régulièrement les petits changements d'un projet directement sur le serveur web de l'application. Il build et teste les changements automatiquement. Si les tests passent, le build est un succès et est déployé sur le serveur web.

Si l'application est effectivement utilisée actuellement, ça serait une très bonne chose de l'utiliser - i.e. quasiment indispensable de faire de l'intégration continue en fait.
Et même si elle ne l'est pas, on va faire comme si parce que le but du projet est de se rapprocher d'un cas "réel".

### Documentation [SonarCloud](https://sonarcloud.io/documentation)
Va de pair avec un outil d'intégration continue. Il fait des analyse de code statiques pour s'assurer qu'il n'y ait pas d'erreurs "bêtes" qui pourraient poser ultérieurement problème et ainsi augmenter la qualité générale du code du projet et sa maintenabilité.

### Vidéo [Django REST Framework](https://www.youtube.com/watch?v=Gt6srPibsjo)
Je n'arrivais pas à lire [DjangoRestFramework(ViewSets)](https://www.django-rest-framework.org/api-guide/viewsets/) du coup j'ai regardé une vidéo pour me donner un peu plus d'intérêt à lire.

De ce que je comprend pour le moment, les Viewsets sont des Views sans methodes get(), post()... mais étant tout de même RESTful en utilisant un Serializer et un Router pour accéder/modifier les models. Ça fait donc le job CRUD sans devoir trop s'en soucier. Je continuerai mes recherches là-dessus.

**Séances:**
- [x] Mardi 23 février 10h: séance hebdomadaire avec le mentor
- [ ] Mercredi 24 février 10h: séance avec les mandantes

**A faire:**
 - [ ] Fixer le planning
 - [x] Veille technologique [DjangoRestFramework(ViewSets)](https://www.django-rest-framework.org/api-guide/viewsets/)



***

## Jeudi 18.02.21

### Finalisation de la pré-version du cahier des charges et prise de rendez-vous pour la séance avec les mandantes
Les observations du mentor ont été prises en compte concernant le cahier des charges (explication de l'intérêt de la séparation frontend vs backend dans la section Contraintes et l'ordre de priorité des tâches) et le wiki GitHub du projet (ordre antéchronologique notamment).

Le cahier des charges a été envoyé aux mandantes afin de convenir une séance.

### Questions pour la séance avec les mandantes
**P** = objectifs principaux, **S** = objectifs secondaires
* Demander une présentation rapide de l'association et une explication un peu plus détaillée du fonctionnement au niveau des frigos (qui fait quoi, comment les frigos sont gérés, etc)
* **P2** Quel est le rôle du bénévole ? A quoi doit-il avoir accès ou non ?
* **P3** Quels informations doivent figurer sur la feuille de nettoyages ?
* **P4** Le gestionnaire du frigo _confirme_ la prise d'aliment par un utilisateur qui a dit avoir récupéré cet aliment ? (l'aliment ne disparait qu'après la confirmation du gestionnaire)
* **P5** La liste des aliments était trop longue et ennuyeuse à remplir, donc on remplace par une photo et des menus. Quid des aliments "standalone" restant ? Les photos suffisent-elles ?
* **S2** De quoi souhaite-t-on notifier chaque rôle ?

### Ajout aux issues des bugs signalés hier et refresh des connaissances sur les [rôles/groupes Django](https://medium.com/djangotube/django-roles-groups-and-permissions-introduction-a54d1070544)
Également créé un kanban vide pour le suivi du projet.

**A faire:**
 - [ ] Fixer le planning
 - [x] Veille technologique Travis, SonarCloud, DjangoRestFramework(ViewSets)

## Mercredi 17.02.21

### Séance "tour d'horizon" avec Gaël
Il m'a montré les features implémentées dans le projet et on a discuté de nos observations sur l'état du projet afin de pouvoir dresser une liste de ce qu'il y a à améliorer. Le résultat de cette discussion est une première version du [Cahier des charges](cahier-des-charges).

Il y a également quelques bugs que nous avons noté:
* Le nombre de notifications ne fonctionne pas et semble afficher un nombre aléatoire
* L'image devant être affichée lorsqu'il n y a pas de connexion à Internet ne s'affiche pas toujours (affichage après un long moment)
* Lorsque le formulaire de création de frigo est invalide (arrive notamment lorsque le lieux n'est pas trouvé), le champ "image" se vide et l'utilisateur doit remettre l'image
* Maël avait fait remarquer que le bouton "Contactez-nous" (envoi de mail à l'association depuis l'application en utilisant le mail de l'utilisateur connecté) pouvait poser problème dans certains cas
* La carte (géolocalisation) revient sur la position de l'utilisateur toutes les x secondes sur android. Ce n'est pas voulu mais ce comportement n'est pas présent sur IOS
* La version déployée de l'application ne marche pas pour une raison inconnue
* Les images semblent ralentir considérablement l'application

Suite à cette séance, il me semble bon de me documenter sur les [ViewSets](https://www.django-rest-framework.org/api-guide/viewsets/), Travis et éventuellement SonarCloud qui ont été utilisés jusqu'ici.

### Rédaction de la première version du cahier des charges et début de planning
La première version du cahier des charges à été envoyée au mentor pour revue avant de contacter les mandantes.

Je pense plutôt partir sur le planning de 12 semaines à plein temps. Cela ferait que le projet se terminera le vendredi 7 mai.
* La première semaine s'occupe de la part "administrative" (rédaction de cahier des charges, planning, prises de contact, etc)
* La deuxième est de la documentation préliminaire avant de commencer le projet et définir le "comment" de la résolution des tâches
* Les 8 suivantes sont le développement effectif des tâches (prévoir quelque chose comme un diagramme de Gantt afin d'assurer le suivi des objectifs)
* 1-2 semaines sont dédiées à la rédaction du rapport. Des parties du rapport pourraient toutefois êtres rédigées pendant le développement. De même, le présent journal de bord doit pouvoir me faciliter la rédaction finale
* La dernière semaine est consacrée à la préparation de la présentation

**A faire:**
 - [x] Prendre en compte les remarques du mentor et adapter le cahier des charges
 - [x] Prendre contact avec les mandantes afin de fixer une séance au courant de la semaine prochaine
 - [ ] Fixer le planning
 - [ ] Veille technologique Travis, SonarCloud, DjangoRestFramework(ViewSets)


## Mardi 16.02.21

### Mise en place de l'environnement de travail
Il faut effectivement utiliser Python 3.8 (3.8.7 dans mon cas) et pas python 3.9. **pipenv** est préféré comme gestionnaire de packages et d'environnements virtuels, à la place des classiques **pip** et **venv**.
Je peux lancer l'application sans encombre en local.

### Un peu de [lecture](https://realpython.com/pipenv-guide/) sur pipenv
Le principal avantage de pipenv par rapport à pip + venv est qu'il résout les (sous-)dépendances. Si un projet requiert deux dépendances (d1 et d2, se trouvant dans le `requirements.txt`) qui ont elles-mêmes une (sous-)dépendance commune (d3, *pas* dans le `requirements.txt`) mais pas la même version, ça pose soucis parce qu'on devrait s'embêter à ajouter une version de d3 (une sous-dépendance) satisfaisant d1 et d2 dans le `requirements.txt`. Et si d3 a elle-même d'autres dépendances... c'est vite l'enfer.

### Comportement erratique de l'application déployée sur le serveur Free Go
En voulant tester la version "live" ([https://application-freego.ch/#!](https://application-freego.ch/#!)). La connexion timeout sur desktop (firefox et chrome). Sur smartphone (android) ça m'affiche d'abord la page "you are offline" (après un temps de chargement anormalement long), la navigation marche - i.e. je peux accéder aux pages [https://application-freego.ch/home](https://application-freego.ch/home), [https://application-freego.ch/list](https://application-freego.ch/list), etc. via les boutons de la navbar. Par contre si je tape les urls précédentes directement dans la barre d'adresse du navigateur, ça ne marche pas. Il y a également du texte blanc qui est affiché (en "sur-impression") sur les pages et qui ne devraient pas être là.

**Suite:** 
 - [x] Tour d'horizon du projet avec Gaël afin de me montrer ce qui marche ou non actuellement (mercredi 17.02 à 10h)
 - [x] Continuer le cahier des charges avec les infos de Gaël


## Lundi 15.02.21

### Séance de démarrage avec MM. Grunenwald (superviseur),  Pedretti (expert) et Christe
A l'issue de la séance, il est convenu que les premières tâches à faire sont:

 - Mettre en place l'environnement de travail (lancer le code localement)
 - Tester le travail de M. Christe afin de démarrer la reprise du projet
 - Rédiger un cahier des charges ainsi qu'un planning
 - Relire les [directives sur les TB](https://gitlab-etu.ing.he-arc.ch/isc/documentation/projet-p3-et-bachelor/-/wikis/home)
 - Organiser une séance avec les mandantes à la fin de la semaine du 22 au 26 avec une préversion du cahier des charges et planning afin de l'adapter et/ou le faire valider
 
Les **séances de suivi hebdomadaires** sont fixées pour le moments aux **mardis matin 10h**.
Le projet dure **12 semaines**.

### Lecture des directives sur les TB - Point importants supplémentaires
- Garder les intervenants du projet en CC lors des échanges de mails
- Proactivité et vérification de l'avancement selon planning
- Importance de la doc et du journal de bord

### Début de mise en place de l'environnement de travail
`pip install -r requirements.txt` ne trouve pas la version 4.4.0 de djangorestframework-simplejwt
https://github.com/SimpleJWT/django-rest-framework-simplejwt/issues/315 
et Pillow 7.1.1 non plus https://stackoverflow.com/questions/60590809/cannot-pip-install-pillow-7-on-python-3-9

**A faire pour la prochaine**:
 - [x] Refaire le setup de l'environnement avec python 3.8 au lieu de 3.9