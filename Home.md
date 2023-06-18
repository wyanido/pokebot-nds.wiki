Welcome to the pokebot-nds wiki!

## Setup
The lua script comes with a dashboard which is heavily recommended, but also entirely optional. You can either run the Electron project directly from the `dashboard-build` folder, or download `dashboard.tar.gz` as a standalone executable from [Releases](https://github.com/wyanido/pokebot-nds/releases/latest). Make sure the dashboard is running before you enable `pokebot-nds.lua` in the BizHawk's Lua Console.

The dashboard relies on net sockets which aren't enabled in BizHawk by default, so it's important that EmuHawk is executed with the arguments `--socket_ip=127.0.0.1 --socket_port=51055`. You can do this either via a command line, or create a shortcut to EmuHawk.exe with the arguments added to the end of the 'target' field.

When downloading a newer version of the bot without a dedicated dashboard.tar.gz release, drag the files from `dashboard-build` into `resources>app` in the extracted dashboard folder to ensure compatibility with the other components.