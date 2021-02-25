# How to install
1. Install the [.NET 5.0 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/5.0) if you don't have it already.
2. [Download the latest version](https://github.com/Razzmatazzz/ValheimServerWarden/releases/latest) of Valheim Server Warden (VSW).
3. Unzip the VSW app files wherever you want.
4. Run Valheim Server Warden.exe

# How to use
Valheim Server Warden simplifies the process of hosting a dedicated server on your Windows PC. Rather than editing batch files and keeping a console window open constantly, VSW provides a GUI to manage one or more server instances, minimizes to the system tray to get out of your way, and provides information about the status of the server.

When you first start the .exe, the app will attempt to location an existing installation of Valheim dedicated server. If it is unable to locate an installation, it will ask if you want to install the dedicated server. If VSW detects steam is installed, you'll have the option to install the dedicated server via Steam, SteamCMD, or just skip installation and set your dedicated server installation location manually. If you use the SteamCMD method, you'll be given the opportunity to either location an existing installation of SteamCMD or download and install it to a folder of your choosing.

Once you've installed the dedicated server (or opted to set the location manually), you'll be presented with the main window:
![](https://github.com/Razzmatazzz/ValheimServerWarden/blob/main/images/vsw-main-none.png)

Right-click the empty server list, and click "Add" to add your first server. A new server with some default values will be added. You can change those default values from this screen if you want. [Make sure you set up port forwarding with your router](https://portforward.com/valheim/)! With the server selected, there are some additional options enabled in the context menu:
![](https://github.com/Razzmatazzz/ValheimServerWarden/blob/main/images/vsw-main-one-context.png)

If you select "Start", the server will start with the settings you have provided. The context menu options also change accordingly:
![](https://github.com/Razzmatazzz/ValheimServerWarden/blob/main/images/vsw-main-running.png)

If you click "Details", a new server details window opens:
![](https://github.com/Razzmatazzz/ValheimServerWarden/blob/main/images/vsw-details.png)

This window allows you to edit all the server settings and provides additional information about the status of the server, including the names and steamids of all connected players. If you enable Autostart for a server, it will automatically start when the application is started. If you enable the logging option for a server, a log file containing all the regular server console window output will be created in the same folder as the VSW executable. You can view a server log by clicking the log button at the top of the details window or through the context menu of the main window. If you enable the "Restart every X hours" option, the server will automatically restart after that much time has passed unless any players are connected. If one or more players are connected, the server will automatically restart once the last player disconnects. 

The "Connect" button to the left of the view log button allows you to connect to the server if you're running the client and the server on the same computer. If you right-click the Connect button, you get the options to copy a Steam join link to the server that you can share with others or to check external connectivity for the server to verify that you've set up port forwarding correctly.

To the right of the Connect button, there's the Discord button (discussed below) and possibly a SteamCMD button. The SteamCMD button is only visible if you installed the dedicated server via SteamCMD and allows you to update the dedicated server via SteamCMD.

You can get SteamIDs for any connected players by right-clicking on the player and clicking the copy option.

The Discord Webhooks button allows you to [send messages to a Discord text channel](https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks) when certain events occur on the server. Clicking the button brings up this window:
![](https://github.com/Razzmatazzz/ValheimServerWarden/blob/main/images/vsw-discord-webhooks.png)

The top box is where you paste your webhook URL. You can customize the text of any message by editing in the boxes below. If the webhook URL is left blank, webhooks are disabled. If the message for a particular event is blank, no message will be sent for that event. Be sure to click "Save" when you're done to retain your changes.

Back at the main window, the settings tab contains the settings for VSW:
![](https://github.com/Razzmatazzz/ValheimServerWarden/blob/main/images/vsw-main-settings.png)

When you first launch it, VSW will try to determine the location of valheim_server.exe automatically, but you might have to set it manually. If VSW doesn't find the dedicated server but it does find Steam, it will ask if you want to ask Steam to install the dedicated server. You can disable checking for VSW app updates if you want to. You can also choose between the light and dark themes.

Finally, the Log tab of the main window just shows a running list of events related to the VSW app and any running servers:
![](https://github.com/Razzmatazzz/ValheimServerWarden/blob/main/images/vsw-main-log.png)

I've tried to squash as many bugs as I can prior to release, but there are probably still some lingering. It might be a good idea to also run [Valheim Save Shield](https://github.com/Razzmatazzz/ValheimSaveShield) to make sure you don't lose any data due to a save corruption.