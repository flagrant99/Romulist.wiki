[Parent Page](Romulist.xml)
---
media is matched against file title using path. Images must be png, PNG. jpg or JPG. videos must be mp4.

```
<media>
	<cover type="fixed" useSubfolder="false">/storage/emulated/0/ROMs/megadrive/m/cover</cover>
	<marquee type="relative" useSubfolder="false">m/marquee</marquee>
	<mixart type="relative" useSubfolder="false">m/mixart</mixart>
	<screen type="fixed" useSubfolder="true">/storage/emulated/0/ES-DE/downloaded_media/colecovision/screenshots</screen>
	<video type="relative" useSubfolder="false">m/video</video>
</media>
```

# type
Every media type gets it's own path. This way you can split media on internal and external storage however you want.
If type is fixed the path specified must be fixed from root of storage. For example with Android internal storage you could have something like /storage/emulated/0/ROMs/megadrive/m/cover. if relative the path specified is relative to this romulist.xml file. For example m/cover

# useSubfolder
## true
true means media is matched using subfolders along with source game title. For example, lets say you have mygame.zip in a subdirectory called favorites. 
ROMs/system/favorites/mygame.zip. This would require 

For ES-DE media matching set to true.

##false
false means to use flat path. In other words the media file should be located directly in specified media path regardless of subdir the source title rom exists in. 




# cover
Displayed in Detail

# marquee 
Displayed in Landscape mode list and vertical detail

# mixart 
Displayed in Detail

# screen 
Displayed in Landscape mode list, fallback if no mixart in detail

# video 
Displayed in Landscape mode list and vertical detail


![Device Screen Image](https://github.com/flagrant99/Romulist/raw/master/.github/wiki-images/VerticalDetail.jpeg)