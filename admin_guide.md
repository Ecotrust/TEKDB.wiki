# TEK DB Site Administration

Audience: A TEK DB user with privileges to log in to the Administration portion of the tool to make edits and add data.

## Navigating The Data in the Admin View
The data is organized into different sections under blue bars. Administrators will have full access, Data Editors are limited to editing the 'Records' and 'Relationships' sections. The bars are as follows:
* **ACCOUNTS**
   * This is where you will manage users and permissions
* AUTHENTICATION AND AUTHORIZATION
   * More fine-tuned control over permission groups - not a common task
* EXPLORE
   * Where Welcome, Help, and About content for the site can be edited
* **RECORDS**
   * Where to enter and edit information about physical things. More on this below.
* **RELATIONSHIPS**
   * Where to enter and edit information about the relationship between 'records'.
* SUPPLEMENTAL LOOKUPS
   * These manage what selections are available in many drop-downs when editing 'records' and 'relationships'

## Users and Permissions
Only users with Administrator privileges can create, edit, or delete user accounts.
For most cases, you will only need the "Users" link.
### Create a new user
* Click on the "ADD USER +" button in the top right of the page
* Give the user a username and a password
   * password must:
      * differ substantially from the username
      * contain at least 8 characters
      * not be a common password
      * not be entirely numeric
* Click 'SAVE' to move on to edit the details about the user (covered in next section)

### Edit User Details
The following fields are all directly editable except password, which provides a form to update.
* Username - name used for logging in. Best kept short and simple
* Password - password user will use for logging in
   * To change this, notice there is a link to change the password using 'this form.'
   * You cannot view a user's password, or even look it up. They are all encrypted upon storage. If a password is lost, it must be reset.
* First Name
* Last Name
* Email address - this data is neither shared beyond the tool, nor part of an automated email list.
   * not required
* Affiliation - the Tribe the user is affiliated with
* Title - The user's title
* Access level:
   * -----
      * Defaults to the same permissions as 'Reader' (Read Only). See below.
   * Administrator
      * Can browse the database.
      * Can Add, Edit, or Delete anything. 
      * Only give this to those who need it and can be trusted (the fewer the better)
      * **NOTE:** if passwords are lost, the Systems Administrator or IT department should be able to get you back in via [the SysAdmin Documentation](sysadmin_guide#lost-django-admin-password).
   * Editor
      * Can browse the database.
      * Can Add, Edit, or Delete 'Records' and 'Relationships' only.
   * Reader
      * Can browse the database
      * If a Media record is marked as 'Limited Access' they will not be able to view or download the file, only the record describing it.
* Last login
   * The date and time that the user last logged in to the TEK DB
   * This data is tracked automatically, but can be set by hand here.
* Date joined
   * The date and time that the user's record was created.
   * This data is tracked automatically, but can be set by hand here.

## Updating The Data
### Explore - Page Contents
This section is unique:
* The page records are already created for you
   * Do not add 'PAGE CONTENT' records to this list
   * Be sure to always have the following records:
      * Welcome
      * Help
      * About
* Rather than the usual text and select fields, this record has a 'Rich Text Editor' for its main field
* Data can be entered into two ways.

Taking a look at the fields you have:
* Page - This determines what page on the site will display the content you enter into the fields below. Currently the tool only offers 3 pages that can be controlled from here: 'Welcome', 'Help', and 'About. All three are required, so be sure to have 3 records, each with a separate value for this field. 
* Content - The rich text editor allows any user who can use a word processor to control the content and the look/feel of the web page as displayed to the user. This includes images, color, font, justification, and even links.
* Is html - If selected, 'Content' will be ignored and the page will render whatever html you put in the 'Html content' field. 
*Html content - We don't expect most users to know html, but if the time comes when you want more control over the look of the landing page beyond what the rich text editor offers - and you can express that in html, then select the 'Is html' field above, then insert your html here.

### Records
There are 5 types of physical things that this database will have entries for:
#### Activities
These are physical activities people participate in. They are required to be associated with a Place Resource.
Fields:
* Place resource (required) - a 'Place Resource' record.
   * This can be added or edited 'on-the-fly' using the pencil (edit) and green plus (add) icons
* Participants - select from a list of lookup participants
   * The options come from items under 'Supplemental lookups - Participants' covered below.
   * This can be added or edited 'on-the-fly' using the pencil (edit) and green plus (add) icons
      * only by Administrator users.
* Technique - select from a list of lookup techniques
* Excerpt - a blurb or description of the activity from source material
* Activity type - select from a list of lookup activities
* Full activity description - A complete description of the activity

Relationships:
* Bibliographic Sources
* Media

#### Bibliographic Sources
Formerly 'Citations'.

Source materials where records can be references in detail.

Fields:
* Reference Type - This must be selected before you are presented with fields to fill in for the source.


## Maps and Spatial Data
