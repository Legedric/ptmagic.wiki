1. **Download** "Windows Server Hosting (.exe)" here:

   https://www.microsoft.com/net/download/windows  

   ![](https://i.imgur.com/U7veyil.png)

2. **Start the setup** and follow the instructions  

3. **Download** latest release (ZIP) of PT Magic:

   https://github.com/Legedric/ptmagic/releases  

4. **Unpack** the ZIP file to a location you want to use for PT Magic  

5. **Copy** all files and the folder "Monitor" located in "_default settings" to "PTMagic"  

6. **Open** "settings.general.json" with a text editor and adjust the settings to your needs  

   _Hint:_ Double check the setting for "**ProfitTrailerPath**" and "**Exchange**" as if they are not correct, you will run into issues.

   **Example:**  
   ![](http://profit-trailer-magic.com/wiki/Setup/PTMSettings.general.PNG)

7. **Open** "settings.analyzer.json" with a text editor and adjust the settings to your needs  

8. **Open** "Monitor/appsettings.json" with a text editor and adjust the PTMagicBasePath to your PT Magic root  

   **Example:**  
   ![](http://profit-trailer-magic.com/wiki/Setup/PTMapplication.settings.PNG)

9. **Run** "Start PTMagic.cmd" and wait for it to complete its first run  
   **_Important:_** When you start PT Magic for the very first time it may take **up to 15 minutes** for it to grab all the necessary data from your exchange. After this first run it will only take a couple of seconds for each run to complete.

10. **Run** "Start PTMagic Monitor.cmd" to start the monitoring service  

11. **Navigate** to http://localhost:5000 to open the monitor  
