# Installing the easy way

*Currently, only Windows and Ubuntu 18.04+ are supported for the new installer, due to lack of devices to compile on*

Grab the newest installer from [here](https://github.com/smartfrigde/smartcord/releases/download/1.6/SmartCord.exe).

If you're having errors (especially related to `InteropServices`), you may need to download [.NET Framework 4.7.1](https://www.microsoft.com/en-us/download/details.aspx?id=56116).

If you're on Linux or MacOS consider using [Cr3atable/LinuxED](https://github.com/Cr3atable/LinuxED) that is specifically made for Unix and replace the files with SmartCord ones.  
LinuxED is unaffiliated with SmartCord so please do not request support for this script in an issue and don't spam author repo with issues on SmartCord related stuff since it wasn't meant for it.

# Installing the hard way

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
