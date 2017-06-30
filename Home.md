Welcome to the mes2camp wiki!

# Installation

## Visualisation des rasters AZUR

Créer le dossier src/web_app/rasters et y ajouter les rasters à visualiser.

Créer un mapfile mapserver pour servir les rasters dans src/web_app/ Cf. [Exemple](https://github.com/rhum1s/mes2camp/wiki/Mapserver-mapfile-example )

Modifier la fonction get_raster_layers() avec le bon mapfile et les bons noms de couches.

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
