# TEK DB Technical Information and Maintenance Guide for Docker Installed Applications 

In 2026, the Ecotrust Software team added support for installing the TEK DB project with Docker. Below is a guide for System Admins on how to install and maintain their Docker deployed instance. 

## Dependency Stack
* Operating System (pick 1): 
   * **Ubuntu 24.04 LTS** (recommended/supported, 26.04 and newer LTS)
   * Other Linux Server distributions
   * Windows Server
* Docker Engine (pick 1):
   * [Docker Engine for Linux](https://docs.docker.com/engine/install/ubuntu/) (Docker CE)
   * Docker Desktop ([Linux](https://docs.docker.com/desktop/setup/install/linux/), [Windows](https://docs.docker.com/desktop/setup/install/windows-install/))

## Code Source
All code and documentation is available for free (under the [MIT license](https://raw.githubusercontent.com/Ecotrust/TEKDB/main/LICENSE)) on Github:
[https://github.com/Ecotrust/TEKDB](https://github.com/Ecotrust/TEKDB)

# Installing Docker and the project
## Scripted install

We have developed a bash script to run to install Docker, checkout this Git repository, use your environment variables and start the Docker containers using `docker compose`. 

### Pre-requisites:

- An available port at `80`. This application uses port `80` and requires that your server is not currently running a service on that port. 


### How to:

**Pre-requisite:**
> If you are coming from a previous installation of the database, it is recommended that you use the variables set in your `local_settings.py` for the new installations environment variables. You can locate the `local_settings.py` by opening the following path in your text editor of your choice: `your/application/location/TEKDB/TEKDB/TEKDB/local_settings.py`. 

> Below is a mapping of the new environment variable to the value in `local_settings.py`:
> ```
> SECRET_KEY = SECRET_KEY
> ALLOWED_HOSTS = ALLOWED_HOSTS
> SQL_DATABASE =  DATABASES.default.NAME
> SQL_USER = DATABASES.default.USER
> SQL_PASSWORD = DATABASES.default.PASSWORD
> ```

1. Create a `.env.prod` file with your environment variables in an accessible location on your Linux instance.

Copy the code below into an `.env.prod` file, and replace the # comment with your values.

```bash
SECRET_KEY= # A random 50+ character string used for Django. You can generate this yourself or use a tool like [this](https://builtwithdjango.com/tools/django-secret/) to generate one for you.
ALLOWED_HOSTS= # Comma-separated list of IP address you want the app to run on. Add '*' to allow for all traffic.  
SQL_ENGINE=django.contrib.gis.db.backends.postgis
SQL_DATABASE= # Database name, ex: tekdb
SQL_USER= # Database user, ex: postgres
SQL_PASSWORD= # Database password
SQL_HOST=db
SQL_PORT=5432
WEB_IMAGE=ghcr.io/ecotrust/tekdb/web 
CELERY_BROKER_URL=redis://redis:6379/0
GIS_USER_PASSWORD= # Password for user named ‘gis’ which has permissions for accessing tables with spatial data
```
2. Download the script onto your instance with curl:
```
curl -L -o install-docker-env.sh https://github.com/Ecotrust/TEKDB/raw/refs/heads/main/scripts/Linux/install-docker-env.sh
```

3. Ensure the script is executable:
```
chmod +x install-docker-env.sh
```

4. Run the script:
```
sudo ./install-docker-env.sh <file path to env.prod file>
```

5. View the TEK DB project at the IP address you specified in `ALLOWED_HOSTS`! The application is live!

6. The `install-docker-env.sh` script will output instructions on how to write a database dump to your host system via a cron job to use for backups. Follow those instructions if you would like regular database dumps. 

## Tear down the Docker containers

### Scripted 

If you would like to take down the TEK DB project, we have a script to help with this. 

1. From the instance that the TEK DB project is running on, copy the tear down script with curl:
```
curl -L -o teardown-docker-env.sh https://raw.githubusercontent.com/Ecotrust/TEKDB/refs/heads/main/scripts/Linux/teardown-docker-env.sh
```
2. Ensure the script is executable:
```
chmod +x teardown-docker-env.sh
```
3. Locate your docker compose file. If you installed with the `install-docker-env.sh` script, the file is likely at `<where you ran the script>/tekdb/docker`. The Docker compose file is called `docker-compose.prod.local.yaml`. 

4. Run the script:
```
./teardown-docker-env.sh <file path to .env.prod file> <file path to docker compose>
```
> - If you would like to remove all of the data in the database with your tear down, add the flag `--volumes`. **Ensure you have a back up before doing this if you would like to persist your data.** 
> - If you would like to remove any Docker images that are build during the `docker-compose up` in the install script, add `--rmi-local`

### Manual

1. Locate your the directory where the `docker-compose.prod.local.yaml` files lives. This is likely at the location of where you ran the `install-docker-env.sh` script `tekdb/docker`. 
2. Navigate to this location. 
3. From that location, stop the docker containers:
```
docker compose down
``` 
4. Verify that no containers are running:
```
docker ps
``` 

## Installing updates 

With the Docker architecture, we can utilize image tags to get updated images when new versions of the TEK DB are released. This project has an automated process that publishes a new Docker images to [Github Package Registry](https://github.com/orgs/Ecotrust/packages?repo_name=TEKDB) whenever a [Release](https://github.com/Ecotrust/TEKDB/releases) is created. The Docker images are tagged with their semver version, and if it is the `latest` release, it receives the tag `latest`. 

The `docker-compose.prod.local.yaml` file is written to always use the Docker image with the tag `latest`. If you would like to update your instance with the latest image, From the location of your `docker-compose.prod.local.yaml` do the following:

1. Pull the latest `tekdb_web` image:
```
docker pull ghcr.io/ecotrust/tekdb/web:latest
```
2. Restart the containers:
```
docker compose --env-file .env.prod -f docker-compose.prod.yaml up -d
```

## Debugging

### Container status

To view all running containers:
```
docker ps
```

To view all running or stopped containers:
```
docker ps -a 
```

### Viewing Logs

It can be very helpful to view the logs for the different containers when debugging. Logs can be viewed with the following commands:

From the location of the `docker-compose.prod.local.yaml` file:

- To view all container logs:
```
docker compose logs
```

- To view a specific containers logs:
```
docker logs <container name> 
```

- To attach your terminal to a running containers shell, to view logs as they happen:
```
docker attach <container name>
```

- To exec into your running docker container:
```
docker exec -it <container name> /bin/bash
```

If you do not see helpful logs in your `tekdb_web` container, it is possible that `DEBUG=0`, suppressing logs from being written. To update the DEBUG level, do the following:
1. Navigate to your `.env.prod` file.
2. Open and edit your `.env.prod` file with your editor of choice (vim, nano, etc). 
3. Add `DEBUG=1` to your `.env.prod` 
4. Restart the containers:
```
docker compose --env-file .env.prod -f docker-compose.prod.yaml up -d
```

## Docker Architecture 

We are using [Docker Compose](https://docs.docker.com/compose/) for multiple container orchestration. For installations that are intended to not be on the internet, but utilize a Nginx web server, we use the [docker-compose.prod.local.yaml](https://github.com/Ecotrust/TEKDB/blob/main/docker/docker-compose.prod.local.yaml) file.

### Containers

In `docker-compose.prod.local.yaml`, the following containers are defined:
- `db`: [PostGIS](https://postgis.net/) database 
- `tekdb_web`: [Django](https://www.djangoproject.com/) web application
- `proxy`: [Nginx](https://nginx.org/) proxy for serving the web application
- `redis`: [Redis](https://redis.io/) cache for tracking interruptible upload deletions
- `tekdb_celery`: [Celery](https://docs.celeryq.dev/en/stable/index.html) task queue container used for the `delete_expired_chunks` task, which deletes expired upload chunks
- `tekdb_celery_beat`: [Celery Beat](https://docs.celeryq.dev/en/stable/userguide/periodic-tasks.html) scheduler container that keeps the cadence for the `delete_expired_chunks` task. 

## Exporting the data
If you are reinstalling the tool and need to preserve or migrate your data you can create a 'fixture' (a backup file) that can be imported into new instances of the TEK DB.

### Automated Export for Backup
In 2022, a new feature was added to simplify the process below – it allows users with administrative privileges to export a zipped archive file containing a 'fixture' file to restore database records, as well as a folder containing all relevant media files (videos, photos, audio, pdfs, etc…) supported by the database.

1. Log in to with admin credentials.
2. In the top right corner, select the dropdown and click 'administration' to navigate to the Django Administration dashboard.
> **Warning:** the following step downloads all of the traditional knowledge that has been accumulated into the database thus far, captured in a single, unencrypted file.
3. Click the 'Export to .zip' button

## Manual Export for Backup
If you did not set up a cron job for regular database dumps, you can follow the below instructions on how to manually export a SQL dump or a Django database fixture.

### Manual

#### SQL Dump  

1. Determine a safe place to write the file
2. Determine a meaningful name for the file, such as `tekdb_db_dump_YYYYMMDD.sql`, with YYYYMMDD being today's date
3. Navigate to your project where you have Docker running and run the following command:
```bash
docker exec -t db pg_dump -b -c -n public -O --quote-all-identifiers --no-acl -w -U <SQL username> <SQL database name> > /path/to/your/file.sql
```

#### Django fixture (recommended)

1. Determine a safe place to write the file
2. Determine a meaningful name for the file, such as `tek_db_fixture_YYYYMMDD.json`, with YYYYMMDD being today's date. Create it at the location and with the name you determined
```
touch `/path/to/your/file.json`
```
3. Navigate to your project where you have Docker running and run the following command:
```bash
docker exec tekdb_web python manage.py dumpdata --indent=2 auth.Group TEKDB.MediaBulkUpload Lookup.LookupPlanningUnit Lookup.LookupTribe Lookup.LookupHabitat TEKDB.Places Lookup.LookupResourceGroup TEKDB.Resources Lookup.LookupPartUsed Lookup.LookupCustomaryUse Lookup.LookupSeason Lookup.LookupTiming Relationships.PlacesResourceEvents Lookup.LookupParticipants Lookup.LookupTechniques Lookup.LookupActivity TEKDB.ResourcesActivityEvents Lookup.People Lookup.LookupReferenceType Lookup.LookupAuthorType TEKDB.Citations Relationships.PlacesCitationEvents Lookup.CurrentVersion Lookup.LookupLocalityType TEKDB.Locality Relationships.LocalityGISSelections Relationships.LocalityPlaceResourceEvent Lookup.LookupMediaType Lookup.LookupUserInfo TEKDB.Media Relationships.MediaCitationEvents Relationships.PlaceAltIndigenousName Relationships.PlaceGISSelections Relationships.PlacesMediaEvents Relationships.PlacesResourceCitationEvents Relationships.PlacesResourceMediaEvents Relationships.ResourceActivityCitationEvents Relationships.ResourceActivityMediaEvents Relationships.ResourceAltIndigenousName Relationships.ResourceResourceEvents Relationships.ResourcesCitationEvents Relationships.ResourcesMediaEvents Accounts.UserAccess Accounts.Users explore.PageContent explore.PageContent > /path/to/your/file.json
```

## Importing Data
If you are reinstalling the tool and need to migrate your data, once you export your data from your prior installation, you can import your data into your new install. 

### Automated Import

If you used the automated export function noted in "Automated Export for Backup" section above, you can import the .zip outputted from that export in the admin interface. 

1. Log in to with admin credentials.
2. In the top right corner, select the dropdown and click 'administration' to navigate to the Django Administration dashboard.
3. In the right column of the admin page, under 'Import Database', click 'Choose File' and select the .zip file from the export process. 
4. Select the 'Import' button, and the 'Continue' button in the pop-up modal.

### Manual Database Import

#### SQL Dump 

If you have a .sql dump that you created in the Automated Export for Backup -> Manual -> SQL Dump section of this documentation, you can import it through the command line.

1. Locate the .sql file
2. Copy the .sql file into the postgres container (named `db`)
```bash
docker cp <path/to/sql_file> db:/path/to/sql_file/in/container
```
3. Import the .sql file into the database
```bash
docker exec -i db psql -U <SQL_USER> -d <SQL_DATABASE> -f /path/to/sql_file/in/container
```

#### Django Fixture (recommended)

If you have a JSON Django fixture that you created in the Automated Export for Backup -> Manual -> Django fixture section of this documentation, you can import it through the command line.

1. Locate the .json fixture
2. Copy the .json fixture into the Django container (named `tekdb_web`)
```bash
docker cp <path/to/json_fixture> tekdb_web:/path/to/json_fixture/in/container
```
3. Import the json fixture using the Django `loaddata` command
```bash
docker exec -i tekdb_web python manage.py loaddata /path/to/json_fixture/in/container
``` 
4. Often when loading in the Django fixture, the `contenttypes` are mismatched with what the database is looking for. The cache might need to be reset to use the newly imported `contenttypes`. To do so:
 - Exec into the `tekdb_web` container
 ```bash
 docker exec -it tekdb_web bash
 ``` 
 - from the `tekdb_web` container, open a python shell
 ```bash
 python manage.py shell
 ```
 - Import the `ContentType` model
 ```bash
 from django.contrib.contenttypes.models import ContentType
 ```
 - Clear the `ContentType` cache
 ```bash
 ContentType.objects.clear_cache()
 ```