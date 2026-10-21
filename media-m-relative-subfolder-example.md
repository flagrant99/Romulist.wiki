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

## Overview
1. Keep all media within same system roms folders under the m (media) subdir. Keeping media with roms has many advantages.
2. Split media types into subdirs for easy swapping.
3. match only by rom file title key, ignoring rom subdir location so that rom can be moved into and out of a favorites subdir without breaking matching.
4. Works with all Systems as always relative to Romulist.xml file location.
