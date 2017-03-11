#Converting Database Schema: From Access to Django
*Audience: Developers looking to recreate this process for new databases or due to bugs discovered down the line necessitating starting over again*

What follows is the process used to generate the Django schema (models.py) starting with the supplied Access 2010 database file.

##Install and Configure MySQL
* (Where to get it)
* (Determining appropriate version/architecture build)
* (how to run it)
* (any possible confusing or custom steps for this process)
  * (confusing step 1...)

##Connect to Access Database
* (How to point MySQL at Access DB File)
* (Other things I'm forgetting):
  * (Creating empty MySQL DB)
  * (Steps to import schema/data)
  * (naming conventions)

##Install Django and Dependencies
* (Briefly where to go and any particularly confusing steps - when possible simply link to existing docs rather than re-write in detail)
* (List of dependencies and versions that need to be installed to the system (non-python packages, but DOES include python))
* (Spinning up your virtual environment - any particularly complicated steps)
  * `command line entries look like this!`
* (List of python packages to be installed to your virtual environment)

##Generating your Django Schema
* (? create new Django project)
* (Django settings for MySQL backend)
* (Process or command that actually reads the MySQL DB and creates the models.py file for Django)