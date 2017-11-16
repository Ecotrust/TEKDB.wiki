# Requirements
The following is a list of prerequisites that should be met before attempting to install this tool for yourself:

* An Ubuntu Linux Server
   * version: 16.04 LTS or better
   * RAM: 4GB recommended
   * disk space: 100GB recommended. You may need more if you have a lot of media (photos, videos, audio, etc..) you would like to add.
   * CPU: 2 cores minimum
   * Permissions: either **sudo** user access or a cloud-based server that supports installation of:
      * PostgreSQL
      * PostGIS
      * Python3

If running on your own internal network:
* A Firewall opening the following ports to desired networks:
   * **:80** (for http)
   * **:22** (for ssh - you may use another if you'd prefer)
   * **:5432** (for PostgreSQL - you cannot open data in ArcGIS without this)
   * :443 (OPTIONAL - SSL port. If you want https, you will have to sort that out yourself - it is not covered in these documents)
   * :8000 (OPTIONAL - an easy port for running a test server for debugging)
