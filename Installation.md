# Installing the easy way

If you want to install SmartCord you should use [GooseUpdate](https://updates.goosemod.com/#install). It's a installer made by Ducko GooseMod Developer which allows you to install SmartCord alongside GooseMod!  

## Manual (GooseUpdate)
1. Find your Discord user data directory:<br>`<channel>` refers to the Discord version channel (Stable, Canary, PTB, Development) you want to mod. Stable has no suffix.
    - For Linux: `~/.config/discord<channel>/`
    - For Windows: `%appdata%\discord<channel>\`
    - For Mac: `~/Library/Application Support/discord<channel>/`
2. There should be a `settings.json`, add the following lines after the first line of the contents (below the `{`):
```json
  "UPDATE_ENDPOINT": "https://updates.goosemod.com/smartcord",
  "NEW_UPDATE_ENDPOINT": "https://updates.goosemod.com/smartcord/",
```
3. Restart Discord by quitting via the system tray icon, then opening it again.

SmartCord should now be installed! If you have any issues you can get help in the help channel of the Discord.

### Troubleshooting

1. Make sure your `settings.json` is formatted correctly, here is an example of what the full contents of a file should look like:
```json
{
  "UPDATE_ENDPOINT": "https://updates.goosemod.com/smartcord",
  "NEW_UPDATE_ENDPOINT": "https://updates.goosemod.com/smartcord/",
  "BACKGROUND_COLOR": "#202225",
  "IS_MAXIMIZED": false,
  "IS_MINIMIZED": false,
  "WINDOW_BOUNDS": {
    "x": 2,
    "y": 22,
    "width": 1596,
    "height": 876
  }
}
```
2. Make sure your update endpoints are correct, common mistakes:
 - `UPDATE_ENDPOINT` should **not** end with a `/`
 - `NEW_UPDATE_ENDPOINT` **should** end with a `/`

# Manual Installation (alternative)

#### Recommended for people that have trouble with the installers or really like wasting time.

1. Download/clone this repo to wherever you want your SmartCord files to reside.

2. Find your appdata folder:
- For PC: `%appdata%/discord`
- For Mac: `~/Library/Application Support`
- For Linux: `$XDG_CONFIG_HOME/discord` or `~/.config/discord/`
 - *Replace `discord` with `discordcanary` etc. as needed.*

 3. In the appdata folder, find `/x.x.xxx/modules/discord_desktop_core/index.js`, where `x.x.xxx` is your current version of the Discord client, and open it.

 4. At the top, add these lines:
 ```js
 process.env.injDir = '<path>';
 require(`${process.env.injDir}/injection.js`);
 ```
 where `<path>` is the location of the ED folder.
 
 Make sure to escape paths, for example `C:\Users\<Username>\Documents\SmartCord\SmartCord` should be `C:\\Users\\<Username>\\Documents\\SmartCord\\SmartCord`

5. Create `config.json` in your SC folder and set its contents to `{}`.

6. Restart your Discord client and installation should be complete.

# Old Installers
Here are the links to old installers (probably broken) that were based on ED ones:  
[LinuxSC](https://github.com/smartfrigde/LinuxSC)  
[Windows](https://github.com/smartfrigde/smartcord/releases/download/1.7/installer.exe)  