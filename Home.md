## Getting Started
### Installing the dashboard
Download [dashboard-template.tar.gz](https://github.com/wyanido/pokebot-nds/releases/tag/dashboard) and merge the extracted folder with the 'dashboard' folder within the main project. The template only contains the files necessary to run it as an application. Its contents aren't included within the main project due to its huge file size. You will only need to download it once.

Once merged, you will be left with a single dashboard folder that looks like this inside.

![](https://github.com/wyanido/pokebot-nds/blob/main/wiki/dashboard-contents.png)

### Enabling BizHawk sockets
The dashboard relies on net sockets to communicate with BizHawk, which aren't enabled in the emulator by default. Execute BizHawk with the arguments `--socket_ip=127.0.0.1 --socket_port=51055` to enable it. The two easiest ways to do this are:

**Via the command prompt**
* e.g. `EmuHawk.exe --socket_ip=127.0.0.1 --socket_port=51055`
* or if you're using powershell `.\EmuHawk.exe --socket_ip=127.0.0.1 --socket_port=51055`

**Or creating a shortcut**
* Append the same arguments (`--socket_ip=127.0.0.1 --socket_port=51055`) to the end of the 'Target' field after the file path.

![](https://github.com/wyanido/pokebot-nds/blob/main/wiki/shortcut.png)

### Running the tool
Start the dashboard by executing `pokebot-nds.exe` from the dashboard folder. This must be running before you enable `pokebot-nds.lua` in BizHawk's Lua Console, otherwise the emulator will fail to start with the error:

`System.Net.Sockets.SocketException (0x80004005): No connection could be made because the target machine actively refused it`.