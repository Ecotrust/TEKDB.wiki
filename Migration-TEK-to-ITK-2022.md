# Migrating from TEKDB (2017) to ITKDB (2022)

COMING SOON!


## TROUBLESHOOTING:

### I get an error when I try to create new lookups:
- 1. Update your Database iterators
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