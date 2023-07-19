Welcome to the pokebot-nds wiki!

## Setup
The lua script comes with a dashboard which is heavily recommended, but also entirely optional. You can either run the Electron project directly from the `dashboard-build` folder, or download `dashboard.tar.gz` as a standalone executable from [Releases](https://github.com/wyanido/pokebot-nds/releases/latest). Make sure the dashboard is running before you enable `pokebot-nds.lua` in the BizHawk's Lua Console. When downloading a newer version of the bot without a dedicated dashboard.tar.gz release, drag the files from `dashboard-build` into `resources>app` in the extracted dashboard folder to ensure compatibility with the other components.

The dashboard relies on net sockets which aren't enabled in BizHawk by default, so it's important that EmuHawk is executed with the arguments `--socket_ip=127.0.0.1 --socket_port=51055`. The two easiest ways to accomplish this are:

**Via the command prompt**
* Example command: `EmuHawk.exe --socket_ip=127.0.0.1 --socket_port=51055`

**Or creating a shortcut**
* Append the same arguments (`--socket_ip=127.0.0.1 --socket_port=51055`) to the end of the 'Target' field after the file path.

![](https://github.com/wyanido/pokebot-nds/blob/main/wiki/shortcut.png)
