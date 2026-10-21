[Parent Page](media)
---
# The m (media) folder
## Example
```
<media>
	<cover type="relative">m/cover</cover>
	<marquee type="relative">m/marquee</marquee>
	<mixart type="relative">m/mixart</mixart>
	<screen type="relative">m/screen</screen>
	<video type="relative">m/video</video>
</media>
```

## Description
Other Emulation Station based frontends like Retrobat, RetoPIE, etc have always scraped and kept media within the same ROM System folder so that media and ROMs can be kept together. This has many advantages over splitting the media out into some other unrelated folder. Those systems however put all media types under a single media folder using type differentiators within file names like myTitle_screen.png. Instead moving all cover are under a cover subfolder makes it much easier for us to swap what gets displayed for cover, etc. 

