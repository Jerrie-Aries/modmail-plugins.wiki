<div align="center">
  <a href="https://github.com/Jerrie-Aries/">
    <img src="https://img.shields.io/badge/Keep%20Alive-by%20Jerrie-black.svg?style=popout&logo=github&logoColor=white">
  </a>
<p align="center">
  <a href="#">
    <img src="https://img.shields.io/badge/dynamic/json?style=popout&color=blue&label=Version&prefix=v&query=%24.version&url=https%3A%2F%2Fraw.githubusercontent.com%2FJerrie-Aries%2Fmodmail-plugins%2Fmaster%2Fkeepalive%2Finfo.json" alt="Version: vX.X.X">
  </a>
  <a href="https://www.python.org/downloads/">
    <img src="https://img.shields.io/badge/Made%20With-Python%203.8%20|%203.9-blue.svg?style=popout&logo=Python&logoColor=yellow" alt="Made with Python 3.8 | 3.9">
  </a>
  <a href="https://github.com/ambv/black">
    <img src="https://img.shields.io/badge/Code%20Style-Black-black?style=popout">
  </a>
</p>
</div>


## Intro
Represents Keep Alive plugin, it keeps your bot up 24/7 (lies, there is still downtime) when hosting on Replit.
This plugin is just for those who host their Modmail bot on [Replit](https://replit.com/~).

No additional dependencies required to install this plugin.

## 1. Hosting on Replit
It is assumed that you already have a Replit account and know how to set and configure the Modmail bot on Replit. If you are, you can proceed to step **2. UptimeRobot** and **4. Install Keep Alive plugin**.

However just in case if you don't know how to set it up, read this [Hosting on Replit](https://github.com/Jerrie-Aries/modmail/wiki/Hosting-on-Replit) wiki to fork my Repl and set it up.

BUT **do not run** it just yet. You still need to set up an UptimeRobot account if you want this plugin to automatically set up the monitor.

Otherwise, if you want to use other service or you want to manually set up the monitor, you can skip to step **3. Run the bot**.


## 2. UptimeRobot
This plugin will use [UptimeRobot](https://uptimerobot.com/) service to make HTTP ping requests to the web server created by this plugin.
If you still do not have an UptimeRobot account, sign up a new one [here](https://uptimerobot.com/signUp).

Then follow these steps:
- Create API key from the UptimeRobot settings page. Click [here](https://uptimerobot.com/dashboard.php#mySettings) to go to the settings page.
- Scroll down until you find the `API Settings` section, then click the `Create the main API key` (see picture).
![create_api_key](https://user-images.githubusercontent.com/70805800/173190406-23bb9ff9-155c-4ca3-b606-1394784bdc50.jpg)
- Copy the API key and save it somewhere (e.g. Notepad or Text Editor).
- Go to your Modmail project page on Replit and add `UPTIMEROBOT_API_KEY` in the project secrets (environment config variables), and paste the API key you created earlier. Click `Save` (or `Add new secret`).


## 3. Run the bot
Run the bot (hit the `Run` button/symbol).

## 4. Install Keep Alive plugin
After your bot is up and running, install the Keep Alive plugin with the following command:
```
?plugin add Jerrie-Aries/modmail-plugins/keepalive
```

This plugin will automatically create a monitor on UptimeRobot website using the API key you provided earlier.
You can check the monitor list on the UptimeRobot's [Dashboard](https://uptimerobot.com/dashboard) page.


## Note
Do not edit the monitor created by this plugin as it always checks the monitor settings on startup.

If you want to manually customise the monitor or want to use other service to ping the web server, just remove the `UPTIMEROBOT_API_KEY` environment config variable from your `Secrets` on Replit, and the bot will no longer check the monitor.


## Reporting bugs and errors
If you encounter any bugs or errors, just open a new issue [here](https://github.com/Jerrie-Aries/modmail-plugins/issues/new) and report it.


## Source
- [UptimeRobot REST API](https://uptimerobot.com/api/)
- [Python HTTP server](https://docs.python.org/3.9/library/http.server.html)
