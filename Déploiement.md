## Déploiement sur le container de l'école

Ça serait bien d'en faire un script mais je tâtonne trop pour le moment pour faire quelque chose qui tient la route.

```bash
cd www/app
source venv/bin/activate
git clone https://github.com/HE-Arc/FreeGo2.git
pipenv install
sudo apt-get install gdal-bin, libgdal-dev, postgresql-12-postgis-3
wget https://download.osgeo.org/geos/geos-3.9.1.tar.bz2
tar xjf geos-3.9.1.tar.bz2
cd geos-3.9.1
./configure
make
sudo make install
cd ..
# Pareil pour proj4, gdal et postgis (prendre les dernières versions)

sudo npm install -g @vue/cli
sudo npm update -g @vue/cli

npm run build

wget https://pbs.twimg.com/profile_images/1223014569968357376/4XrG_EGN.jpg # logo de l'association
mv 4XrG_EGN.jpg logo-free-go.jpg

python manage.py crontab add
```

## Fichiers de config
**/var/www/config/nginx.conf**
```nginx
# Nginx configuration
# -------------------
# vim: set ft=nginx:
#

map $http_upgrade $connection_upgrade {
    default Upgrade;
    ''      close;
}

upstream uwsgi {
    server unix:/tmp/uwsgi.sock fail_timeout=0;
}


server {
    listen 80;
    server_name _;

    client_max_body_size 4G;

    root /var/www/app/freego/frontend/vueapp/dist;

    access_log /var/www/logs/access.log;
    error_log /var/www/logs/error.log;

    index index.html index.htm;

    location / {
        alias /var/www/app/freego/frontend/vueapp/dist/;
    }

    location /backend/static/ {
        alias /var/www/app/freego/backend/static/;
    }

    location /backend/media/fridges/ {
        alias /var/www/app/public/media/fridges/;
    }

    # WebSocket
    #location /ws {
    #    proxy_pass http://uwsgi;
    #    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    #    proxy_set_header Host $http_host;
    #    proxy_redirect off;

    #    # WebSocket proxy.
    #    proxy_http_version 1.1;
    #    proxy_set_header Upgrade $http_upgrade;
    #    proxy_set_header Connection $http_connection;
    #}

    location /backend/ {
    #    rewrite ^/backend(/.*)$ $1 break;
        try_files $uri @wsgi;
    }

    location @wsgi {
        uwsgi_pass uwsgi;
        include uwsgi_params;
    }
}
```



**/var/www/config/uwsgi.ini**
```ini
[uwsgi]
; Socket must be writable by nginx.
socket=/tmp/uwsgi.sock
chmod-socket=777
uid=www-data
gid=www-data

; Environment variables from the container.
envdir=/etc/container_environment
; Application should exist within a virtualenv.
chdir=/var/www/app/freego
virtualenv=/var/www/app/venv
module=freego.wsgi:application

; Logging
logto=/var/www/logs/uwsgi.log
logfile-chown=poweruser:poweruser
logfile-chmod=640
```

Le fichier de logs de uwsgi doit avoir les permissions poweruser sinon ça ne marche pas.

## uWSGI
On a réinstallé uwsgi dans le venv (`pip install uwsgi`) puis fait un runit pour pouvoir le manager avec `sv`.

**/etc/runit/runsvdir/default/uwsgi/run**
```bash
#!/bin/sh

set -e

cd "/var/www/app"
exec 2>&1

ENV_FILE="/etc/container_environment"
UWSGI_INI="../config/uwsgi.ini"
RUNIT_USER=`stat -c %U $UWSGI_INI`
COMMAND="/var/www/app/venv/bin/uwsgi --ini $UWSGI_INI"

exec chpst -u $RUNIT_USER -e $ENV_FILE $COMMAND
```

Ne pas oublier de le rendre executable `sudo chmod 755 run`

