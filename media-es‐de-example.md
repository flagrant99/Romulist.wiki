[Parent Page](media)
---
# Summary
Romulist can be used along with ES-DE. To do this We must tell Romulist where ES-DE Media exists. 

# ES-DE
ES-DE requires all media to be in one folder. For newer devices this is fine. The downside is on older devices you cannot split it and increase performance by putting box art on internal storage and videos on external storage, etc. 

## downloaded_media
### On Internal Storage
The default location is /storage/emulated/0/ES-DE/downloaded_media/ 
### On External Storage
The default location is /storage/ABCD-1234/emulated/0/ES-DE/downloaded_media/

## system name
Beneath the downloaded_media you must have lower case system names such as
* fbneo
* gamegear
* mame
* nes

## title names include subfolders
Instead of just matching by game file title Keys alone, ES-DE requires media exist in matching subpaths to match. For example downloaded_media/mame/0Best/a/10yard.png.

# Example
1. This example assumes ES-DE is installed on same storage device. 
2. Uses $Parent_FOLDER_NAME substitution variable so can be used for any system.
3. $Parent_FOLDER_NAME dynamically inserts ParentFolderName of this Romulist.xml.
```
<media>
	<cover type="relative" useSubfolder="true">../../ES-DE/downloaded_media/$PARENT_FOLDER_NAME/covers</cover>
	<marquee type="relative" useSubfolder="true">../../ES-DE/downloaded_media/$PARENT_FOLDER_NAME/marquees</marquee>
	<mixart type="relative" useSubfolder="true">../../ES-DE/downloaded_media/$PARENT_FOLDER_NAME/miximages</mixart>
	<screen type="relative" useSubfolder="true">../../ES-DE/downloaded_media/$PARENT_FOLDER_NAME/screenshots</screen>
	<video type="relative" useSubfolder="true">../../ES-DE/downloaded_media/$PARENT_FOLDER_NAME/videos</video>
</media>
```
