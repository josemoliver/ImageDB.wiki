**_Keep it neat and simple, let the photo management application do the heavy lifting._**


![photo collection folder structure](https://github.com/josemoliver/ImageDB/blob/main/blob/Photo_Folder_Organization.png)

Organizing photo collections on a computer hard drive is easiest when you establish a clear folder structure and consistent file-naming rules. It also helps when developing a backup strategy. While the filename and folder structure are not part of the embedded metadata, it does provide useful organization structure, think of these as the albums where photos are kept.

## Folder Stucture
An approach can be to divide your entire collection into yearly folders (such as 2025, 2024, 2023) or into broad subject areas like work projects, academic topics, or personal categories. Let’s call these "top-tier" folders your “photo library folders”. 

Within each “photo library folder”, subfolders can be prefixed with a date in the YYYY-MM-DD format to allow natural chronological sorting. 
It may also be helpful to include an _unsorted subfolder for images that still need attention, whether they’re missing metadata or simply haven’t been categorized yet. Photos in the _unsorted folder will eventually be moved to another subfolder Starting the subfolder name with an underscore keeps the “unsorted” folder on top when the subfolder is listed. 

![Example photo collection folder structure](https://github.com/josemoliver/ImageDB/blob/main/blob/Photo_Folder_Structure.png)

_Image 1 - Example Folder Structure_: "Top-level" photo library folders denote years while subfolder are are prefixed with dates. Note that for some folder which may span multiple dates "00" is used in as a day. Misc family photos are kept in a single subfolder for the year.

Depending on your workflow, within the “unsorted” subfolder you may create other subfolders as well, but when using a photo management application use the applications “flags” and/or “labels” functionality to identify photos which may need corrections or may be missing something.

![photo collection box](https://github.com/josemoliver/ImageDB/blob/main/blob/Photo_Archive_Box.png)


## File Naming Convention

For file naming, aim for filenames that are unique more than descriptive. A recommended format is YYYYMMDD-CameraModelOrIdentifier-SequentialNumber, which preserves chronological order, helps prevent duplicates names. For example, say I have an image which was taken on November, 15 2025 using a Canon G9x, the filename could be set as:

`20251115-G9x-00123.jpg`

Including camera or device identifier is useful if multiple devices are used. Say you and partner travel together and both have same iPhone. You may opt to use iPhone1 and iPhone2 in your filenames to differentiate.

If a date is not known, as might be the case when digitizing or scanning old family photographs, a different suffix could be used to denote that. 

Scanned images could use a nomenclature such as SCN-ScanSetIdentifier-SequentialNumber. Where ScanSetIdentifier could be used to link to a group of photographs in a box or other physical storage medium. Make sure that the physical storage medium is also labeled so that it can be linked back to the digital copies. For example, a scanned image kept in a box or physical album labeled A101 can be named as:

`SCN-A101-00123.jpg`

Optionally, you may use a diffrent sufix to denote the physical medium, say for a scanned negative use instead "NEG_", "SLD_" for a scanned slide, or "PRN_" for a photo print.

The same base name (Example: PRN_A101-00123.jpg) with a prefix appended to the filename such as "-front" or "-back" could be used for when scanning two sides of a printed photograph.

Including a particular subject such as “birthday” in the filename may be helpful, but you may rather concentrate on describing the photo within the photo metadata itself.

If an image file is edited, such as applying color adjustments or cropping, save the file as a copy and avoid replacing the original image. Adding a suffix with a sequential number can help in identifying such edits. For example, save the edited image appending a “-1, -2, -3, etc”.

***

## How does this fit in in ImageDB?
ImageDB assumes a similar folder structure has been used. The table PhotoLibrary is meant to list the "top-tier" photo library collection folder. ImageDB iterates thru the photo libraries listed in this table when scanning. The user can specify a scan to a single folder using the 'folder' command line parameter.

Subfolders contained in each "Photo Library" folder are written to the Image.Album field. If multiple subfolders are nested, their names are appended with a "-". The idea is for a curator can later quicky generate reports on Album contents. For example, the vAlbums view in the ImageDB database will list all the subfolder/albums with their file count and DateTimeTaken ranges. This may help in identifying date outliers. 
