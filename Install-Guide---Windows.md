## Downloading the release archive:
Download the [installer](https://github.com/Andrei7506238/SubInc/releases/latest) for Windows from GitHub.
Note: The app is avaliable only for Windows x64, versions 7, 8.X, 8, 10, 11 right now.

## Create an account at OpenSubtitles.com:
Do not skip over this step (as you will need the username, password and API KEY pretty soon). Create an account at the [OpenSubtitles.com](https://www.opensubtitles.com/en) website and login.    

Create a **NEW CONSUMER** at [this page](https://www.opensubtitles.com/en/consumers). Pick a name and a description - can be anything. Checking **under development** option will give you the possibility to download more subtitles daily. Now click **SAVE** and copy the API KEY somewhere secure (try not to post it anywhere public as I do here)

![](https://i.imgur.com/KYchjSW.png)


## Run the downloaded installer
Open the installer, sign the license. If you already have Microsoft Visual C++ Redist (which you probably have) you can uncheck it from the optional additional options. Let "IMPORTANT: Open the settings file for editing" checked. Click next, next, next until the setup is complete.


## Set the auth and config files:
If you unchecked ```IMPORTANT: Open the settings file for editing``` or for any other reason the settings files didn't open you can find them in the install folder. By default it is "C:\Program Files\SubInc". In the installation folder you have a subfolder named ```config``` with three files within: ```auth.yaml``` , ```settings.yamp``` and ```dirProcessorSettings.yaml```.

#### 1. Edit ```auth.json```:
The part that insterests us should look something like this:
```
{
# REPLACE paste_your_username_here with your opensubtitles.com username
username: paste_your_username_here

# REPLACE paste_your_password_here with your opensubtitles.com password
password: paste_your_password_here

# REPLACE paste_your_api_key_here with your opensubtitles.com API key
api-key: paste_your_api_key_here
}
```

Now, having the list of opensubtitles.com credentials from the first step, replace: 
- ```paste_your_username_here``` with your opensubtitles.com username
- ```paste_your_password_here``` with your opensubtitles.com password
- ```paste_your_api_key_here``` with your API KEY.
**Warning** : Do not change the format or the structure of this file otherwise the app will (probably) not work
Save the file.

#### 2. Edit settings.json:
The most imporant thing in this file is this:
```
# The language/languages code of the subtitle you want to download.
languages : en
```

Replace ```en``` with the language code of your prefered subtitle language. Not sure what is the code for your language? You can check it [here](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) - see second column.
Example: for English replace the placeholder text with "en", for Romanian replace it with "ro". You can separate the languages with comma. For example ```ro,en``` will match both RO and EN subtitles.
Note: Only one subtitle will be downloaded, which can be in any of the languages specified.
You can find more info regarding these settings files in the dedicated wiki page for config (link below)

## Done
You can now use this program. Not sure how? Check [this tutorial](https://github.com/Andrei7506238/SubInc/wiki/Use-SubInc-on-Windows).  
Want more info about the config options? Check out [this page](https://github.com/Andrei7506238/SubInc/wiki/Edit-config-files).