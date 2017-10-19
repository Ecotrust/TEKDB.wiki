# Migrating Data from Access to Postgres
* Download Bullzip Access to Postgres converter:
   * [http://www.bullzip.com/products/a2p/info.php](http://www.bullzip.com/products/a2p/info.php) 
   * Click on ![Download](http://www.bullzip.com/images/download48.png) 'Download' in the top-right corner of the page
   * Find 'Access To PostgreSQL' and click the '[Download](http://www.bullzip.com/download/a2p/msa2pgs_5_5_0_280.zip)' link on that row.
      * The above link will download the latest version at the time of this writing (Oct 2017).
   * Unzip the downloaded zip file (something like msa2pgs_5_5_0_280.zip) to get the enclosed .exe
   * Run the install .exe
      * If asked 'Do you want to run this file?' say 'Run'
      * Read and accept the agreement
      * Select an install location (or accept the default) and press 'Next >'
         * Default: C:\Program Files (x86)\Bullzip\MS Access to PostgreSQL
      * Choose if you'd like to create a Start Menu folder (if you don't, you'll need to remember where you installed it)
      * Choose if you'd like a Desktop or Quick Launch icon created
      * Finally, click 'Install'

## Step 1
![](https://github.com/Ecotrust/TEKDB/blob/master/docs/Access_Migration/Bullzip_1.png?raw=true)
* Click 'Next >'

## Step 2
![](http://www.bullzip.com/products/a2p/ss_sourcedatabase.png)
* Click '...' next to 'Filename'
   * browse to AccessDB file: 'ethnographic_elements_be.accdb'
      * This is not the file used to launch the current MTKEDB, but the file you must associate it with on it's first launch (the backend database something like, MTKEDB\backend\db\ethnographic_elements_be.accdb )
* Security:
   * System DB: will be disabled
   * Username: will be disabled
   * Password: leave blank
* Click 'Next >'

## Step 3
![](https://github.com/Ecotrust/TEKDB/blob/master/docs/Access_Migration/Bullzip_3.png?raw=true)
* Click 'Create dump file'
* Dump File Options
   * Filename: The file you'd like to output to. If it already exists it will be overwritten.
* PostgreSQL Destination Database
   * Destination Database: Irrelevant - leave it alone or set it to tekdb
* Click 'Next >'

## Step 4
![](https://github.com/Ecotrust/TEKDB/blob/master/docs/Access_Migration/Bullzip_4.png?raw=true)
* Click 'Select All'
* Click 'Next >'

## Step 5
![](https://github.com/Ecotrust/TEKDB/blob/master/docs/Access_Migration/Bullzip_5.png?raw=true)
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
![](https://github.com/Ecotrust/TEKDB/blob/master/docs/Access_Migration/Bullzip_6.png?raw=true)
* Check output for errors
* If no errors, click 'Exit'

## Move the File to the TEKDB Server:
* Put the .sql file somewhere where the TEK Database server can get to it, or upload it to the server using [WinSCP](https://winscp.net/eng/download.php)
* Ideally this can be uploaded directly through the tool admin, but this hasn't been sorted out yet.

## Import the data into the TEK DB:
* SSH into the TEK DB server (Windows users should use PuTTY)
   * Ask your Sysadmin if you don't know the credentials
* Change directory to the project folder:
   * `cd /usr/local/apps/TEKDB/`
* Activate the python virtual environment:
   * `source ./env/bin/activate`
* Change directory into the application folder:
   * `cd TEKDB/`
* Run the import script:
   * `python manage.py import_sql /PATH/TO/DATA.sql`
      * Where `/PATH/TO/DATA.sql` is where you put the .sql file from the Bullzip export on the Linux server.


