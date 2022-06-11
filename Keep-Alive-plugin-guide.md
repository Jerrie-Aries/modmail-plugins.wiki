This plugin is just for those who host their Modmail bot on [Replit](https://replit.com/~).
No additional dependencies required to install this plugin.

### Hosting on Replit
It is assumed that you already have a Replit account and know how to set and configure the Modmail bot on [Replit](https://replit.com/~l).
However just in case if you don't know how and want to save the trouble, you can just fork my [Modmail Repl](https://replit.com/@JerrieAries/Modmail) as it's already pre-configured.
- Click the `Fork` button.
- Set the environment config variables in the `Secret` tab (TOKEN, CONNECTION_URI, LOG_URL, etc).
- Run this command on the console to install dependencies:
```
pipenv install
```
Now all dependencies are installed and you are done setting up your Modmail on Replit.

BUT **do not run** just it yet. You still need to set up an UptimeRobot account.


### UptimeRobot
This plugin will use UptimeRobot service to make HTTP ping requests to the webserver created by this plugin.
If you still do not have an UptimeRobot account, create a new one on [UptimeRobot](https://uptimerobot.com/) website.

Then follow these steps:
- Create API key from the UptimeRobot settings page. Click [here](https://uptimerobot.com/dashboard.php#mySettings) to go to the settings page.
- Scroll down until you find the `API Settings` section, then click the `Create the main API key`.
- Copy the API key and save it somewhere (Notepad or Text Editor for example).
- Go to your Modmail project page on Replit and add `UPTIMEROBOT_API_KEY` in the project secrets (environment config variables), and paste the API key you created earlier. Click `Save` (or `Add new secret`).


### Run the bot and install the plugin
Copy this command:
```
pipenv run python3 bot.py
```
and paste in `main.sh` file.

And you're done. Just run the bot (hit the `Run` button/symbol), and install this plugin.
```
?plugin add Jerrie-Aries/modmail-plugins/keep_alive
```

This plugin will automatically create a monitor on UptimeRobot website using the API key you provided earlier.
You can check the monitor list on the [UptimeRobot Dashboard](https://uptimerobot.com/dashboard) page.


### Note
Do not edit the monitor created by this plugin as it always checks the monitor on startup.
If you want to customise the monitor, just remove the API key from your `Secrets` on `Replit`, and it will no longer check the monitor.

If you encounter any bugs, just open a new issue [here](https://github.com/Jerrie-Aries/modmail-plugins/issues/new).


### Source
- [UptimeRobot REST API](https://uptimerobot.com/api/)
- [Python HTTP server](https://docs.python.org/3.9/library/http.server.html)