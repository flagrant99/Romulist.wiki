[Parent Page](Romulist.xml)
---
media is matched against file title using flat path. This means the media should be in specified directory, not subdirectories. Images must be png, PNG. jpg or JPG. videos must be mp4.

```
<media>
	<cover type="fixed">/storage/emulated/0/ROMs/megadrive/m/cover</cover>
	<marquee type="relative">m/marquee</marquee>
	<mixart type="relative">m/mixart</mixart>
	<screen type="relative">m/screen</screen>
	<video type="relative">m/video</video>
</media>
```

# type
if type is fixed the path specified is fixed. For example with Android internal storage you could have something like /storage/emulated/0/ROMs/megadrive/m/cover. if relative the path specified is relative to this romulist.xml file. For example m/cover

# useSubfolder
false means to use flat path. In other words the media file should be located directly in specified media path regardless of subdir the source title exists in. true means media is in subfolder matching source title. For ES-DE media matching set to true.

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