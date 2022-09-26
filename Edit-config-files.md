Inside the ```config``` folder of the application after installation you will find three files which can be (and need to be) edited in order to achive the result acording to your needs. By default, the install folder should be found inside ```C:\Program Files (x86)```. 

# Edit auth.yaml
This file is **required** to be edited during install procedure in order for the program to work at all and everything you need to know about this is already there. Check [this link](https://github.com/Andrei7506238/SubInc/wiki/Integrate-with-qBittorent) for more info.

______

# Edit settings.yaml
```
# The language/languages code of the subtitle you want to download.
languages : en
```
This is where you can set the language/languages the desired subtitle should have. This option is described more in the install guide. Only one subtitle will be downloaded having one of the languages described above.


```
# The path where mkvmerge.exe is on your computer. Leave as it is now (mkvtoolnik\\mkvmerge.exe).
mkvmerge-path : mkvtoolnik\\mkvmerge.exe
```
As the comment says, you shouldn't change this unless you know what you are doing. Might be usefull for using a particular version of mkvmerge of saving a little bit of space.


```
# The path of the file you want to save the logs for failed subtitle download. Useful for debugging.
# Leave it as it is. If you don't want the program to save logs leave the field below empty
error-file_path: files_errors.log
```


When having troubles a log file containing all the errors encountered during the operation is usefull for the programer.
It can be found inside the path specified above (by default it creates a file called files_errors.log inside the install folder).
In order to disable this just let the value empty 


```
# Should the program try to authenticate with username and password for downloading files before trying
# just with the API KEY?
# Leave it set to true unless the authentification fails or takes too long. In that case set it to false
use-bearer-auth : true
```
The program will try to auth using the OpenSubtitles.com username and password if set to true for the ability to download more files daily. IOf it can't it will default to simple API-KEY auth.
If having troubles while this setting is set to true try to turn it to false.


```
# The prefix of the subtitled movie and of the subtitle file downloaded.
subtitled_movie_prefix : SUB_
```
If the movie is called "myAwsomeMovie.mkv" then the subtitle downloded will be called "SUB_myAwsomeMovie.srt" and the final file containing both subtitle and video will be called "SUB_myAwsomeMovie.mkv".

```
# Should the program also integrate the subtitle directly into the movie?
softcode_subtitle : true
```
If this is set to true it creates a new file having both the video and the subtitle.
If this is set to false it just downloads the subtitle without creating the subtitled movie


```
# Should the program delete the subtitle after it's done?
delete-subtitle-file-after-task-done : true
```
If this is set to true the program will delete the downloaded .srt file.


```
# Should the program delete the old movie and replace it with the file containing both the movie and the subtitle?
replace-original-file-after-task-done : false
```
If it is set to true then the original "myAwsomeMovie.mkv" will be deleted and "SUB_myAwsomeMovie.mkv" will be renamed to "myAwsomeMovie.mkv".

______


# Edit dirProcessorSettings.yaml
WORK IN PROGRESS



Check the [qBittorent integration](https://github.com/Andrei7506238/SubInc/wiki/Integrate-with-qBittorent) page for more info. 