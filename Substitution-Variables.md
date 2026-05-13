# Substitution Variables

Substitution variables are supported as follows:

## $DATA_DIR
Path to the default directory assigned to the package for its persistent data.

## $FILE_PATH
 Path to file selected in romulist ui.

## $EXTERNAL_FILES_DIR
Internally in Kotlin $EXTERNAL_FILES_DIR is resolved as follows:

val externalFilesDir = "/storage/emulated/0/Android/data/$packageName/files"

This path refers to the App-Specific Directory (ASD) on Android's internal storage. 
It is primarily used by apps to store persistent files that are unique to that application.
