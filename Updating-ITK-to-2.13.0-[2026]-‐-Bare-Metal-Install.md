# Upgrading ITKDB to v2.13.0

## Operating System

### Updating to Ubuntu 24.04

## Backups
### Server Backups
* Consult with IT dept to see if this is possible
   * Rebootable image is preferable
   * If they only take file-level backups, do the dumps below FIRST
* If on AWS, be sure to take a snapshot of your EBS
### Dumps
* Automatic
   * Request permission before testing, as this will result in ALL of their DB data being sent (encrypted) over the internet and stored (unencrypted) on your hard drive
      * DELETE IMMEDIATELY!
   * If this fails:
      * Running with `DEBUG=True` can reveal the cause
         * this is not safe -- not recommended for any instance running on the Internet.
       * Common issues
         * Incorrect permissions in media folder
            * `sudo chown -R ubuntu:www-data /usr/local/apps/TEKDB/TEKDB/media/__pycache__`
* Manual
   * `dj export_db`
   * if that fails:
      * Data dump
         * `dj dumpdata --indent=2 > /tmp/ITK_data_dump.json`
      * Media Dump
         * determine settings.MEDIA_ROOT
         * `zip -r /tmp/TEKDB_media.zip <MEDIA_ROOT>`
   * Copy the resulting files off from the server if acceptable
      * These files are created in /tmp, which is deleted on each reboot.
### Migration Status
`dj showmigrations > ~/TEKDB_migration_status_<DATE>.txt`
### Repository Status
`git log > ~/TEKDB_repo_status_<DATE>.txt`

## Update application

Ensure you are on the `main` branch
```
git checkout main
```

Pull the latest code
```
git pull
```

Activate the Python virtual environment
```
source /usr/local/apps/TEKDB/env/bin/activate
```

Install Python packages
```
pip3 install -r /usr/local/apps/TEKDB/TEKDB/requirements.txt
```

Restart the uwsgi server
```
sudo service uwsgi restart
```

Run migrations
```
dj migrate
```

Collect static files
```
dj collectstatic
```

Provision Celery, Celery Beat and Redis Services
```
sudo bash /usr/local/apps/TEKDB/TEKDB/scripts/provision_celery.sh
```

Verify that Celery and Celery Beat services are running
```
systemctl status celery-worker celery-beat
```