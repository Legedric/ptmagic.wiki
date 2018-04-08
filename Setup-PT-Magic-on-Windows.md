**Important: Please do not install PTMagic if you are already running Profit Trailer Feeder. Both tools write to your bot .PROPERTIES files and there may be side effects.**

1. **Backup** your Profit Trailer directory  
   _Info:_ This is just a safety step in case anything goes wrong you do not loose any data.

2. **Download** ".NET Core Runtime 2.0.5" **and** "ASP.NET Core Runtime 2.0.5" here:

   https://www.microsoft.com/net/download/Windows/run  

   ![](https://i.imgur.com/RDrJhMB.png)

3. **Start BOTH setups** and follow the instructions   

4. **Download** latest release (ZIP) of PT Magic:

   https://github.com/Legedric/ptmagic/releases  

5. **Unpack** the ZIP file to a location you want to use for PT Magic  

6. **Copy** all files and the folder "Monitor" located in "_default settings (YOUT PT VERSION)/_default settings (YOUR TRADING CURRENCY)" to "PTMagic"  
_Hint:_ Only copy the files that are meant for your trading currency! Not both folders!

7. **Copy** your PAIRS.PROPERTIES, DCA.PROPERTIES and INDICATORS.PROPERTIES from your Profit Trailer "trading" directory to "_presets/Default/" in "PTMagic"  
   _Hint:_ This will take your personal Profit Trailer settings as default settings for PT Magic.

8. **Open** Your "application.properties" file of Profit Trailer and change the variable **trading.logHistory** to something high like _9999_.  
   _Hint:_ This will make sure that Profit Trailer keeps your sales log entries for nearly forever and you keep your sales statistics.

9. **Open** "settings.general.json" with a text editor and adjust the settings to your needs  
   _Hint:_ Double check the setting for "**ProfitTrailerPath**" and "**Exchange**" as if they are not correct, you will run into issues.

   **Example:**  
   ![](http://profit-trailer-magic.com/wiki/Setup/PTMSettings.general.PNG)

    **Important:** Please check that you used _**DOUBLE**_ backslashes in the Path, not SINGLE backslashes. Otherwise you get the follwing error:

    `FATAL - Error loading configuration! System.FormatException Could not parse the JSON file`

10. **Open** "settings.analyzer.json" with a text editor and adjust the settings to your needs  

11. **Open** "Monitor/appsettings.json" with a text editor and adjust the PTMagicBasePath to your PT Magic root directory.  
   _Hint:_ This is necessary for the monitor to get the data from the PT Magic bot.

    **Important:** Please check that you used _**DOUBLE**_ backslashes in the Path, not SINGLE backslashes. Otherwise you get the follwing error:

    `FATAL - Error loading configuration! System.FormatException Could not parse the JSON file`

   **Example:**  
   ![](http://profit-trailer-magic.com/wiki/Setup/PTMapplication.settings.PNG)

12. **Run** "Start PTMagic.cmd" and wait for it to complete its first run  
   **_Important:_** When you start PT Magic for the very first time it may take **up to 15 minutes** for it to grab all the necessary data from your exchange. After this first run it will only take a couple of seconds for each run to complete.

13. **Run** "Start PTMagic Monitor.cmd" to start the monitoring service  
   **_Important:_** After you start the Monitor service, keep the window open. This is basically the web server that provides the monitoring service. You may minimize it of course, but do not close it or you will no longer able to access the monitor.

    ![](https://i.imgur.com/E0o5GEK.png)

14. **Navigate** to http://localhost:5000 **on the same machine/server** to open the monitor  
   _Hint:_ Change the 5000 to the port you specified in your "settings.general.json" file. 5000 is the default port for the PT Magic monitor.

15. If something is not working as expected please have a look at our [Post Install Checklist](https://github.com/Legedric/ptmagic/wiki/Post-Install-Checklist) and [FAQ](https://github.com/Legedric/ptmagic/wiki/FAQ-and-Tips).