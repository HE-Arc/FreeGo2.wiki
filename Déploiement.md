Ça serait bien d'en faire un script mais je tâtonne trop pour le moment pour faire quelque chose qui tient la route.

```cd www/app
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

wget https://pbs.twimg.com/profile_images/1223014569968357376/4XrG_EGN.jpg # logo de l'association
mv 4XrG_EGN.jpg logo-free-go.jpg```