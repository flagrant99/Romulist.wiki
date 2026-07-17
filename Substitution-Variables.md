[Parent Page](Romulist.xml)
---

# Intents Substitution Variables

```
<extra name="ROM" value="$FILE_PATH" />
<extra name="LIBRETRO" value="$DATA_DIR/cores/genesis_plus_gx_libretro_android.so" />
<extra name="CONFIGFILE" value="$EXTERNAL_FILES_DIR/retroarch.cfg" />
```

Substitution variables are supported as follows:

## $DATA_DIR
Path to the default directory assigned to the package for its persistent data.
/data/user/0/com.pkg.name/
Private. Usually only accessible by the emulator itself (or root).

Resolved internally in the The Romulist App as follows:
context.packageManager.getApplicationInfo(packageName, 0).dataDir

## $FILE_PATH
1. Old style Path to file selected in romulist ui.
2. raw string pointing to a physical location on disk.
3. Example: /storage/0000-0000/ROMs/gc/game1.rvz
4. Here is where the file is; I hope you have permission to open it.
5. Use with Retroarch and older apps.

## $CONTENT_URI
1. New style Path to file selected in romulist ui.
2. virtual address provided by your app’s FileProvider
3. Example: content://io.github.flagrant99.romulist.fileprovider/root/storage/0000-0000/ROMs/gc/game1.rvz
4. I have this file, and I am giving you temporary permission to read it through me.
5. Use with Dolphin and newer apps.

## $EXTERNAL_FILES_DIR
$EXTERNAL_FILES_DIR is resolved internally in the The Romulist App with the following Kotlin Code:
```
val packageName = if (is64Bit) currentIntentCfg.packageName else (currentIntentCfg.packageName32 ?: currentIntentCfg.packageName)
val externalFilesDir = "/storage/emulated/0/Android/data/$packageName/files"
```

This path refers to the App-Specific Directory (ASD) on Android's internal storage. 
It is primarily used by apps to store persistent files that are unique to that application.
Publicly visible to the user/PC via USB, but managed by the app.

## $FOLDER_PATH
Lets say we have a rax file with the following ROM Path using the bennugd RetroArch Core. 
```
<extra name="ROM" value="/storage/CAAC-FFBF/ROMs/ports/sorr/SorR.dat" />
```
We can make this work on any SD Card as follows
```
<extra name="ROM" value="$FOLDER_PATH/sorr/SorR.dat" />
```
$FOLDER_PATH will be evaluated using the selected .rax file.

# Media Substitution Variables

```
<screen type="fixed" useSubfolder="true">/storage/emulated/0/ES-DE/downloaded_media/$PARENT_FOLDER_NAME/screenshots</screen>
<screen type="fixed" useSubfolder="true">/storage/emulated/0/ES-DE/downloaded_media/colecovision/screenshots</screen>
```

## $PARENT_FOLDER_NAME
If Romulist.xml exists inside of the colecovision subfolder the above two lines are equivelant. 
