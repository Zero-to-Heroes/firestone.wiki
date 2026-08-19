This has moved to https://www.firestoneapp.com/faq

## 对于中国大陆用户 - For users from mainland China

* 我听说如果你同时安装了“中国大陆”客户端和“世界其他地区”客户端，Firestone 只能在其中一个客户端上运行。
    * 看来你可以在登录后转到“收藏”屏幕来解决这个问题

* I've been told that if you have both the "mainland China" client and the "rest of the world" client installed, Firestone will only work on one of them.
    * It looks like you can fix this by going to the "Collection" screen once you're logged in

## General checklist

* Make sure Overwolf is running **before** you launch Hearthstone
* (Especially after a new patch) Close HS, close Firestone, restart Firestone, restart HS. This will force the app update (updating while the game is running does not always work well)
* Check if you can launch Firestone on the desktop (meaning when HS is not running). If nothing happens:
    * Please check the other sections below (most notably the ones at the bottom of this page about connectivity issues)
    * If nothing helps, please create a log zip and send it to me manually (on Discord for instance). See https://support.overwolf.com/en/support/solutions/articles/9000176827-how-to-get-your-overwolf-logs
* Check (while HS is running) whether you have a `Decks.log` file in your <Hearthstone install folder>/Logs/Hearthstone_XXX directory. If not, reboot HS
* Try disabling your antivirus / firewall, and restart Firestone
* If Firestone is flashing / blinking, it could be an issue with a new Lenovo app called LegionZone. Try deactivating it to see if it solve the issue.
* Check that your in-game clock indicates the correct time. This can happen if your system time is not configured properly, typically the "Adjust for daylight saving time automatically" option is deactivated

## App isn't showing

