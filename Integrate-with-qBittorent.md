This software can easily integrate with qBittorent as a tool which is run after any download is completed.


- Open qBittorent
- On the top menu bar select "tools"
- Click "options"
- On the left side select "Downloads" option list
- Scroll down until you see "Run external program on torrent completion". Turn on the checkbox.
- In the textbox below enter ```"complete\path\to\SubInc\install\folder\SubIncDirectoryProcessor.exe" %F %L```, and replace ```complete\path\to\SubInc\install\folder``` with the path of the installation folder.
- Now click apply.

If you left the options to the default value it should look something like this:
![image](https://user-images.githubusercontent.com/52383534/190911554-bc5dfd31-bd39-4eda-bcff-e235ad91bebe.png)

You can uncheck the "show console window" option if it becomes annoying.

**Note:** The software will run only if the category of the torrent is one which can be found inside the [config/validCategories.txt](https://github.com/Andrei7506238/SubInc/blob/master/config/validCategories.txt) file.  
Why? This behavior is set in place for making sure the torrent downloaded is a video file/movie/serial that needs translation. Because files such as .AVI or .MP4 can be found inside the install files of games it is possible for this software to break the downloaded files if the category isn't right.

This behaviour will be able to be changed in the future release.