# Exemple de création d'un mapfile fonctionnel
On considère que Mapserveur est installé sur l'hôte et fonctionne normalement.

Remplacer "***" par les valeurs nécessaires.

```bash
# Mapfile

MAP

    # Global
    NAME "Visualisation"
    PROJECTION
        "init=epsg:2154"
    END
    IMAGETYPE png
    EXTENT 795500.0 6232500.0 801500.0 6238500.0
    SIZE 600 600
    WEB
        METADATA
            
            # WMS
            "wms_title"  "***"
            "wms_abstract"  "***"
            "wms_encoding"  "utf-8"
            "wms_enable_request"  "*"
            "wms_feature_info_mime_type" "text/html"
            "wms_srs"  "EPSG:2154 EPSG:4326 EPSG:3857"
            "wms_format" "image/png"
            "wms_keywordlist" "1487070000.0"
            
            # WFS
            "wfs_title"          "***"
            "wfs_srs"            "EPSG:2154 EPSG:4326 EPSG:3857"
            "wfs_abstract"       "***"
            "wfs_enable_request" "*"
            "wfs_getfeature_formatlist" "geojson"
            
        END
    END

    # Output format definition for geojson
    OUTPUTFORMAT
        NAME "geojson"
        DRIVER "OGR/GEOJSON"
        MIMETYPE "application/json"
        FORMATOPTION "STORAGE=memory" # "STORAGE=stream"
        FORMATOPTION "FORM=SIMPLE"
    END 

    # NO2 2016
    LAYER
        NAME "NO2_2016"
        STATUS on
        TYPE raster
        DATA "***/***.tif"
        METADATA
            "wms_title"  "2016_NO2_2016"
            "wms_abstract"  "2016, NO2, 2016"
            "wms_srs"  "EPSG:2154 EPSG:4326 EPSG:3857"
        END
    END

    # PM10 2016
    LAYER
        NAME "PM10_2016"
        STATUS on
        TYPE raster
        DATA "***/***.tif"
        METADATA
            "wms_title"  "2016_PM10_2016"
            "wms_abstract"  "2016, PM10, 2016"
            "wms_srs"  "EPSG:2154 EPSG:4326 EPSG:3857"
        END
    END    
    
END
```