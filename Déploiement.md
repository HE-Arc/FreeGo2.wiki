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