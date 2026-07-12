[Parent Page](Device-Screen)
---

## Packages

Lists Installed Package Names on the Device. On Android Package Names are unique identifiers for apps. Using these Package Names we can specify what we want to launch.

![Device Screen Image](https://github.com/flagrant99/Romulist/raw/master/.github/wiki-images/InstalledPackages.png)

Useful for determining packageName attribute value to be used in an [[rax files]] intent node. 


```
<romulist>
    <app name="Streets of Rage X">
		  <intent name="sorx" packageName="org.sorx.engine" className="org.openbor.engine.GameActivity">
		    <action name="android.intent.action.MAIN" />
		  </intent>
    </app>
</romulist>
```

## Activities 
className can be determined from the Activities screen for a given package.

![Device Screen Image](https://github.com/flagrant99/Romulist/raw/master/.github/wiki-images/ActivitiesScreen.png)