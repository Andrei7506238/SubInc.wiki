This software can easily integrate with qBittorent as a tool which is run after any download is completed.


- Open qBittorent
- On the top menu bar select "tools"
- Click "options"
- On the left side select "Downloads" option list
- Scroll down until you see "Run external program on torrent completion". Turn on the checkbox.
- In the textbox below enter ```"complete\path\to\SubInc\install\folder\SubInc.exe" "%F" -qBC "%L"```, but replace ```complete\path\to\SubInc\install\folder``` with the path of the installation folder.
- Now click apply.

If you left the options to the default value it should look something like this:
![image](https://user-images.githubusercontent.com/52383534/192284662-ec32d2ce-0484-4ba6-8efb-f7c473337a4d.png)


You can uncheck the "show console window" option if it becomes annoying.

**Note:** The software will run only if the category of the torrent is one which can be found inside the config/dirProcessorSettings.yaml
You can change this be editing the dirProcessorSettings file.

More about editing config files [here](https://github.com/Andrei7506238/SubInc/wiki/Edit-config-files) 

