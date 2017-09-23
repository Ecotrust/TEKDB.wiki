# Installation
*Audience: Client IT, Developers*

## Production
### Installation on Ubuntu
1. Create the directory /usr/local/apps/
1. Install Git
1. Clone repository into /usr/local/apps/
1. Install Python
1. Install Virtualenv
1. Create Virtualenv
1. Install Python dependencies
1. Install Postgres + PostGIS
1. Install Proj.4
1. Update Local Settings
1. Run migration
1. Run static file collection
1. Create Superuser
1. Test your installation with Django’s Dev Server
1. Install and configure NGINX
1. Run NGINX
1. Test Server and Networking/Ports
1. Migrate any previous TEK data from the MTKED tool (see process below)

## Development:
1. Create a development directory 
    1. this doc will assume Unix formatted addresses:
        1. if running Windows, you will use `\` instead of `/`
    1. this doc assumes the location `/usr/local/apps/`
        1. Windows would looks something like `C:\apps\`
1. [Install Git](https://gist.github.com/derhuerst/1b15ff4652a867391f03)
1. Clone repository into /usr/local/apps/
    ```
    cd /usr/local/apps/
    git clone https://github.com/Ecotrust/TEKDB.git
    ```
1. [Install Vagrant](https://www.vagrantup.com/docs/installation/)
1. Deploy base box with Vagrant
    ```
    cd /usr/local/apps/TEKDB/
    vagrant up
    ```
    1. Wait while your new VM installs all of the required dependencies
1. Log in to your new VM and run updates
    ```
    vagrant ssh
    sudo apt-get update
    sudo apt-get upgrade
    ````
1. Update Local Settings
    1. File (same file, just accessed from either the host or the vm): 
        1. On Host server: `/usr/local/apps/TEKDB/TEKDB/TEKDB/local_settings.py`
        1. On Vagrant VM: `/usr/local/apps/TEKDB/TEKDB/local_settings.py`
    1. Things to change:
        1. SECRET_KEY: change to a long string of gibberish - you never need to type this in, so the longer and more complex the better
        1. DATABASE_GEOGRAPHY: basic geo settings so the maps know where to focus by default in the admin
            1. For example:
            ```
            DATABASE_GEOGRAPHY = {
                'default_lon': -124.2,
                'default_lat': 41.9,
                'default_zoom': 10,
                'map_template': 'gis/admin/ol2osm.html',
            }
            ```
           1. NOTES: 
              1. LAT/LON: the lon and lat presented here are Coordinates (EPSG:4326) for the Northern CA coast. At the time of this writing, the tool only supports coordinates in Web Mercator (EPSG:3857), so the longitude would actually be `-13825880.7546` and the latitude is `5146011.678566459`.
              1. ZOOM: The higher the number, the more closely zoomed in the map will be by default.
              1. TEMPLATE: The location of the html template for displaying the map in the admin tool for geometry fields.
1. Activate your python virtual environment
    ```
    source /usr/local/apps/TEKDB/env/bin/activate
    ```
1. Run migration
    ```
    python /usr/local/apps/TEKDB/manage.py migrate
    ```
1. Run static file collection
    ```
    python /usr/local/apps/TEKDB/manage.py collectstatic
    ```
1. Load in the dummy data
    ```
    python /usr/local/apps/TEKDB/manage.py loaddata /usr/local/apps/TEKDB/TEKDB/fixtures/all_dummy_data.json
    ```
1. Test your installation with Django’s Dev Server
    ```
    python /usr/local/apps/TEKDB/manage.py runserver 0.0.0.0:8000
    ```
    1. Open [http://localhost:8111](http://localhost:8111)

