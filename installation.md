# Installation
*Audience: Client IT, Developers*

## Production
### Installation on Ubuntu 16.04 LTS or 18.04 LTS
1. Create the directory /usr/local/apps/
   ```
   sudo mkdir /usr/local/apps
   cd /usr/local/apps
   sudo chmod 775 /usr/local/apps
   sudo chgrp adm /usr/local/apps
   ```
   - NOTE: The above assumes that your user has sudo privileges and is part of the `adm` group
1. Install Dependencies
   ```
   sudo apt-get update
   sudo apt-get install git python3 python3-virtualenv virtualenv gcc make uwsgi uwsgi-plugin-python3 gdal-bin python-gdal python3-gdal python3-dev build-essential -y
   ```
1. Clone repository into /usr/local/apps/
   ```
   git clone https://github.com/Ecotrust/TEKDB.git
   ```
1. Create and activate a Python3 Virtual Environment
   ```
   cd /usr/local/apps/TEKDB/
   virtualenv env --python=python3
   source /usr/local/apps/TEKDB/env/bin/activate
   ```
1. Install Python dependencies
   ```
   pip install -r /usr/local/apps/TEKDB/TEKDB/requirements.txt
   ```
1. [Install Postgres + PostGIS](http://www.gis-blog.com/how-to-install-postgis-2-3-on-ubuntu-16-04-lts/)
   - You will need to replace `USERNAME` in the steps below with a unique database user name
   - The database name 'tekdb' below is assumed. Changing this will also require changes in the program settings. 
   #### For Ubuntu Xenial 16.04 LTS
   ```
   sudo add-apt-repository "deb http://apt.postgresql.org/pub/repos/apt/ xenial-pgdg main"
   sudo add-apt-repository ppa:ubuntugis/ubuntugis-unstable
   ```
   Press Enter to accept
   ```
   wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
   sudo apt update
   ```

   #### For Ubuntu Bionic 18.04 LTS
   *Note*: as of May 7th, 2018, no releases of ubuntugis-unstable are available for Bionic Beaver (18.04). To get around this we're adding the Xenial source by hand.
   ```
   sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 7FCC7D46ACCC4CF8
   sudo add-apt-repository "deb http://apt.postgresql.org/pub/repos/apt/ bionic-pgdg main"
   sudo vim /etc/apt/sources.list
   ```
   add the following to the bottom of the file:
   ```
   deb http://ppa.launchpad.net/ubuntugis/ubuntugis-unstable/ubuntu xenial main
   deb-src http://ppa.launchpad.net/ubuntugis/ubuntugis-unstable/ubuntu xenial main
   ```
   Once you've saved and closed the file, run an update:
   ```
   sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 089EBE08314DF160
   sudo apt-get update
   ```
   If Key error: place the key listed in the `NO_PUBKEY` error in the `apt-key` command. Remove entries for `bionic-pgdg` in `/etc/apt/sources.list`, then run again.

   #### For all Ubuntus
   ```
   sudo apt install postgresql-9.6 postgresql-contrib-9.6 postgis postgresql-9.6-postgis-2.3 -y
   ```
   Replace USERNAME with an appropriate username for your database user below.
   ```
   sudo -u postgres createuser -s -P USERNAME
   sudo -u postgres createdb -O USERNAME tekdb
   sudo -u postgres psql -c "CREATE EXTENSION postgis; CREATE EXTENSION postgis_topology;" tekdb
   ```
1. Enable External Access to Postgres
   Enable authentication from remote access
   ```
   sudo vim /etc/postgresql/9.6/main/pg_hba.conf
   ```
   Find the section of uncommented lines near the bottom.
   Edit the first of those lines to use 'trust' (instead of 'peer') authentication for user postgres on localhost:
   ```
   local   all             postgres                                trust
   ```
   Add the following line to the Authentication section at the bottom:
   ```
   host    tekdb           USERNAME           0.0.0.0/0               md5
   ```
   Enable remote access to PostgreSQL server:
   ```
   sudo vim /etc/postgresql/9.6/main/postgresql.conf
   ```
   Uncomment the 'listen_addresses' line and change it to read as such:
   ```
   listen_addresses = '*'
   ```
   Restart PostgreSQL Server:
   ```
   sudo service postgresql restart
   ```
1. Install Proj.4
   ```
   cd /tmp
   wget http://download.osgeo.org/proj/proj-4.9.1.tar.gz
   wget http://download.osgeo.org/proj/proj-datumgrid-1.5.tar.gz
   tar xzf /tmp/proj-4.9.1.tar.gz
   cd /tmp/proj-4.9.1/nad
   tar xzf /tmp/proj-datumgrid-1.5.tar.gz
   cd /tmp/proj-4.9.1
   ./configure
   make
   sudo make install
   ```
1. Update Local Settings
   ```
   cp /usr/local/apps/TEKDB/TEKDB/TEKDB/local_settings.py.template /usr/local/apps/TEKDB/TEKDB/TEKDB/local_settings.py
   vim /usr/local/apps/TEKDB/TEKDB/TEKDB/local_settings.py
   ```
   - You may use whatever text editor you prefer: emacs, nano, vim, etc...
   - Set the following:
      - ALLOWED_HOSTS: add your domain name to the list, i.e.:
      ```
      [ 
        'localhost',
        'your.site.com'
      ]
      ```
         - NOTE: a value of '*' will allow any requests to and all urls
      - default_lon: the longitude of the center of your study area in EPSG:3857 coordinates (get a GIS tech to help you with this)
      - default_lat: the latitude of the center of your study area in EPSG:3857 coordinates
      - default_zoom: 'Guess and check' - find the zoom level that shows your whole study area in the app's map view window. Here is an example of what these numbers look like:
         - 0: the whole world
         - 3: The U.S.A. or a small continent
         - 6: A medium-large U.S. state
         - 10: A county
         - 12: A forest
      - SECRET_KEY: make something long and complex - you will not need to remember or enter it, just be sure not to share it.
      - DATABASES: 
         ```
         {
            'default': {
               'ENGINE': 'django.contrib.gis.db.backends.postgis',
               'NAME': 'tekdb',
               'USER': 'USERNAME',
               'PASSWORD': 'PASSWORD',
               'HOST': 'localhost',
               'PORT': 5432
            }
         }
         ```
1. Run migration
   ```
   python /usr/local/apps/TEKDB/TEKDB/manage.py migrate
   ```
1. Run static file collection
   ```
   python /usr/local/apps/TEKDB/TEKDB/manage.py collectstatic
   ```
1. Create Superuser (or import legacy data)
   - If building a new database without data to load into it
   ```
   python /usr/local/apps/TEKDB/TEKDB/manage.py loaddata /usr/local/apps/TEKDB/TEKDB/TEKDB/fixtures/default_users_fixture.json
   ```
      - This will create the default groups:
         - Administrator
         - Editor
         - ReadOnly
      - This will also create three default users (with corresponding permissions)
         - admin
         - editor
         - readonly
      - Reach out to your administrator for default passwords and edit these as soon as possible
   - If migrating old MTKEDB data in, [follow steps in this document].(https://github.com/Ecotrust/TEKDB/wiki/Migrating-From-Access-to-Postgres)
1. Test your installation with Django’s Dev Server
   - If you need to debug and test here:
      1. Make sure network traffic is allowed on port 8000
      1. run `python /usr/local/apps/TEKDB/TEKDB/manage.py runserver 0.0.0.0:8000`
      1. Know the IP address (or URL if you have DNS set up) of your server
      1. punch your site's address at port 8000 into a browser, i.e.: `your.domain.com:8000`
1. Install and configure NGINX
   ```
   sudo apt-get install nginx -y
   sudo cp /usr/local/apps/TEKDB/deployment/tekdb_nginx.conf /etc/nginx/sites-available/tekdb
   sudo rm /etc/nginx/sites-enabled/default
   sudo ln -s /etc/nginx/sites-available/tekdb /etc/nginx/sites-enabled/tekdb
   sudo cp /usr/local/apps/TEKDB/deployment/uwsgi_params /etc/nginx/
   ```
1. Configure UWSGI and boot proceses:
   ```
   sudo cp /usr/local/apps/TEKDB/deployment/emperor.ini /etc/uwsgi/
   sudo ln -s /usr/local/apps/TEKDB/deployment/uwsgi.service /etc/systemd/system/
   sudo ln -s /usr/local/apps/TEKDB/deployment/tekdb.ini /etc/uwsgi/apps-enabled/
   sudo service uwsgi start
   sudo service uwsgi restart
   sudo cp /usr/local/apps/TEKDB/deployment/rc.local /etc/rc.local
   ```

1. 18.04 and other Systemd-only OSes:
   ```
   sudo cp /usr/local/apps/TEKDB/deployment/rc.local.service /etc/systemd/system/rc.local.service
   sudo chmod 744 /etc/rc.local
   sudo systemctl enable rc.local
   ```
   
1. Set Media Folder Permissions:
   ```
   sudo groupadd mediausers
   sudo adduser www-data mediausers
   sudo chgrp -R mediausers /usr/local/apps/TEKDB/TEKDB/media
   sudo chmod -R 770 /usr/local/apps/TEKDB/TEKDB/media
   ```
1. Reboot
   ```
   sudo reboot 0
   ```
1. Test Server and Networking/Ports

### Automatic (Unattended) Security Updates
From the document [Using the "unattended-upgrades" package](https://help.ubuntu.com/community/AutomaticSecurityUpdates#Using_the_.22unattended-upgrades.22_package)

Install the unattended-upgrades package if it isn't already installed (sudo apt-get install unattended-upgrades). 

To enable it, do:
```
sudo dpkg-reconfigure --priority=low unattended-upgrades
```
(it's an interactive dialog) which will create `/etc/apt/apt.conf.d/20auto-upgrades` with the following contents:
```
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
```
To have the server automatically reboot when necessary to install security upddates:
1. install the package `update-notifier-common`
```
sudo apt-get install update-notifier-common
```
1. edit the file `/etc/apt/apt.conf.d/50unattended-upgrades` near the bottom you will find the line
```
//Unattended-Upgrade::Automatic-Reboot "false";
```
uncomment it and set value to true:
```
Unattended-Upgrade::Automatic-Reboot "true";
```
To tell the server what time is most safe to reboot (when needed), uncomment the line
```
//Unattended-Upgrade::Automatic-Reboot-Time "02:00";
```
And set the time to your desired restart time.

Read the source document for more details.

### Debugging
- startup scripts logs: /var/log/rc.local/log
- nginx error log: /var/log/nginx/tekdb.error.log
- nginx access log: /var/log/nginx/tekdb.access.log

## Development:
1. Create a DEVELOPMENT DIRECTORY 
    1. this doc will assume Unix formatted addresses:
        1. if running Windows, you will use `\` instead of `/`
    1. Put this somewhere where your user has full privileges, like one of the following examples:
        1. Linux: /home/YOUR_USER_NAME/projects
        1. Max: /Users/YOUR_USER_NAME/projects
        1. Windows would looks something like `C:\Users\YOUR_USER_NAME\projects`
1. [Install Git](https://gist.github.com/derhuerst/1b15ff4652a867391f03)
1. Clone repository into your DEVELOPMENT DIRECTORY
    ```
    cd /YOUR/DEVELOPMENT/DIRECTORY/
    git clone https://github.com/Ecotrust/TEKDB.git
    ```
1. [Install Vagrant](https://www.vagrantup.com/docs/installation/)
1. Deploy base box with Vagrant
    ```
    cd /YOUR/DEVELOPMENT/DIRECTORY/TEKDB/
    vagrant up
    ```
    1. Wait while your new VM installs all of the required dependencies
    1. if you see an error like:
        ```
            default: cannot touch '/home/ubuntu/.bash_aliases'
            default: : Permission denied
            default: /vagrant/scripts/vagrant_provision_ubuntu.sh: line 43: /home/ubuntu/.bash_aliases: Permission denied
        The SSH command responded with a non-zero exit status. Vagrant assumes that this means the command failed. The output for this command should be in the log above. Please read the output to determine what went wrong.
        ```
        1. this likely means your vagrant VM is using 'vagrant' for the default user, but all of the code assumes 'ubuntu' as the default user. Fix this by:
            1. `vagrant halt`
            1. `vagrant destroy`
            1. Comment out the line in Vagrantfile that reads: `config.ssh.username = "ubuntu"`
               * vagrant assumes a user of 'vagrant' - the box assigns all passwords and public keys to this user, so we need to log in with this user, create the 'ubuntu' user that we need to finish up, and re-provision from there.
            1. `vagrant up`
            1. `vagrant ssh`
            1. `sudo cp /home/vagrant/.ssh/authorized_keys /home/ubuntu/.ssh/`
            1. `exit`
            1. Then edit Vagrantfile to include: `config.ssh.username = "ubuntu"`
            1. `vagrant halt`
            1. `vagrant up --provision`

1. Log in to your new VM and run updates
    ```
    vagrant ssh
    sudo apt-get update
    sudo apt-get upgrade
    ````
1. Update Local Settings
    1. File (same file, just accessed from either the host or the vm): 
        1. On Host server: `/YOUR/DEVELOPMENT/DIRECTORY/TEKDB/TEKDB/TEKDB/local_settings.py`
        1. On Vagrant VM: `/usr/local/apps/TEKDB/TEKDB/local_settings.py`
    1. Things to change:
        1. DEBUG: add a line that reads `DEBUG=True` - this is only to be used for development environments, not live servers.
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

