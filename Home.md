Profit Trailer Magic is a **powerful and free addon** for the cryptocurrency trading bot Profit Trailer.

# Quick Start (Windows)
1. Download "Windows Server Hosting (.exe)" here:

   https://www.microsoft.com/net/download/windows
2. Start the setup and follow the instructions
3. Download latest release (ZIP) of PT Magic:

   https://github.com/Legedric/ptmagic/releases
4. Unpack the ZIP file to a location you want to use for PT Magic
5. Copy all files located in "settings" to "PTMagic"
6. Open "settings.general.json" with a text editor and adjust the settings to your needs
7. Open "settings.analyzer.json" with a text editor and adjust the settings to your needs
8. Open "Monitor/appsettings.json" with a text editor and adjust the PTMagicBasePath to your PT Magic root
9. Run "Start PTMagic.cmd" and wait for it to complete its first run
10. Run "Start PTMagic Monitor.cmd" to start the monitoring service
11. Navigate to http://localhost:5000 to open the monitor

# Quick Start (Linux)
To run PTMagic on a Linux server you have to install .NET Core and a webserver. The steps and commands are slightly different for each Linux distribution, so you need to find the instructions that are right for your Linux flavour.

## Download and setup ASP.NET Core
Click this [link](https://www.microsoft.com/net/learn/get-started/linuxubuntu) to find istructions to download and setup .NET Core on your Linux distribution (exampe is Ubuntu Linux). You only need to execute the first 2 topics:

1. Add the dotnet product feed
2. Install .NET SDK

## Setup PTMagic monitor website
To access the PTMagic monitor website (running on port 5000) you need to install and configure the Apache webserver on your machine and setup a reverse proxy for port 80. An example walk through can be found [here](https://blog.todotnet.com/2017/07/publishing-and-running-your-asp-net-core-project-on-linux/).