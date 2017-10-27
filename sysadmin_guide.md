# TEK DB Technical Infomation and Maintenance Manual

## Dependency Stack
* Operating System (pick 1): 
   * Ubuntu 16.04 LTS (recommended/supported)
   * Other Linux Server distributions
   * Windows Server
* Web Server (pick 1):
   * NGINX (recommended/supported)
   * Apache
   * IIS (for Windows)
* Database:
   * PostgreSQL with PostGIS extension
* Language:
   * Python 3.5+
* Framework:
   * Django 1.11

## Code Source
All code and documentation is available for free (under the [MIT license](https://raw.githubusercontent.com/Ecotrust/TEKDB/master/LICENSE)) on Github:
[https://github.com/Ecotrust/TEKDB](https://github.com/Ecotrust/TEKDB)

## Updating The Code
The code is all on GitHub and available to the public. Git, a tool for sharing the code and tracking changes made to it is already installed on your server. With these two pieces in place, getting code updates fairly easy, but can contain risks: 
* It is **highly** recommended that you take a snapshot of your server before doing this. 
* If you are not sure what new features you want out of this upgrade, there is no need to do this.
* Major risks:
   * New code will include database migrations that did not anticipate types of data in your instance. This could result in loss of data.
   * Local changes could have been made to your code base, resulting in a 'merge conflict'. Without familiarity with 'Git' these can be difficult to resolve, and guessing can quickly break things beyond repair.
   * Restoring from backup will fix both of these issues, but will prevent you from installing new updates. If you hit any of the issues above, please contact [Ecotrust](https://ecotrust.org/join-us/visit-us/) and ask for the Software Developers.

1. Log in to your server (via SSH for Linux)
1. Change directories to TEK's code: `cd /usr/local/apps/TEKDB`
1. Retrieve all code updates from GitHub: `git pull`
1. Activate your virtual environment: `source env/bin/activate`
1. If 'manage.py' is not in the current folder, cd into the TEKDB folder that does have it (most likely ./TEKDB)
1. Run database migrations: `python manage.py migrate`
   1. If new tables are added or old tables are changed this should update your database schema and transform any necessary data appropriately, but this comes with some risk to your data, hence the backup recommendation.
1. Collect 'static files' to be served by the application: `python manage.py collectstatic`
1. Restart uWSGI: `sudo service uwsgi restart`
   1. The above solution does not work as intended - the server itself will need a restart in this case


## OS Security Updates
Newer versions of Ubuntu Linux can now be set up to download and install security patches by default, and a cron job can be created to restart them during convenient hours if needed.

If you would like to do this by hand on Ubuntu Linux, do the following:
```
sudo apt-get update
sudo apt-get upgrade
```
Restart the server if prompted and server traffic is anticipated to be light.

## Services
### PostgreSQL & PostGIS
The database server, if causing problems, can be restarted with `sudo service postgres restart`.

On Linux, you can find most of PostgreSQL's files here: /etc/postresql

For more information, checkout out the [PostgreSQL website](https://www.postgresql.org/).

### NGINX


### uWSGI


