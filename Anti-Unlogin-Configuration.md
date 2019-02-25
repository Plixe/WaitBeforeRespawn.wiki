# Configure Anti-Unlogin

When player quit during the waiting time, the remaining time is saved in the waiting-saves.yml file. When player come back on your server, the countdown restart at the remaining time.

But, you can enable a feature witch reset remaining time when player quit. The countdown startover when player come back. To enable it, open the **_settings.yml_** file and in the **_anti-unlogin_** section set
> reset-on-quit: true
***
Then reload the plugin with : 
> /wbr reload