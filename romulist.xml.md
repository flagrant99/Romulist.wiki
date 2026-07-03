[Parent Page](Home)
---
# Summary
Place romulist.xml files in [subfolders](Subfolder-Names) to change behavior in the File Folder Browser Screen as we enter that folder.

# Example XML
romulist is the root node in the xml.

```
<romulist>
	<folder name="Sega Genesis" extensions="zip, 7z" use_gamelistxml_names="Y">
		  <intent name="genesis_plus_gx" packageName="com.retroarch.aarch64" packageName32="com.retroarch.ra32" className="com.retroarch.browser.retroactivity.RetroActivityFuture">
		    <action name="android.intent.action.MAIN" />
		    <extra name="ROM" value="$FILE_PATH" />
		    <extra name="LIBRETRO" value="$DATA_DIR/cores/genesis_plus_gx_libretro_android.so" />
		    <extra name="CONFIGFILE" value="$EXTERNAL_FILES_DIR/retroarch.cfg" />
		  </intent>
		  <alt_intents>
		    <intent name="picodrive" packageName="com.retroarch.aarch64" packageName32="com.retroarch.ra32" className="com.retroarch.browser.retroactivity.RetroActivityFuture">
		      <action name="android.intent.action.MAIN" />
		      <extra name="ROM" value="$FILE_PATH" />
		      <extra name="LIBRETRO" value="$DATA_DIR/cores/picodrive_libretro_android.so" />
		      <extra name="CONFIGFILE" value="$EXTERNAL_FILES_DIR/retroarch.cfg" />
		    </intent>
		    <intent name="genesis_plus_gx_wide" packageName="com.retroarch.aarch64" packageName32="com.retroarch.ra32" className="com.retroarch.browser.retroactivity.RetroActivityFuture">
		      <action name="android.intent.action.MAIN" />
		      <extra name="ROM" value="$FILE_PATH" />
		      <extra name="LIBRETRO" value="$DATA_DIR/cores/genesis_plus_gx_wide_libretro_android.so" />
		      <extra name="CONFIGFILE" value="$EXTERNAL_FILES_DIR/retroarch.cfg" />
		    </intent>
		 </alt_intents>
		 <media>
			<cover type="fixed">/storage/emulated/0/ROMs/megadrive/m/cover</cover>
			<marquee type="relative">m/marquee</marquee>
			<mixart type="relative">m/mixart</mixart>
			<screen type="relative">m/screen</screen>
			<video type="relative">m/video</video>
		 </media>
	</folder>
	<exclusions>
		<folder name="m" />
		<folder name="r" />
		<folder name="u" />
	</exclusions>
</romulist>
```

# romulist.folder
1. name Displayed in File/Folder Header in UI.
2. extensions: files are displayed matching this comma delimited list of extensions.

## romulist.folder.use_gamelistxml_names
See [use_gamelistxml_names](use_gamelistxml_names).

## romulist.folder.intent
1. name. Main Intent displayed in File/Folder Header in UI. alt_intent names are displayed as buttons in detail for alternate launch methods.
2. packageName. For example com.retroarch.aarch64
3. packageName32. For example com.retroarch.ra32
4. className. For Example com.retroarch.browser.retroactivity.RetroActivityFuture

### romulist.folder.intent.action 
1. name. For example "android.intent.action.MAIN"

### romulist.folder.intent.extra
1. Extra arguments passed to the app we are launching.
2. [Substitution variables](Substitution-Variables) are supported.

### romulist.folder.alt_intents
1. Alternate Intents are displayed as button in detail.
2. Lets say you want the option to use different Retroarch cores on demand.
3. Can be different apps as well.

### folder.media
[media](media) is supported.

### exclusions
1. folders matching these names are excluded from the files/folders list.
2. For example media directories should be excluded.





