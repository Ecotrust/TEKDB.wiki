# TEKDB GIS User Guide
This guide is intended to assist GIS Technicians, Analysts, and other professionals connect to the spatial data in TEKDB’s PosgreSQL+PostGIS database. It is not intended to function as a guide for how to interpret and use the data - it instead assumes users are familiar with the features of the tools they are using to connect to the database, and they know why they are accessing the data.

## Connecting ArcGIS to TEKDB’s Spatial Data
Based on steps from [this guide for ArcMap 10.4](http://desktop.arcgis.com/en/arcmap/10.4/manage-data/gdbs-in-postgresql/connect-postgresql.htm)

### Adding the connection to your catalog
To connect to the database, a connection record will need to be added to the catalog, either via ArcMap or ArcCatalog. These steps walk you through this using ArcMap:
* Collect the following information from your Systems Administrator or IT department (determined during [Server Installation](installation):
   * The TEK DB IP address
      * The format (IPv4) should be 4 numbers between 0 and 255 separated by a period, such as 192.168.0.1
   * The TEK PostgreSQL DB user name
   * The TEK PostgreSQL DB user password
   * The TEK PostgreSQL DB name
* Open ArcMap
* Open Catalog
   * This can be found under the 'Windows' menu in the top bar
* Expand the selection menu in the location bar and select 'Database Connections'
* Under the 'Database Connections' folder, select 'Add Database Connection'
* Fill out the following fields in the resulting Dialog Box:
   * Database Platform: 'PostgreSQL'
   * Instance: The IP address of the server collected above
   * Authentication Type: 'Database authentication'
      * User name: the PostgreSQL user name collected above
      * Password: the PostgreSQL user password collected above
      * [x] Save user name and password
   * Database: A database of the name collected above should be available in the drop-down list once ArcGIS has had a moment to connect after entering the user's password.
* Click 'OK'

### Adding The Layers To Your Map
Spatial data is stored in PostgreSQL/PostGIS differently than most spatial sources: features of all types may be stored in the same layer or table. TEK allows Points, Lines, and Polygons to all exist in it's primary spatial table 'places'. ArcMap requires that all features on a layer be of the same type, so to see all features, the layer will need to be added three times.

* Under your connection to the TEK DB in your catalog you will see a great number of tables, all prefixed with the database name, followed by '.public.'.
* Two spatial tables exist: 'locality' and 'places' - please consult with your TEK Application Administrator as to whether your instance uses 'locality'. This document only specifically covers 'places', but managing 'locality' would be much the same.
* Add '(db name).public.places' to your 'Table Of Contents' three times.
* Note which feature type (Point, Line, Polygon) is represented in all three.
* Change the other two so that all three are represented:
   * Right Click on the layer name
   * Select 'Properties'
   * Under the 'Source' tab:
      * Click the ‘Change Query’ button
      * Under ‘List of Tables, select tekdb.public.places
      * Leave the ‘Query’ alone
      * Select ‘Let ArcGIS discover spatial properties for the layer’
         * You may define your own: the SRID is 3857
      * Click ‘Next’
      * ‘placeid’ should already be selected as the ‘Unique Identifier Field’
      * Change ‘Geometry Type’ to ‘Point’, ‘Line’ or ‘Polygon’ 
         * Depending on which feature type you wish this layer to present
      * Click ‘Finish’
      * Click ‘Apply’

## Layer Information

## Other Ways To Connect
This spatial data is made available to a wide assortment of tools for viewing, access, and analysis. Here are a few options:
* **[QGIS](http://www.qgis.org/en/site/)** - An Open Source alternative to ArcMap. Good for when you are on a computer that doesn't have an ArcGIS license.
* **[PGAdminIII](https://www.pgadmin.org/)** - A database browser designed specifically for connecting to, navigating, and querying PostgreSQL databases. Does not have a way to view spatial data. 
* **Web Browser** - The TEK application displays spatial data on maps within most web browsers. Administrators even have the ability to create, edit, and delete this data.

