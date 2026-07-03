[Parent Page](romulist.xml)
---
# Summary
Controls how game names are displayed in Main Folder/Files list display. Can use file name with extension (N) or lookup game name in gameslist.xml (Y) and display game title instead. For Mame and fbneo where file names are short setting this to Y is recommended. To lookup and replace file name with game title, gameslist.xml must exist in same folder as romulist.xml in game system root. 

# use_gamelistxml_names
Can be Y or N. 

## Location
In roumlist.xml 

```
<romulist>
	<folder name="Sega Genesis" extensions="zip, 7z" use_gamelistxml_names="Y">
</romulist>
```