## Déploiement chez Infomaniak
### Connexion SSH
1) Créez un compte chez [Infomaniak](https://www.infomaniak.com) si vous n'en avez pas déjà un
2) Demandez aux mandantes d'ajouter votre compte utilisateur au compte client Free Go (ou seulement au domaine application-freego.ch si vous préférez vous épargner de double check que vous ne modifiez pas association-freego.ch)
3) Allez dans le manager sur le serveur cloud et cliquez sur "Gérer les clé publiques" pour ajouter votre clé SSH publique
4) Dans le manager sur le serveur cloud, cliquez sur "Réinitialiser le serveur" et choisissez de le réinitialiser avec votre clé publique ajoutée au point 3. Il y a certainement un moyen d'ajouter la clé SSH publique sans réinitialiser le serveur mais je ne l'ai pas trouvé. Simplement l'ajouter au trousseau et redémarrer le serveur n'est pas suffisant
[[images/infomaniak.PNG|Manager du serveur cloud]]
5) Connectez vous en SSH avec les infos sur le manager. Pour plus d'informations: https://www.infomaniak.com/fr/support/faq/1973/serveur-cloud-non-manage-linux-premiere-connexion-en-ssh

### Installation git
```bash
sudo apt-get install git-all
git clone https://github.com/HE-Arc/FreeGo2.git
mv FreeGo2 freego
```

### Installation python 3.9.2 et environnement virtuel pipenv
```bash
sudo wget https://www.python.org/ftp/python/3.9.2/Python-3.9.2.tgz
sudo tar -xf Python-3.9.2.tgz
sudo rm -rd Python-3.9.2.tgz
cd Python-3.9.2
sudo ./configure --enable-optimizations
make -j 2
sudo make altinstall
python3 --version
sudo apt-get install python3-pip
sudo pip3 install pipenv
cd ~/freego/
pipenv shell
```

### Installation de Django
```bash
python3 -m pip install Django
```

### Installation des dépendances
Retirer GDAL dans le Pipfile.lock (c'est un fichier local pour l'installation de GDAL sur ma machine Windows)
```bash
pipenv install --python 3.9.2

# Si psycopg2 rate, essayez:
sudo apt-get install libpq-dev python-dev
sudo pip install psycopg2

sudo apt-get install gdal-bin libgdal-dev postgresql postgresql-client postgresql-contrib

apt-get install -y npm
curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.35.1/install.sh | bash

# Relancer le terminal

sudo npm install -g @vue/cli
sudo npm update -g @vue/cli
npm install 
npm run build

wget https://pbs.twimg.com/profile_images/1223014569968357376/4XrG_EGN.jpg # logo de l'association
mv 4XrG_EGN.jpg ~/freego/frontend/vueapp/public/img/logo-free-go.jpg

wget https://download.osgeo.org/geos/geos-3.9.1.tar.bz2
tar xjf geos-3.9.1.tar.bz2
sudo rm -rd geos-3.9.1.tar.bz2
cd geos-3.9.1
sudo ./configure
sudo make -j 2
sudo make install

sudo apt-get install proj-bin
sudo apt-get install gdal-bin
sudo apt-get install postgresql-postgis
```

### Setup de la base de données
```bash
sudo -i -u postgres # Switch pour le user postgres
createuser postgis
createdb database -O postgis
psql -d database

# Dans la db, ajouter l'extension postgis:
CREATE EXTENSION postgis;
SELECT PostGIS_version();
#             postgis_version
# ---------------------------------------
#  2.5 USE_GEOS=1 USE_PROJ=1 USE_STATS=1
# (1 row)
\q
exit # pour retourner dans notre environement virtuel avec l'utilisateur debian
```

### On voit le bout du tunnel
```bash
pip3 install uwsgi
sudo service apache2 stop # Sinon l'installation de nginx ne passe pas car le port 80 est déjà pris. Sinon vous pouvez aussi déployer avec apache si vous préférez
sudo apt-get install nginx
sudo aptitude install runit-systemd
# Ajouter les fichiers de config pour uwsgi et nginx, ainsi que le runit pour utiliser sv avec uwsgi (pareil que sur le container)
```

Ajoutez un fichier /etc/runit/runsvdir/default/nginx/run:
```bash
#!/bin/sh
set -xe

exec /usr/sbin/nginx
```

```bash
# Maintenant on peut utiliser sv sur nginx et uwsgi
sudo sv start uwsgi nginx
```