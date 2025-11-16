## Missing or Incomplete Metadata 
No title, caption, or description. Location fields left blank even though GPS data (latitude and longitude) is available. Missing creator/photographer information.
* **vGeneralMetadata** view will display the Title, Description, Exif Date, Creator, Rights, Location, Tag and People Tag information on your photo collection. Identify empty or missing information. Some of these fields such as Title, Description, Creator, Rights and Location have been aggregated from equivalent EXIF, IPTC and XMP fields so later analysis may be needed.
* **vMissingGeoTags** view will list files with missing Geotag information. Start with file which may already containg geocoordinates. Several photo managers will perform a reverse geolocation search which will auto-populate these fields.
 
## Missing or Incorrect Date/Time
Camera clock not set correctly, causing photos to appear in the wrong chronological order. Time zones not adjusted, especially when traveling.
* **vDates** view will display the standard date values. Firstly, ensure that the Exif DateTimeOriginal field is populated as it is usually the primary field used by most applications. The provided DateTimeOriginal field is an aggregated field, determined by other date fields and may also take into consideration the file’s create date is no known date is provided.
* The **vAlbum** view will list min and max DateTimeTaken values, use this view to identify outliers in subfolders by sorting by the Days fields, which will list the number of date in the Min/Max range.

## Inconsistent Tagging
Tags/keywords not standardized (e.g., “vacation,” “Vacation,” “vacations”). Using overly personal or ambiguous tags that won’t help future searching.
* **vTagCount** will display the tags used in your photos along with a count. Sort by tag name value to identify non standardized tags.  

## Wrong or Outdated Creator and Copyright Info
No copyright/usage information added. Incorrect photographer attribution when multiple people use the same camera.
* Use the **vGeneralMetadata** to review the Creator and Copyright fields. 

## Conflicting Fields / Stripped Metadata 
Same information written to EXIF, IPTC, and XMP—but not synchronized. Metadata is overwritten during export or editing as some software may not handle or respect file metadata accordingly. Some social platforms, messaging apps, or export settings remove EXIF/IPTC/XMP data entirely. Using multiple programs (e.g., Lightroom, DigiKam, Apple Photos) that write metadata differently can also lead to conflict.
* Several views can be used to analyze the EXIF, IPTC and XMP metadata values are synchronized following the Metadata Working Group (MWG) specifications such as: **vTitles**, **vDescriptions**, **vDates**, **vCreator**, **vRights**, **vLegacy_IPTC_IMM** (These are IPTC-IMM fields, some applications still support them but are mostly obsolete as they have field size and character limitations).

## People Tags
People tags may be assigned to the wrong person or appear inconsistent, with multiple tags for one individual. Face regions can be invalidated by cropping or resizing images.

* **vPeopleTag** count shows all People Tags in your photo collection, helping you spot duplicate names (e.g., John Doe and John E. Doe). It also displays tag date ranges, making it easier to find tagging errors, such as a tag assigned before a person was born.
* **vRegionMistmatch** view compares the MWG AppliedToDimensions tag with actual image dimensions to check for consistency. Cropping or resizing without updating MWG regions can cause mismatches, leading to errors in face region interpretation.

