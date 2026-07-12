# rax
When you want to launch an app directly you can use a .rax file. 

## Pegasus.rax Example
```
<romulist>
	<app name="Pegasus">
		  <intent name="Pegasus" packageName="org.pegasus_frontend.android" className="org.pegasus_frontend.android.MainActivity">
		    <action name="android.intent.action.MAIN" />
		    <category name="android.intent.category.LAUNCHER" />
		  </intent>
	</app>
</romulist>
```

## apps folder
If an apps folder exists the following romulist.xml will be copied into it if it does not already exist. This causes .rax files to be listed with the apps folder and to hide the m folder where media matching rax filenames will be used to display as each file is selected.

### romulist.xml
```
<romulist>
	<folder name="Android Applications" extensions="rax">
		 <media>
			<marquee type="relative">m/marquee</marquee>
			<screen type="relative">m/screen</screen>
		 </media>
	<exclusions>
		<folder name="m" />
	</exclusions>
	</folder>
</romulist>
```

## Streets of Rage Remake.rax Example
Using bennugd core for retroarch to launch SorR.dat using $FOLDER_PATH substitution variable.
```
<romulist>
    <app name="Streets Of Rage Remake">
		  <intent name="bennugd" packageName="com.retroarch.aarch64" packageName32="com.retroarch.ra32" className="com.retroarch.browser.retroactivity.RetroActivityFuture">
		    <action name="android.intent.action.MAIN" />
		    <extra name="ROM" value="$FOLDER_PATH/sorr/SorR.dat" />
		    <extra name="LIBRETRO" value="$DATA_DIR/cores/bennugd_libretro.so" />
		    <extra name="CONFIGFILE" value="$EXTERNAL_FILES_DIR/retroarch.cfg" />
		  </intent>
    </app>
</romulist>
```