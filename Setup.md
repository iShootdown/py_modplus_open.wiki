## Preparing the repo in machine

### No GUI (CLI)

Install the latest Python 3.12 onto your machine (DO NOT INSTALL PYTHON 3.13)
* Use your Package Manager (apt/brew etc.) or [build from source](https://linuxize.com/post/how-to-install-python-3-9-on-ubuntu-20-04/#installing-python-39-on-ubuntu-from-source) and change Python version to latest 3.12.X

Upgrade pip, setuptools and wheel and install certifi
* `pip3.12 install --upgrade pip setuptools wheel certifi`

Install git or [GitHub CLI](https://cli.github.com/) using your package manager (macOS brew supported)

Clone this repository into your machine at your desired path
* [git] `git clone https://github.com/iShootdown/py_modplus_open.git`
* [gh] `gh repo clone iShootdown/py_modplus_open`

### GUI

Install the latest Python 3.12 onto your machine (DO NOT INSTALL PYTHON 3.13)
* https://www.python.org/downloads/

Upgrade pip, setuptools and wheel and install certifi in CMD
* Ensure pip correct version, run `pip3 -V` and ensure it shows version `Python 3.12.X`
* `pip3 install --upgrade pip setuptools wheel certifi`

Direct Method
* On [homepage](https://github.com/iShootdown/py_modplus_open), click Download to ZIP
* Extract ZIP at desired path

GUI Method
* Install [GitHub Desktop](https://desktop.github.com/download/)
* Search for `iShootdown/py_modplus_open`
* Clone to desired filepath

## Set Discord bot token

In the folder `py_modplus_open`, open secrets/bot_token.json in editor

Go to https://discord.com/developers/applications

You can use either a new or existing Discord bot.

Use an existing Discord bot
* Click on your existing bot on the bots page

Use a new Discord bot
* Click on `New Application` and name the bot

* Go to `Installation`
  * Disable `User Install` checkbox
* Go to `OAuth2`
  * Disable `Public Client`
  * Under `Client Secret`, click `Reset Secret`
  * Copy secret token to bot_token.json under `discord_token: ""` between the `""`

Your `secrets/bot_token.json` should look like this
```
{
   "discord_token": "(your secret token)"
}
```

## Create Virutal Environment

The bot uses a seperate virtualenv to keep its packages seperate from global installation

On your terminal/command prompt, navigate to `py_modplus_open` folder on your machine

Run the following commands
* `pip3 install virtualenv`
* `python3 -m venv modvenv` (MUST BE NAMED modvenv)

To test if your installation worked, run `source modvenv/bin/activate`

You should see the below in your terminal
```
(modvenv) user:~/py_modplus_open$
```

Continue onto [Usage](https://github.com/iShootdown/py_modplus_open/wiki/Usage)