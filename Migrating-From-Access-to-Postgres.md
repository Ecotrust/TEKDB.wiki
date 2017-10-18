# Migrating Data from Access to Postgres
* Download Bullzip Access to Postgres converter:
   * [http://www.bullzip.com/products/a2p/info.php](http://www.bullzip.com/products/a2p/info.php) 
   * Steps to find correct file?
   * Steps to install?

## Step 1
(img)
* Click 'Next >'

## Step 2
(img)
* Click '...' next to 'Filename'
   * browse to AccessDB file: 'ethnographic_elements.accdb'
      * This is the file used to launch the current MTKEDB
* Security:
   * System DB: will be disabled
   * Username: will be disabled
   * Password: leave blank
* Click 'Next >'

## Step 3
(img)
* Click 'Create dump file'
* Dump File Options
   * Filename: The file you'd like to output to. If it already exists it will be overwritten.
* PostgreSQL Destination Database
   * Destination Database: Irrelevant - leave it alone or set it to tekdb
* Click 'Next >'

## Step 4
(img)
* Click 'Select All'
* Click 'Next >'

## Step 5
(img)
* You may check all
* Recommended:
   * [ ] Drop and recreate destination database
   * [x] Transfer indexes
   * [x] Transfer records
   * [x] Include column list in INSERT statements
   * [ ] Create tables (drops existing)
   * [x] Unicode (utf-8)
   * Field Information
      * [x] Default value properties
      * [x] Auto number properties
* Click 'Run Now'

## Step 6
* Check output for errors
* If no errors, click 'Exit'
