<div align="center">
  <a href="https://github.com/Jerrie-Aries/">
    <img src="https://img.shields.io/badge/Logviewer%20Plugin-by%20Jerrie-black.svg?style=popout&logo=github&logoColor=white">
  </a>
<p align="center">
  <a href="#">
    <img src="https://img.shields.io/badge/dynamic/json?style=popout&color=blue&label=Version&prefix=v&query=%24.version&url=https%3A%2F%2Fraw.githubusercontent.com%2FJerrie-Aries%2Fmodmail-plugins%2Fdevelopment%2Flogviewer%2Finfo.json" alt="Version: vX.X.X">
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
Represents Log Viewer plugin, with this plugin you no longer need to host your logviewer separately.

This plugin is a modified version of kyb3r's [logviewer](https://github.com/kyb3r/logviewer). Any credits
must go to original developers.

## Compatibility
A few things to check before you install this plugin:
- Only works on the `development` branch of the bot (i.e. `v4.0` and higher).
- Cannot be used with the [keepalive](https://github.com/Jerrie-Aries/modmail-plugins/tree/master/keepalive) plugin or any other
form of `keepalive` that is used to receive HTTP request to ping your bot (if you are hosting on `Replit`). In fact this plugin itself is a `keepalive`, you can make a HEAD
request (ping) to the web server it creates.
- Your host must be able to run the web server and able to receive incoming HTTP requests.
- **Heroku** currently is not compatible.

(*Tested on Replit and Railway*)

## How to install
Use command:
```
?plugin install Jerrie-Aries/modmail-plugins/logviewer@development
```

By default this plugin would start the web server on startup.

However if you want to change that behavior,
you can add and set the environment config variable `LOGVIEWER_AUTOSTART` to `False`. Then it can manually be started
with `?logviewer start` command.

**Note**:
On the first run, you need to open the logviewer web page and copy the link and paste it in `LOG_URL` in your bot's config variable and restart your bot.

## Dependencies:
- `Jinja2` - This library is used to render the templates for `html`.


## Reporting bugs and errors
If you encounter any bugs or errors, just open a new issue [here](https://github.com/Jerrie-Aries/modmail-plugins/issues/new) and report it.


## Source
- [aiohttp](https://docs.aiohttp.org/en/v3.8.1)
- [Jinja2](https://jinja.palletsprojects.com/en/3.1.x)
