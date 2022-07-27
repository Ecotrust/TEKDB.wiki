# Migrating from TEKDB (2017) to ITKDB (2022)

The TEKDB tool did not ship with a built-in process to export data. In this walkthrough, you will need:
* A computer with a browser and either a Unix terminal or Putty to access Linux servers via SSH 
* ssh access to your old TEKDB server (launched between 2017 and 2021)
   * This guide takes a guess at what your commands should be, but familiarity with Unix command line is highly recommended.
* Admin dashboard login credentials to your new ITKDB server (launched in 2022 or later)

The process (in brief): You will
1. Create a single zip file archive representing all of the data currently on your server
1. Download that file to your workstation
1. Import that file from your workstation into the new ITKDB server
1. Test that your data imported correctly
1. **DELETE THE ZIP FILE**

## Export your data 
### Source: TEKDB 2017

1. Change directory to your project folder and activate your python virtual environment, i.e.:
   ```
   cd /usr/local/apps/TEKDB
   source /usr/local/apps/TEKDB/env/bin/activate
   ```
1. Use git to download the script you need to generate and export file:
   ```
   git fetch
   git cherry-pick 9256f8b65311e61505003317b8afd5486ae72a02
   ```
1. Run the `export_db` management command and note down the output result:
   ```
   sudo chmod +r /usr/local/apps/TEKDB/TEKDB/media/*
   python /usr/local/apps/TEKDB/TEKDB/manage.py export_db
   ```
1. Download the output zip file to a local computer
   * If on Windows and using putty to connect, you will need another tool to download. We recommend WinSCP
   * If on Unix you can use a command from the terminal like:
   ```
   scp {username}@{server}{:port}/tmp/{YYYYMMDD}_backup.zip /path/to/desired/location/
   ```


## Import your data
### Target: ITKDB 2022

1. Log in as an admin to your new ITKDB site
1. using either the user-menu navigation, or by going to "{your.itkdb.site}/admin", access the admin dashboard
1. At the right side of the screen, under 'Import Database' click on the 'browse' button
   * navigate the box menu to the zip file downloaded in the 'Export' instructions
   * select it and accept or 'OK' to close the dialog box
1. Click on the green 'Import' button
1. Wait. Depending on how much data you are migrating, this could take a very long time.
1. You will be informed when the process finished with a pop-up box.
   * If you get an error, review troubleshooting below, or reach out to [ksdev@ecotrust.org](mailto:ksdev@ecotrust.org) for support.
1. **Delete the ZIP FILE from your computer and never share it, email it, or otherwise expose it to the internet or anyone outside of your team**

## TROUBLESHOOTING:

### I get an error when I try to create new lookups:
1. Update your Database iterators
A problem on older installs is that after importing data into the database, the iterators may not be updated (or maybe are overwritten by the data import). Rather than check that every single iterator sequence in the database matches the IDs that exist in their sister tables, we've written a handy script:
   1. If the database schema has changed since you last generated the sequence updater script, create a new one:
      ```
      cd /usr/local/apps/TEKDB/deployment
      sudo -u postgres psql -Atq tekdb -f /usr/local/apps/TEKDB/deployment/generate_db_iterator_reset.sql  -o /usr/local/apps/TEKDB/deployment/reset_db_iterators_YYYYMMDD.sql
      ```
      Be sure to replace YYYYMMDD with today's date and remove any old versions of the script.

   1. If the 'reset_db_iterators...' script is up to date, run it:
      ```
      sudo -u postgres psql tekdb -f /usr/local/apps/TEKDB/deployment/reset_db_iterators_YYYYMMDD.sql
      ```