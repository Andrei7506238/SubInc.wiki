## Downloading the release archive:
Download the [installer](https://github.com/Andrei7506238/SubInc/releases/latest) for Windows from GitHub.

## Create an account at OpenSubtitles.com:
Do not skip over this step (as you will need the username, password and API KEY pretty soon). Create an account at the [OpenSubtitles.com](https://www.opensubtitles.com/en) website and login.  
Create a **NEW CONSUMER** at [this page](https://www.opensubtitles.com/en/consumers). Pick a name and a description - can be anything. Checking **under development** option will give you the possibility to download more subtitles daily. Now click **SAVE** and copy the API KEY somewhere secure (try not to post it anywhere public as I do here)

![](https://i.imgur.com/KYchjSW.png)


## Execute the downloaded installer
Open the installer,. If you have ```Visual C++ Redist```, ```Python``` and ```requests python package``` you can uncheck them.

### VERY IMPORTANT : check **ADD PYTHON [...] TO PATH** when installing Python.
Forgot this step? See how to add it after the installation [here](https://www.educative.io/answers/how-to-add-python-to-path-variable-in-windows).
After that open command prompt (Win + R and then insert ```cmd``` into the dialog box, press OK). Insert the command ```py -m pip install requests``` into the terminal and press enter to install the request module if it didn't install (forgot to check or failed to install python) 


![](https://i.imgur.com/xWbDIQi.png)


## Set the auth and config files:
In the installation folder you have a subfolder named ```config``` with three files within: ```auth.json``` , ```settings.json``` and ```validCategories.txt```.

#### 1. Edit ```auth.json```:
Open the file in notepad or any other text editing software. It should look something like this:
```
{
	"username": "paste_your_username_here",
	"password": "paste_your_password_here",
	"api-key": "paste_your_api_key_here"
}
```

Now, having the list of opensubtitles.com credentials from the first step, replace: 
- ```paste_your_username_here``` with your opensubtitles.com username
- ```paste_your_password_here``` with your opensubtitles.com password
- ```paste_your_api_key_here``` with your API KEY.
**Warning** : Do not change anything outside these three double quote blocks otherwise the app will (probably) not work
Save the file.

#### 2. Edit settings.json:
Open ```settings.json``` with notepad or any other editor.
Replace ```your_language_codes_here``` with the language code of your prefered subtitle language. Not sure what is the code for your language? You can check it [here](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) - see second column.
Example: for English replace the placeholder text with "en", for Romanian replace it with "ro". You can separate the languages with comma. For example "ro,en" will match both RO and EN subtitles.
You can find more info regarding these settings files in the dedicated wiki page for config (link in the next section).

## Done
You can now use this program. Not sure how? Check [this tutorial](https://github.com/Andrei7506238/SubInc/wiki/Use-SubInc-on-Windows).  
Want more info about the config options? Check out [this page]().