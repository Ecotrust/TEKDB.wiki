# Development Installation:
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
   
1. If using MacOS:
    * Install [qemu](https://www.qemu.org/download/#macos): `brew install qemu`
    * Install [qemu vagrant plugin](https://github.com/ppggff/vagrant-qemu): `vagrant plugin install vagrant-qemu` 
    * It is also important to grant vagrant access to local files. Enable file sharing by navigating to System Settings -> Sharing and toggling on "File Sharing". Once you have located the File Sharing toggle, click on the (i) icon to the right of the toggle, and ensure File Sharing is also toggled on. From this window, click the "Options..." button in the bottom left, and ensure that "Share files and folders using SMB" is toggled on. 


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
    ```
1. Grant Write Access to Apps Directory
    ```
    sudo chown vagrant:vagrant /usr/local/apps
    ```
1. Update Local Settings
    1. Copy local_settings.py.template to local_settings.py in one of the two locations below
        1. On Host server: `/YOUR/DEVELOPMENT/DIRECTORY/TEKDB/TEKDB/TEKDB/local_settings.py`
        1. On Vagrant VM: `/usr/local/apps/TEKDB/TEKDB/local_settings.py`
    1. Things to change:
        1. DEBUG: add a line that reads `DEBUG=True` - this is only to be used for development environments, not live servers.
        1. DEBUG: add a line that reads `ALLOWED_HOSTS = [
           'localhost',
           u'tekdb.domain.com',
        ]`
        1. ```
            # SECRET_KEY='fixthisdjango'

            # DATABASES = {
            #     'default': {
            #         'ENGINE': 'django.contrib.gis.db.backends.postgis',
            #         'NAME': 'DB Name',
            #         'USER': 'add user',
            #         'PASSWORD': 'add password',
            #         'HOST': 'add host',
            #         'PORT': add number,
            #     }
            # }

            # TIME_ZONE = 'America/Los_Angeles' # To see all Timezone options, see https://en.wikipedia.org/wiki/List_of_tz_database_time_zones#List

            # DEBUG = True - this is only to be used for development environments, not live servers. 
        

1. SECRET_KEY: change to a long string of gibberish - you never need to type this in, so the longer and more complex the better
1. DATABASE_GEOGRAPHY: basic geo settings so the maps know where to focus by default in the admin
    1. For example:
            ```
            DATABASE_GEOGRAPHY = {
                'default_lon': -124.2,
                'default_lat': 41.9,
                'default_zoom': 10,
                'map_template': 'gis/admin/ol2osm.html',
                'min_zoom': 2, 
                'max_zoom': 19, 
                'map_extent': [-24000000,1450000,-6200000,13000000],
            }
            ```
   1. NOTES: 
      1. LAT/LON: The lon and lat presented here are Coordinates (EPSG:4326) for the Northern CA coast. At the time of this writing, the tool only supports coordinates in Web Mercator (EPSG:3857), so the longitude would actually be `-13825880.7546` and the latitude is `5146011.678566459`.
      1. ZOOM: The higher the number, the more closely zoomed in the map will be by default.
      1. MAP TEMPLATE: The location of the html template for displaying the map in the admin tool for geometry fields.
      1. MAP EXTENT: A bounding box of what can be displayed on the map. 
1. Install dependencies
    ```
    sudo apt-get install git python3 python3-pip python3-virtualenv virtualenv gcc make uwsgi uwsgi-plugin-python3 gdal-bin python3-gdal python3-dev build-essential -y
    sudo apt install postgresql-14 postgresql-contrib postgresql-server-dev-14 postgis postgresql-14-postgis-3 -y
    ```
1. Create Postgres Database
    ```
    sudo -u postgres createdb tekdb
    ```
1. Virtual Environment Setup
    ```
    cd /usr/local/apps
    sudo apt install python3-virtualenv virtualenv
    virtualenv env --python=python3
    ```
1. Activate your python virtual environment
    ```
    source /usr/local/apps/env/bin/activate
    ```
1. Install requirements
    ```
    pip3 install -r /usr/local/apps/TEKDB/TEKDB/requirements.txt
    ```
1. Enable External Access to Postgres Enable authentication from remote access
   ```
   sudo vim /etc/postgresql/14/main/pg_hba.conf
   ```
   Find the section of uncommented lines near the bottom.
   Change for the user postgres to:
   ```
   local    all           postgres                 trust
   ```
   Restart Postgresql service
   ```
   sudo service postgresql restart
   ```
1. Uncomment `DATABASE` in `local_settings.py`
   ```
   DATABASES = {
    'default': {
        'ENGINE': 'django.contrib.gis.db.backends.postgis',
        'NAME': 'tekdb',
        'USER': 'postgres',
        #'PASSWORD': '<PASSWORD>',
        #'HOST': 'localhost',
        #'PORT': 5432,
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
1. Load in data
    ```
    python /usr/local/apps/TEKDB/TEKDB/manage.py loaddata /usr/local/apps/TEKDB/TEKDB/TEKDB/fixtures/default_users_fixture.json
    python /usr/local/apps/TEKDB/TEKDB/manage.py loaddata /usr/local/apps/TEKDB/TEKDB/TEKDB/fixtures/default_lookups_fixture.json
    ```
1. Test your installation with Django’s Dev Server
    ```
    python /usr/local/apps/TEKDB/TEKDB/manage.py runserver 0.0.0.0:8000
    ```
    1. Open [http://localhost:8000](http://localhost:8000)

# Optional Steps
1. DJ Shortcut
   Many of the commands below assume an activated virtual environment and explicitly call the manage.py script. You can save yourself some typing in the future by replaceing these commands with the alias 'dj' for 'manage.py':
   ```
   sudo vim /etc/bash.bashrc
   ```
   Then add the following to the bottom of the file:
   ```
   alias dj="/usr/local/apps/env/bin/python /usr/local/apps/TEKDB/TEKDB/manage.py"
   alias djrun="dj runserver 0.0.0.0:8000"
   ```
   Then refresh your session by dropping out and reconnecting to your server:
   ```
   exit
   vagrant ssh
   ```