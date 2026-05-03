### Parent Page
[Home](Home)
---
romulist is the root node in the xml.

# romulist.folder
1. name TODO: Display in UI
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