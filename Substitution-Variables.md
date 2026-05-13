[Parent Page](Home)
---

# Substitution Variables

Substitution variables are supported as follows:

## $DATA_DIR
Path to the default directory assigned to the package for its persistent data.
/data/user/0/com.pkg.name/
Private. Usually only accessible by the emulator itself (or root).

Resolved internally in the The Romulist App as follows:
context.packageManager.getApplicationInfo(packageName, 0).dataDir

## $FILE_PATH
 Path to file selected in romulist ui.

## $EXTERNAL_FILES_DIR
$EXTERNAL_FILES_DIR is resolved internally in the The Romulist App as follows:

val externalFilesDir = "/storage/emulated/0/Android/data/$packageName/files"

This path refers to the App-Specific Directory (ASD) on Android's internal storage. 
It is primarily used by apps to store persistent files that are unique to that application.
Publicly visible to the user/PC via USB, but managed by the app.
