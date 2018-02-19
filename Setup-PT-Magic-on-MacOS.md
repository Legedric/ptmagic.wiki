**Important: Please do not install PTMagic if you are already running Profit Trailer Feeder. Both tools write to your bot .PROPERTIES files and there may be side effects.**

**Note:** As we are no Mac experts we are not able to support you with MacOS specific issues.

## Quick Start
To run PTMagic on a Mac you have to install .NET Core and a webserver. 

### Download and setup ASP.NET Core
Click this [link](https://www.microsoft.com/net/learn/get-started/macos) to find instructions to download and setup .NET Core on your Mac. You only need to execute the first 1 step.

### Configure PT Magic
After installing .NET Core proceed with step 4 of the [windows guide](https://github.com/Legedric/ptmagic/wiki/Setup-PT-Magic-on-Windows) to configure your installation. After that go to the **PT Magic** folder in a terminal window and start with the command

> dotnet run PTMagic.dll

and the monitor application with

> dotnet run Monitor/Monitor.dll


If something is not working as expected please have a look at our [Post Install Checklist](https://github.com/Legedric/ptmagic/wiki/Post-Install-Checklist) and [FAQ](https://github.com/Legedric/ptmagic/wiki/FAQ-and-Tips).