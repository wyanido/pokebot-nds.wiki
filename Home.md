## Getting Started
### Installing the dashboard
Download [the latest version](https://github.com/wyanido/pokebot-nds/releases/latest) and extract the folder anywhere you like. The .7z file contains a packaged dashboard executable for Windows that has no dependencies, but for other platforms (or if you prefer), you can install [node.js](https://nodejs.org/en/download) and run the bot directly from the source code.

### Enabling BizHawk sockets
The dashboard relies on net sockets to communicate with BizHawk, which aren't enabled in the emulator by default. Execute BizHawk with the arguments `--socket_ip=127.0.0.1 --socket_port=51055` to enable it. The two easiest ways to do this are:

**Via the command prompt**
* e.g. `EmuHawk.exe --socket_ip=127.0.0.1 --socket_port=51055`
* or if you're using powershell `.\EmuHawk.exe --socket_ip=127.0.0.1 --socket_port=51055`

**Or creating a shortcut**
* Append the same arguments (`--socket_ip=127.0.0.1 --socket_port=51055`) to the end of the 'Target' field after the file path.

![](https://github.com/wyanido/pokebot-nds/blob/main/wiki/shortcut.png)

### Running the tool
Start the dashboard by executing `pokebot-nds.exe` from the dashboard folder. **This must be running before you open BizHawk and enable `pokebot-nds.lua` in BizHawk's Lua Console.**