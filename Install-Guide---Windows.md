## Downloading the release archive:
Download the [release](https://github.com/Andrei7506238/SubInc/releases/latest) for Windows from GitHub. Unarchive it and place the ```SubInc``` folder somewhere it won't bother you (aka you probably don't want to leave it on the desktop). The location ```C:\Program Files (x86)``` might be a good option.


## Create an account at OpenSubtitles.com:
Do not skip over this step (as you will need the username, password and API KEY pretty soon). Create an account at the [OpenSubtitles.com](https://www.opensubtitles.com/en) website and login.  
Create a **NEW CONSUMER** at [this page](https://www.opensubtitles.com/en/consumers). Pick a name and a description - can be anything. Checking **under development** option will give you the possibility to download more subtitles daily. Now click **SAVE** and copy the API KEY somewhere secure (try not to post it anywhere public as I do here)

![](https://i.imgur.com/KYchjSW.png)


## Install Visual Studio Redistributable:
If this isn't a brand new installation of Windows **you probably have it already** and don't need to install it again.  
Anyway, if you get weird annoying errors (like ```VCRUNTIME140.dll Is Missing```) you can download it from [here](https://docs.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170) : select x86 (for 32 bit OS) or x64 (for 64 bit OS), download the installer, next, next, next, finish.


## Install Python:
You need Python3 to run the script. I know for sure version ```3.10.6``` but anything newer than version ```3.7``` will probably work fine. Download the last version from [here](https://www.python.org/downloads/).  
Open the installer, check **ADD PYTHON [...] TO PATH** and select **Install now**, wait a little while until it does it's thing, at the end you can select **Disable path length limit** but it shouldn't matter too much for this app really.

![](https://i.imgur.com/xWbDIQi.png)


## Install ```requests``` Python Module:
**After** you install Python you will need to install this library.
You have two options:
1. Double click the conveniently placed ```easy_install_requests.bat``` from the downloaded folder.
2. Open Command Prompt (Press Win + R at the same time. A small window will appear. Type ```cmd``` and press enter). Enter the command ```py -m pip install requests``` and press again the enter key.

**Note for geeks**: At this step you can create a virtual environment and install ```requests``` there. This would be the recomended option but I won't do that here. 


## Set the config files:
In the downloaded folder you have a subfolder named ```config``` with three files: ```auth.json```, ```settings.json``` and ```validCategories.txt```. For now we will look only at the first two. See qBittorent integration page for more information. 

#### 1. Edit auth.json:
Open ```auth.json``` with notepad or any other editor (right click >> open with >> select another app >> notepad).
Replace: 
- ```paste_your_username_here``` with your opensubtitles.com username
- ```paste_your_password_here``` with your opensubtitles.com password
- ```paste_your_api_key_here``` with your API KEY got at the first step (I told you these things will come in handy).
**Warning** : Do not change anything outside these three double quote blocks otherwise the app will not work

#### 2. Edit settings.json:
Open ```settings.json``` with notepad or any other editor.
Replace ```your_language_codes_here``` with the language code of your prefered subtitle language. Not sure what is the code for your language? You can check it [here](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) - see second column.
Example: for English replace the placeholder text with "en", for Romanian replace it with "ro". You can separate the languages with comma. For example "ro,en" will match both RO and EN subtitles.
You can find more info on the ```settings.json``` in the dedicated wiki page for config, and I would recomend to check it out!

## Done
You can now use this program. Not sure how? Check [this tutorial]().  
Want more info about the config options? Check out [this page]().