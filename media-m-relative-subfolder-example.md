[Parent Page](media)
---
# The m (media) folder
## Example
```
<media>
	<cover type="relative" useSubfolder="false">m/cover</cover>
	<marquee type="relative" useSubfolder="false">m/marquee</marquee>
	<mixart type="relative" useSubfolder="false">m/mixart</mixart>
	<screen type="relative" useSubfolder="false">m/screen</screen>
	<video type="relative" useSubfolder="false">m/video</video>
</media>
```

## Overview
1. Keep all media within same system roms folders under the m (media) subdir. Keeping media with roms has many advantages.
2. Split media types into subdirs for easy swapping.
3. match only by rom file title key, ignoring rom subdir location so that rom can be moved into and out of a favorites subdir without breaking matching.
4. Works with all Systems as always relative to Romulist.xml file location.


## useSubfolder = false
match only by rom file title key, ignoring rom subdir location so that rom can be moved into and out of a favorites subdir without breaking matching.

