# TEK DB Technical Information and Maintenance Guide for Docker Installed Applications 

In 2026, the Ecotrust Software team added support for installing the TEK DB project with Docker. Below is a guide for System Admins on how to maintain their Docker deployed instance. 

## Dependency Stack
* Operating System (pick 1): 
   * **Ubuntu 24.04 LTS** (recommended/supported, 26.04 and newer LTS)
   * Other Linux Server distributions
   * Windows Server
* Docker Engine (pick 1):
   * Docker Engine for Linux (Docker CE)
   * Docker Desktop

## Code Source
All code and documentation is available for free (under the [MIT license](https://raw.githubusercontent.com/Ecotrust/TEKDB/main/LICENSE)) on Github:
[https://github.com/Ecotrust/TEKDB](https://github.com/Ecotrust/TEKDB)

## Exporting the data
If you are reinstalling the tool and need to preserve or migrate your data you can create a 'fixture' (a backup file) that can be imported into new instances of the TEK DB.

### Automated Export for Backup
In 2022, a new feature was added to simplify the process below – it allows users with administrative privileges to export a zipped archive file containing a 'fixture' file to restore database records, as well as a folder containing all relevant media files (videos, photos, audio, pdfs, etc…) supported by the database.

1. Log in to with admin credentials.
2. In the top right corner, select the dropdown and click 'administration' to navigate to the Django Administration dashboard.
> **Warning:** the following step downloads all of the traditional knowledge that has been accumulated into the database thus far, captured in a single, unencrypted file.
3. Click the 'Export to .zip' button

## Manual Export for Backup
1. Determine a safe place to write the file
2. Determine a meaningful name for the file, such as `tek_db_fixture_YYYYMMDD.json`, with YYYYMMDD being today's date
3. Navigate to your project where you have Docker running and run the following command:
```bash
docker exec tekdb_web python manage.py dumpdata --indent=2 auth.Group Lookup.LookupPlanningUnit Lookup.LookupTribe Lookup.LookupHabitat TEKDB.Places Lookup.LookupResourceGroup TEKDB.Resources Lookup.LookupPartUsed Lookup.LookupCustomaryUse Lookup.LookupSeason Lookup.LookupTiming Relationships.PlacesResourceEvents Lookup.LookupParticipants Lookup.LookupTechniques Lookup.LookupActivity TEKDB.ResourcesActivityEvents Lookup.People Lookup.LookupReferenceType Lookup.LookupAuthorType TEKDB.Citations Relationships.PlacesCitationEvents Lookup.CurrentVersion Lookup.LookupLocalityType TEKDB.Locality Relationships.LocalityGISSelections Relationships.LocalityPlaceResourceEvent Lookup.LookupMediaType Lookup.LookupUserInfo TEKDB.Media Relationships.MediaCitationEvents Relationships.PlaceAltIndigenousName Relationships.PlaceGISSelections Relationships.PlacesMediaEvents Relationships.PlacesResourceCitationEvents Relationships.PlacesResourceMediaEvents Relationships.ResourceActivityCitationEvents Relationships.ResourceActivityMediaEvents Relationships.ResourceAltIndigenousName Relationships.ResourceResourceEvents Relationships.ResourcesCitationEvents Relationships.ResourcesMediaEvents Accounts.UserAccess Accounts.Users explore.PageContent > /path/to/your/file.json
```
