## A list of error messages and possible fixes

<details><summary>Failed to download ED files</summary>
<p>

Try disabling your anti-virus and make sure you're using the installer from either GitHub or the [EnhancedDiscord website](https://enhanceddiscord.com/).

</p>
</details>

![](https://i.imgur.com/xD1vdkg.png)

<details><summary>Unhandled Exception (InteropServices)</summary>
<p>

You probably need to update your .NET installation, which you can do [.NET Framework 4.7.1](https://dotnet.microsoft.com/download/dotnet-framework-runtime).  
If it's already up to date, make sure you don't have any Windows updates pending.

</p>
</details>

![](https://cdn.discordapp.com/attachments/415250321535795200/534069874553782272/unknown.png)

<details><summary>Fatal JavaScript Error / Could not find injection file</summary>
<p>

**Do not run the installer from your Chrome downloads bar/page.**  
This will run it in your `system32` directory, causing a mess of permissions and one of these 2 issues!  

Although `Fatal JavaScript Error` isn't always caused by improper permissions/directory, opening it directly from Chrome will almost certainly result in issues.
If you're running the installer as admin, try running it with normal permissions instead.
To solve `Fatal JavaScript Error` (as Discord will no longer run), follow the [advanced installation guide](./Installation#installing-the-hard-way) to fix any issues that the installer had (i.e. set the path to `system32` or another location that doesn't have an `EnhancedDiscord` folder).

</p>
</details>

![](https://cdn.discordapp.com/attachments/415261217561509888/562138094959329280/jserr.png)
![](https://cdn.discordapp.com/attachments/415261217561509888/562138158641315871/injectionfile.png)
