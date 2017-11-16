# Requirements
The following is a list of prerequisites that should be met before attempting to install this tool for yourself:

## Server
* An Ubuntu Linux Server
   * version: 16.04 LTS or better
   * RAM: 4GB recommended
   * disk space: 100GB recommended. You may need more if you have a lot of media (photos, videos, audio, etc..) you would like to add.
   * CPU: 2 cores minimum
   * Permissions: either **sudo** user access or a cloud-based server that supports installation of:
      * PostgreSQL
      * PostGIS
      * Python3

## Web Browser
* Internet Explorer 9 or better
* Microsoft Edge
* Google Chrome
* Mozilla FireFox
* Safari

## Administrator
This tool requires at least 1 user (preferably more) to be in charge of getting users registered and set up with passwords and curating the data in the database.

## IT
### If running on your own internal network:
* A Firewall opening the following ports to desired networks:
   * **:80** (for http)
   * **:22** (for ssh - you may use another if you'd prefer)
   * **:5432** (for PostgreSQL - you cannot open data in ArcGIS without this)
   * :443 (OPTIONAL - SSL port. If you want https, you will have to sort that out yourself - it is not covered in these documents)
   * :8000 (OPTIONAL - an easy port for running a test server for debugging)
### Backups
* Backups are **NOT** provided out of the box. You will need to have your own strategy for ensuring the resilience of your data. 
### Patching
* Security patches are applied automatically if all installation instructions are followed on recommended systems
* Downloading future tool updates:
   * Can be done for free by a systems administrator (following [this document](https://github.com/Ecotrust/TEKDB/wiki/sysadmin_guide#updating-the-code))
   * This is not required for the tool to run
