Inside the ```config``` folder of the application after installation you will find three files which can be (and need to be) edited in order to achive the result acording to your needs. By default, the install folder should be found inside ```C:\Program Files (x86)```. 

## Edit auth.json
This file is **required** to be edited during install procedure in order for the program to work at all. Check [this link](https://github.com/Andrei7506238/SubInc/wiki/Integrate-with-qBittorent) for more info.

## Edit settings.json
After opening the file in notepad it should look like this: 
```
{
  	"mkvmerge-path" : "mkvtoolnik\\mkvmerge.exe",
	"use-bearer-auth" : true,
	"languages" : "ro",
	"subtitled_movie_prefix" : "SUB_",
	"delete-subtitle-file-after-task-done" : true,
	"replace-original-file-after-task-done" : false
}
```

- The "mkvmerge-path" value is the path to the mkvmerge.exe program needed for the app to work. If you already installed this program and want to save your custom installation you can change this setting. Otherwise it should be left as it is now.   
- The "use-bearer-auth" states the default auth mechanism into opensubtitles.com. This should be left on true as it offers the possibility to download more subtitles daily. It this mechanism fails it will default to the basic auth using API-KEY. This should be left as it is. Possible values: ```true```/```false```   
- The "languages" value controls which are the wanted languages to be downloaded. This setting is very important and **needs** to be changed to your desired language. More info on the [install page](https://github.com/Andrei7506238/SubInc/wiki/Install-Guide---Windows#2-edit-settingsjson) page.   
- The "subtitled_movie_prefix" is the prefix added to the file name after integrating the subtitle. This setting is ignored if ""replace-original-file-after-task-done" is set to ```true```.
- The "delete-subtitle-file-after-task-done", as the name implies, states whether the subtitle file (.SRT) should be deleted or not after the operation is finished. Values: ```true```/```false```
- The "replace-original-file-after-task-done" controls whether the resulted file (movie + encoded subtitle) replaces the original file or the resulted file is put beside the original, getting the prefix set above. For safety reasons I would advise to leave the option to ```false```. Values: ```true```/```false```

## Edit validCategories.txt
This file contains all qBittorent categories on which the software will run, on one line each, without spaces. You can safely remove/add new lines to your desire.

```
###MOVIES_CATS###
movie
movies
###ANIME_CATS###
anime
animes
###TV_CATS###
tv
television
tvs
###SERIAL_CATS###
serial
serials
...........
```

Check the [qBittorent integration](https://github.com/Andrei7506238/SubInc/wiki/Integrate-with-qBittorent) page for more info. 