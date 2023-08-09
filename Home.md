## Getting Started
### Installing the dashboard
Once you have a copy of the main project, download the `dashboard-template.tar.gz` template from [here](https://github.com/wyanido/pokebot-nds/releases/tag/dashboard) and combine the extracted dashboard folder with the dashboard folder within the main project. The contents of the template are not included within the main project due to its huge file size. You will only need to download it once.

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