* Make sure Overwolf is running **before** you launch Hearthstone
* Check that the Overwolf overlay is enabled: https://support.overwolf.com/support/solutions/articles/9000178795-overwolf-game-settings
* Run Firestone as admin (you'll have to close Overwolf and reopen it afterwards). See below for more details
* Check if you can access https://static.firestoneapp.com/data/i18n/enUS.json from **Chrome**. If not, this means that there is an issue with your router / ISP / VPN that blocks access to AWS. Parental control is also known cause for this issue. 
    * **IMPORTANT**: this seems to be a more a more prevalent cause of issue recently, so please check your parental control settings (also with your ISP), and whitelist https://static.zerotoheroes.com and https://static.firestoneapp.com   
    * Also see the "connectivity issues" section at the bottom of this page
* It has been found out that DirectX 12 can interfere with the overlay rendering. Try to disable it to see if it improves the situation (TODO: detailed instructions needed)
* If everything fails, and if your game is installed under C:\Program Files or C:\Program Files (x86), try moving the game to another folder. These folders are protected and might cause some issue when the app tries to read the game's information

### A few specific widgets are not showing

* If you can't see some widgets (e.g. you can't see your tracker, but can see the turn at which cards have been drawn in the opponent's hand), it's possible that they have moved off-screen. You can reset (all) widget positions using this button in the settings:
<img src="https://github.com/user-attachments/assets/698b9c53-8d69-42d0-b5cf-ced0e74e358e"  width="600">

## Images are not showing 

* Check if you're able to display this **using Google Chrome**: https://static.firestoneapp.com/cards/enUS/512/EX1_014t.png
  * If not, this means that something is blocking access to Firestone's content. This is usually a Firewall or Antivirus on your local machine, but can sometimes come from your Internet Service Provider. See https://github.com/Zero-to-Heroes/firestone/wiki/FAQ---Troubleshooting#other-things-to-try
* Check the "Connectivity issues" sections at the bottom of the page
* If you can display it in your browser, but not in the app, this means that something is preventing the app to access this content. 
  * Try disabling your firewall and anti-virus
      * > I found the firewall settings and set all the "overwolf" related settings to pass, which solved the problem. 
  * If nothing helps, this probably means some other security restriction is at work, but this will be very specific to your computer
    * If you manage to solve this, please send me a message and I'll add what you did as a possible solution for others :)
  * Reinstalling Firestone sometimes seems to help

## Game is crashing

* See https://us.forums.blizzard.com/en/hearthstone/t/pc-crash-every-game-with-possible-solution/141218
  * You need to add the `-force-d3d11` parameter, as shown in [this screenshot](https://github.com/user-attachments/assets/b47b60de-e9dd-4767-b015-f8afc2b63c00)
* There can be issues with RivaTuner / MSI AfterBurner. See https://support.overwolf.com/en/support/solutions/articles/9000177860-overwolf-and-conflicts-with-rivatuner
* If you're using AMD, you can try disabling AMD Fluid Motion Frames 2
* One user reported that the game would crash in windowed mode, but not in fullscreen.
* Overwolf does not yet support ARM processors, and running it on an ARM processor machine can cause the game to crash

### Incompatible Software

If you have one of these running, please try to close it, close Hearthstone, restart Overwolf and try again:
- RivaTuner
- MSI AfterBurner
- a-volute.nahimic

## Game is slow

* If the game experience some stuttering / "choppy" animations while Firestone is running, you can try capping the game's FPS.
  * To do so, edit the `options.txt` file in `%localappdata%\Blizzard\Hearthstone` and change / add the `targetframerate=60` to something lower (I use 60, others use 140 with success as well)
* Some users have found that turning off gsync through the graphics card helps
* > I have AMD GPU and I just switch off AMD FreeSync in HS and there is no more lagging.

## High resource usage

* Some users have reported high GPU usage, which was caused by the Outplayed app. If that happens, try to deactivate it

## Memory Reading Error / Run as admin

The "Memory reading" error occurs when the app doesn't have the rights to access the game client's memory. Usually this is caused by issues with permissions / rights (and so running it as admin usually solves it).

A bit more details on all the steps needed to run as admin:  
* Close HS
* Close Overwolf
* Change Firestone and/or Overwolf shortcuts to "run as admin"
    * Overwolf.exe and OverwolfLauncher.exe should be run as admin
    * You can also active the "apply to all users" button

![image](https://user-images.githubusercontent.com/7889624/174729070-a0a5fcf0-c26f-44c7-8622-713c05d42a84.png)

* Restart Overwolf (some users had to restart their full computer)
* Then you can restart HS
* If it still doesn't work (even after **a full computer restart**), check if Hearthstone itself is running as admin. If it is, try to run it without admin privileges.
* If you're still having issues, you can try to grant all permissions in that screen:

![image](https://github.com/Zero-to-Heroes/firestone/assets/7889624/dfbbc263-ca85-4214-9419-022279fd3dc5)

### Other things to try if you have the "Memory reading" error

* You can also try to run `sfc /scannow` in a command prompt, as this has solved the issue for at least 2 players
* "Manually ending all processes related to hearthstone, bnet, overwolf, firestone, etc and then relaunching hs and firestone seems to have fixed it. A regular restart of hearthstone and overwolf/firestone via the system tray didn't"
* One user managed to solve this issue by installing Overwolf in the same subdirectory as Hearthstone (like `D:\Blizzard\HS\Hearthstone` and `D:\Blizzard\HS\Overwolf`), so might be worth a try


### Check if the app is running as admin

1. Open the Task Manager (Ctrl + Shift + Esc), the go to the Details tab. Right click on the header bar and click on Select Columns

![image](https://github.com/Zero-to-Heroes/firestone/assets/7889624/aa69b7c5-14a7-437f-a323-a1a530b59c67)

2. Make sure that the Elevated column is checked

![image](https://github.com/Zero-to-Heroes/firestone/assets/7889624/b47d0508-685b-4acc-8eab-bb027c30c713)

3. Now navigate to the Firestone entry in the list. If Firestone is running as admin, it should say Yes in the related Elevated column (which is not the case for me in the screenshot)

![image](https://github.com/Zero-to-Heroes/firestone/assets/7889624/fea247cf-2905-40db-a84d-b77d77ac2cd5)

## App is stuck

If the app works for a while, then suddenly stops after a few games, it's possible that the Hearthstone logs stop being produced.
- Go to your Hearthstone install folder
- Check whether a `client.config` file is present, and has the following contents:
```
[Log]
FileSizeLimit.Int=-1
```
- Restart Hearthstone

If after this you still experience the game being stuck, then something wrong is going on, and please open a bug report with the button at the top right of the app's main window :)


## App doesn't update

 1. Exit Overwolf
 2. Open the folder C:\Users\<your_user_name>\AppData\Local\Overwolf\Extensions\
 3. Delete the folder named 'lnknbakkpommmjjdnelmfbjjdbocfpnpbkijjnob'
 4. Open the folder C:\Users\<your_user_name>\AppData\Local\Overwolf\PackagesCache\
 5. Delete the folder named 'lnknbakkpommmjjdnelmfbjjdbocfpnpbkijjnob'
 6. Launch Overwolf
 7. Try to install the app again

## Other things to try

### Virgin media, Web Safe

If you're using Virgin Media to connect (at least from the UK), it looks like "Virgin media child safe" could prevent access to some data that Firestone needs to work. I have no idea why that is so, but deactivating it seems to solve the issue.

There have been other similar issues with Web Safe, and adding an exception for static.zerotoheroes.com seems to do the trick.

### DNS

From another user who had the same issue:

> None of the things you listed were an issue, but my partner figured out what was wrong and I wanted to send it to you to help others with the same issue if all other things do not work. He had me change network adapter DNS settings to Google's DNS [Primary 8.8.8.8 and Secondary 8.8.4.4]. 

More detailed instructions:

1. Control Panel\Network and Internet\Network Connections
2. Right Click on the type of connection you use
3. Find "Internet Protocol Version 4 (TCP/IPv4)" under "This connection uses the following items"
4. Click Properties
5. Select Use the following DNS Server
6. Set to 8.8.8.8 (Google) 
7. Close and open Firestone. 

### Hard kill apps

> Hello, closed firestone from task manager as well as overwolf and after opening it again everything worked as intended. A simple restart to firestone didn't solve the issue.

## Connectivity issues (Global)

* Try to disable your antivirus / firewall / VPN
* If you know how to, whitelist the following domains:
    * zerotoheroes.com
    * firestoneapp.com
    * amazonaws.com
    * overwolf.com  
* Reinstalling Firestone sometimes seems to help

## Connectivity issues (Russia)

**Try this if you're connecting from Russia**.  
Below are a few things users did on their machine to resolve connectivity issues.  

> Uninstalling and reinstalling Firestone worked for me


> Fixed it by adding it to the blacklist in goodbye dpi https://static.firestoneapp.com/ n https://static.firestoneapp.com/


> Both of those things apply specifically to GoodbyeDPI users. For it to work in Google Chrome, you have to go to chrome://flags and disable three specific flags:
> 1. #enable-quic
> 2. #enable-tls-kyber
> 3. #use-ml-kem
> Since some users seem to have issues just with [cloudflare-ech.com](http://cloudflare-ech.com/) (it was banned by some providers in Russia a couple of days ago) so adding it to the blacklist txt solves the issue. I would also add [static.firestoneapp.com](http://static.firestoneapp.com/) to that list but it wasn't necessary in my case.

> Firstly I pinged cloudflare from cmd a few times to get ips  
> Then I created a Windows Firewall rule to block all connections from fetched ips only for Overwolf.exe  
> It might be necessary to reinstall Firestone afterwards  
> [image 1](https://github.com/user-attachments/assets/1caed5a0-74d1-4a83-a9ca-d2792ca8375b) 
> [image 2](https://github.com/user-attachments/assets/a6d63210-28e3-4b19-94bb-add3f3290084) 
> [image 3](https://github.com/user-attachments/assets/6bc02ac2-7797-42a1-96a2-330be1fa1fb5)

> Turn on VPN on your computer, download Hearthstone, delete your program in Overwolf, download it again, turn off VPN and everything will work. Do these manipulations before each entry into the game. Relevant for Russia.

> The problem was most likely in the cloudflare-ech.com blockings in Russia.
> Fixed this by upgrading the app that me and some people use to bypass the Discord blockings (working similarly to the GoodbyeDPI) past the version 1.5.2 where cloudflare-ech.com was added to the blacklist
> The app: https://github.com/Flowseal/zapret-discord-youtube/releases.
> Since the app is somewhat popular in Russia - upgrading it past v1.5.2 should help for some of your users.