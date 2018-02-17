This checklist will help you to verify your installation and to find a solution for common setup issues. Please double check every topic on this list.

### Profit Trailer path is correct
Make sure the path in your **settings.general.json** points to the folder where **Profit Trailer** is installed ([Details](https://github.com/Legedric/ptmagic/wiki/settings.general)).

![](https://i.imgur.com/Mu4pvi4.png)

For the monitor to work you need to set this path in the **appsettings.json** in the **monitor** folder, too.

![](https://i.imgur.com/0HTPOMA.png)

### Exchange is correct
Make sure you set the right exchange in your **settings.general.json** ([Details](https://github.com/Legedric/ptmagic/wiki/settings.general)).

![](https://i.imgur.com/k8Ez4IT.png)

### PT Magic service is running
After starting PTMagic you should see a window with outputs similar to this:

![](https://i.imgur.com/ncJGBwV.png)

Note that at the first start PTMagic has to collect tons of data from the exchanges to build the market trends. This takes a few minutes, so the output above is what you see AFTER the initial start is completed. If you start the monitor before this it will not find the "_data/LastRuntimeSummary.json" file and you will get an error message.

**Important:** Leave this window open!

### PT Magic monitor webserver is running
After starting PTMagic monitor you should see a window with outputs similar to this:

![](https://i.imgur.com/FtG1kC0.png)

This indicates that the webserver is running at port 5000 now. If you changed the port in your **settings.general.json** then you will see another port number in the message. You should now be able to open a browser **on the same machine** and browse to "http://localhost:5000"

**Important:** Leave this window open!

### Start Balance is set
Make sure you set a start balance in your **settings.general.json** ([Details](https://github.com/Legedric/ptmagic/wiki/settings.general)).

![](https://i.imgur.com/eLyjtnE.png)

**PT Magic** uses this value to add the sales from the **Profit Trailer** sales log and calculate your current balance. That's because **PT Magic** has no access to your exchange like **Profit Trailer** does using your API keys.