[Parent Page](Home)
---
# Example XML
romulist is the root node in the xml.

```
<romulist rows="10" cols="100">
	<folder name="Sega Genesis" extensions="zip">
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
			<cover>m/cover</cover>
			<marquee>m/marquee</marquee>
			<mixart>m/mixart</mixart>
			<screen>m/screen</screen>
			<video>m/video</video>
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

## romulist.folder.intent
1. packageName. For example com.retroarch.aarch64
2. packageName32. For example com.retroarch.ra32
3. className. For Example com.retroarch.browser.retroactivity.RetroActivityFuture

### romulist.folder.intent.action 
1. mame. For example "android.intent.action.MAIN"

### romulist.folder.intent.extra
Substition variables are supported as follows:

1. $DATA_DIR
Path to the default directory assigned to the package for its persistent data.
2. $FILE_PATH
Path to file selected in romulist ui.
3. $EXTERNAL_FILES_DIR
"/storage/emulated/0/Android/data/$packageName/files"