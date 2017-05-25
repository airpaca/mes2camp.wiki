Welcome to the mes2camp wiki!

# Copier les librairies d'un dossier éxistant
```bash
cd src/web_app/
mkdir libs
cd libs

mkdir jquery
cp ../../../../mes2camp.backup/src/web_app/libs/jquery/jquery-3.2.1.min.js .
mkdir leaflet
mkdir leaflet/leaflet_v1.0.3
cp ../../../../mes2camp.backup/src/web_app/libs/leaflet/leaflet_v1.0.3/leaflet.js leaflet/leaflet_v1.0.3/
cp ../../../../mes2camp.backup/src/web_app/libs/leaflet/leaflet_v1.0.3/leaflet.css  leaflet/leaflet_v1.0.3/

mkdir bootstrap
cp -r ../../../../mes2camp.backup/src/web_app/libs/bootstrap/bootstrap-3.3.7-dist bootstrap/

cp -r ../../../../mes2camp.backup/src/web_app/libs/leaflet-sidebar-master .

// Reset .orig files de sidebar
```
