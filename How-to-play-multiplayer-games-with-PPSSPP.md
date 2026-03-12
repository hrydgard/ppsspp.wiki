# Quickstart

**For PPSSPP 1.20 and later, start by reading the [quickstart](https://www.ppsspp.org/docs/multiplayer/quickstart/)!**

# Detailed information

**Make sure that the option "Enable Networking/WLAN" is On.**   

* The following refers to PPSSPP version 1.11 up to 1.19.3.
* It's adviced for all players to use the same PPSSPP version to make sure they're compatible.

<details>
<summary>Click to view the screenshot</summary>

![QQ截图20210214225753](https://user-images.githubusercontent.com/5364709/107880182-2aa09f80-6f18-11eb-9783-c7c588dc818e.png)
</details>
 
**Make sure PPSSPP is not blocked by firewall or other network security program(ie. built-in network security from AntiVirus), running PPSSPP as administrator/sudo might work too.**  
_**Note:** For safety reason it's best to Disable UPnP when you're playing over LAN/VPN/LocalHost as they don't need port-forwarding feature._   
_**Note2:** If PPSSPP was crashing while playing games using UPnP, please run PPSSPP again (run any game) and close down PPSSPP properly, so PPSSPP can close all the ports opened by PPSSPP (including ports from previous crashing sessions) properly._   
**If you still have issues please report them [here](https://github.com/hrydgard/ppsspp/issues), or ask them at discord server.**  

---
### Contents
1. [Multiplayer With Multiple Devices on LAN/VPN](#multiplayer-with-multiple-devices-on-lanvpn)
2. [Multiplayer With Multiple Instances (PC/Mac only)](#multiplayer-with-multiple-instances-pcmac-only)
3. [Multiplayer With A Public Server on the Internet (aemu_postoffice relay on version 1.20+)](#multiplayer-with-a-public-server-on-the-internet-aemu-postoffice)
4. [Multiplayer With A Public Server on the Internet (P2P)](#multiplayer-with-a-public-server-on-the-internet-p2p)
5. [Multiplayer With PSP/Vita Consoles](https://github.com/hrydgard/ppsspp/wiki/How-to-play-multiplayer-games-with-PPSSPP#multiplayer-with-pspvita-consoles)
6. [Options That May Affect Multiplayer](#options-that-may-affect-multiplayer)
7. [Red/Orange Error Messages on Screen](#redorange-error-messages-on-screen)
8. [How To Find Out If A Player Have Blocked Ports Or Not?](#how-to-find-out-if-a-player-have-blocked-ports-or-not)
9. [How To Find Out What Ports The Game Uses?](#how-to-find-out-what-ports-the-game-uses)
10. [Important Links](#important-links)
---

### Multiplayer With Multiple Devices on LAN/VPN
_**Note:** When entering IP address manually, make sure you don't have leading zero (ie. 192.168.001.01 instead of 192.168.1.1) as it could cause an issue on some platforms._
1. Go to Networking option
2. Press on "Change PRO ad hoc server IP address (localhost = multiple instances)"
3. Disable "Try to use server-provided packet relay" on all players.
4. Disable "Enable UPnP (need a few seconds to detect)" on all players.
5. Make sure "Port offset" is set to the same value for all players. If unsure, set to `10000`
6. Steps for the one hosting the game , there is only 1 host for a certain game.
   * 6.1 Press on "Toggle List" and find your private IP address (should look like either 10.X.X.X Or 192.168.X.X Or 172.16.X.X) .  <br>
         _**Note:** Do Not use "localhost" when playing with players on a different devices, "localhost" should only be used for multiple instances on one device._
   * 6.2 Press on "Enable built-in PRO ad hoc server" .
   * 6.3 Go to the game you wanna play and be in a lobby or press on "host a game" (or a similar option) until you see the message "Network Initialized".
<details>
<summary>Click to view the screenshots</summary>

![QQ截图20210214231455](https://user-images.githubusercontent.com/5364709/107880943-d8ae4880-6f1c-11eb-8a8f-46e45a533c20.png)
![QQ截图20210214232543](https://user-images.githubusercontent.com/5364709/107880855-5de52d80-6f1c-11eb-949a-0418483d29ba.png)
![QQ截图20210215001921](https://user-images.githubusercontent.com/5364709/107882377-ddc2c600-6f23-11eb-99f0-133ff785f8b0.png)
</details>

7. Steps for the clients which are the players that gonna join the host player
    * 7.1 The clients need to use the IP address that the host used from step 3.1
    * 7.2 They need to join the game that the host player created either by using the lobby or via a similar option like "join a game".
    * 7.3 Make sure "Enable built-in PRO ad hoc server" is disabled.

<details>
<summary>Click to view the screenshot</summary>

![QQ截图20210215001929](https://user-images.githubusercontent.com/5364709/107882380-e1564d00-6f23-11eb-9354-da02c96a4d34.png)
</details>  

### Multiplayer With Multiple Instances (PC/Mac only)
1. Go to Networking option.
2. Press on "Change PRO ad hoc server IP address (localhost = multiple instances)".
3. Press on "Toggle List" and then press on "localhost" or write "localhost" into the text box.
<details>
<summary>Click to view the screenshot</summary>

![QQ截图20210214233630](https://user-images.githubusercontent.com/5364709/107881088-9802ff00-6f1d-11eb-86b7-0661a409c380.png)
</details>

4. Open another instance of PPSSPP by either using the option "File -> Open new instance" or just manually open another PPSSPP instance or instances with the PPSSPP executable.
<details>
<summary>Click to view the screenshot</summary>

![QQ截图20210214234051](https://user-images.githubusercontent.com/5364709/107881182-20819f80-6f1e-11eb-8d68-f260686e1840.png)
</details>

4. Refer to steps 3.2 , 3.3 for the host player and step 4 for the clients from "Multiplayer with multiple devices".  
   _**Note:** Multiple instances on one device can't play together with other players on a different device._  
         _Make sure "ignore gamepads when not focused" is enabled on one or both instances of PPSSPP on the Controls settings._  

### <a name="multiplayer-with-a-public-server-on-the-internet-aemu-postoffice"></a>Multiplayer With A Public Server on the Internet (aemu_postoffice relay on version 1.20+)
_**Note:** **Does not** require port-forwarding/UPnP/DMZ_
1. Go to networking option.
2. Press on "Change PRO ad hoc server IP address (localhost = multiple instances)".
3. Input one of the following server address

| Name | Server Address | Community | Location | Note |
| ---- | -------------- | -- | -- | -- |
| SOCOM.cc | socom.cc | https://discord.com/invite/XtVYDr7 | France | For players looking to play any games |
| Madness Gaming Network | psp.mgn.pub |  https://discord.com/invite/kaPScVrPes | Alaska USA | For players looking to play any games, have a good amount of Monster Hunter players, also provides VPN |
| EA Nation Hub | eahub.eu | https://discord.com/invite/fwrQHHxrQQ | France | Mostly for Medal of Honor Heros 2 players, but can be used for other games |
| Psi-Hate | psi-hate.com | https://discord.com/invite/wxeGVkM | Minnesota USA | For players looking to play any games |
| Relay Brasiliero | jpa36a7.glddns.com | https://discord.com/invite/gp45nhdjQJ | São Paulo Brazil | For players looking to play any games |
| Retroverze Relay Beta | psp.retroverze.my.id | https://retroverze.my.id/beta | Indonesia | For players looking to play any games, have a good amount of Monster Hunter players, also provides VPN |
| Games Nexus | adhoc.gamesnexus.ovh | https://adhoc.gamesnexus.ovh | Milan Italy | For players looking to play any games |
| CVN-Play | cvn-play.top | https://bbs.cvn-play.top | Changsha China | For players looking to play any games |
| ArenaAnywhere SA | relay-sa.arenaanywhere.site | https://discord.gg/GdsXWmNHq5 | South Africa | For players looking to play any games |
| ArenaAnywhere Dubai | relay-dubai.arenaanywhere.site | https://discord.gg/GdsXWmNHq5 | Dubai | For players looking to play any games |
| ArenaAnywhere EU | relay.arenaanywhere.site | https://discord.gg/GdsXWmNHq5 | EU | For players looking to play any games |
| ArenaAnywhere Asia | relay-asia.arenaanywhere.site | https://discord.gg/GdsXWmNHq5 | Singapore | For players looking to play any games |

4. Enable "Try to use server-provided packet relay", note that all players have to enable that
5. Make sure "Port offset" is set to the same value for all players. If unsure, set to `10000`
6. Disable "Enable UPnP (need a few seconds to detect)"

- For those who are interested in self hosting, an implementation of the relay server can be found here: https://github.com/Kethen/aemu_postoffice/releases
- To reduce latency between players, try to use a server closest to all players.

**Optional :** Enable network chat for talking with other players.

### Multiplayer With A Public Server on the Internet (P2P)
_**Note:** Needs Wi-Fi/Ethernet connection with a working port-forwarding feature(ie. UPnP, DMZ, etc), may not work over a mobile connection or connection behind CGNAT/NAT as most of them don't support port-forwarding._  
1. Go to networking option.
2. Press on "Change PRO ad hoc server IP address (localhost = multiple instances)".
3. Press on "Toggle List" and either choose one of public AdhocServer like "socom.cc" or "myneighborsushicat.com" (all players need to use the same address).

4. Make sure "Enable UPnP (need a few seconds to detect)" is enabled, also needs UPnP to be enabled on your router or alternatively enable DMZ (UPnP is more preferred than DMZ for security reason).  
   _**Note:** You will need port-forwarding feature like UPnP or DMZ to play over a public AdhocServer, and multiple devices having the same public IP (ie. same internet connection) can't play together over a public AdhocServer, also your ISP can block some ports which makes port-forwarding not working properly._  
   _**Note2:** "UPnP use original port" should only be used when playing with non-PPSSPP emulators (those that have no Port Offset/Shifting feature), and not all games will works with this option, especially games that use ports for well known internet services (ie. web servers, email server, etc).  Also, some routers might not allows mapping a different port for internal and external IP (required for this option to work)._
       _**Before using "UPnP use original port" make sure you can play over the internet using Port Offset = 0 on PC/Mac/Linux (may need sudo/admin privileges), otherwise "UPnP use original port" won't work either.**_  
5. Disable "Try to use server-provided packet relay", note that all players have to disable that
6. Make sure "Port offset" is set to the same value for all players. If unsure, set to `10000`

**Optional :** Enable network chat for talking with other players.
<details>
<summary>Click to view the screenshots</summary>

![QQ截图20210214235245](https://media.discordapp.net/attachments/943977690548043878/944781267692560465/1.png)
![QQ截图20210215003119](https://user-images.githubusercontent.com/5364709/107882606-3e9ece00-6f25-11eb-8831-ec51de40cdff.png)
</details>
  
### Multiplayer With PSP/Vita Consoles
The PSP/Vita will need to use the Pro Online plugin.

Currently maintained Pro Online plugin fork can be found at https://github.com/Kethen/aemu/releases, you **do not need to set PPSSPP port offset to 0**, the plugin supports port offset as well. aemu_postoffice relay mode is also available on the console plugin.

Instruction to install and config the forked plugin can be found on the release page.

### Options That May Affect Multiplayer
_**Note:** Options set to "PSP compatibility" are meant to be used to play with **real PSP with the original Pro Online Plugin / non-PPSSPP emulators**, and are not needed in the forked plugin mentioned above._

* In Networking options:
   * **Port Offset** (all players need to use the same Port Offset value) - Set to 0 if you wanted to play with players using non-PPSSPP emulators.
     _**Note:** If playing from Android or from an OS with non-administrative permissions - Port Offset needs to be above 1023._  
     _Recommended port offset is 10000 or 20000._  
     After changing Port Offset, you may need to restart the game for the changes to take effect.
   * **Minimum Timeout** (can be used to prevent disconnection when your ping is too high, only affect games that uses blocking sockets)
   * **Forced First Connect** (forcing blocking behavior on the first attempt to connect to get connected faster) - might helped getting connected faster on games that waited for a few seconds before attempting to connect again (ie. Gundam games), in case the remote side wasn't ready to accept connection before. **Do not** use this on self connecting games such as Phantasy Stars Portable.
   * **Try to use server-provided packet relay** If one player uses packet relay, all other players must also use relay
<details>
<summary>Click to view the screenshot</summary>

![QQ截图20210214235813](https://user-images.githubusercontent.com/5364709/107881753-a272c800-6f20-11eb-8256-409e0701a806.png)
</details>

* In System options:
   * **I/O on Thread** and **I/O Timing method** (recommended to use Fast or Simulate UMD).
   * **Force real clock sync** (recommended to enable for some games with disconnection or FPS issue, might help with decreasing input lag too, but increases CPU usage/drains more power on Windows, _Alternatively_ using "Auto-frameskipping" and "Render duplicate frames to 60 Hz" from Graphics options may also help).
   * **Cheats** and **Speedhacks** (cheats or overclock could cause desync issue).
   * Change emulated PSP's **CPU clock** (for games made by Eighting like Bleach Heat The Soul 7 and other games) - needs to be lower, depends on the device.
   * **PSP Model** (players might not be able to see each other on some games like DBZ Team Tag when they are using different PSP models)
<details>
<summary>Click to view the screenshots</summary>

![QQ截图20210215000607](https://user-images.githubusercontent.com/5364709/107881971-caaef680-6f21-11eb-8405-41f968d04670.png)
![QQ截图20210215000641](https://user-images.githubusercontent.com/5364709/107881974-d0a4d780-6f21-11eb-9e8c-f6bd9d207105.png)
</details>  

* In Graphics options:
   * **Hardware Transform** (Disabling this might cause significant performance impact, thus causing multiplayer issue on games like Fate Unlimited Codes).  

### Red/Orange Error Messages on Screen
_**Note:** You need check "Tools -> Developer tools -> Show on-screen messages" to display the following error messages._
<details>
<summary>Click to view the screenshots</summary>

![QQ截图20210215003530](https://user-images.githubusercontent.com/5364709/107882705-ecaa7800-6f25-11eb-9934-7967057b68c5.png)
![QQ截图20210215003615](https://user-images.githubusercontent.com/5364709/107882708-f2a05900-6f25-11eb-8aee-f06e82661a60.png)
</details>
    
* **"Failed to connect to AdhocServer"**: AdhocServer is not accessible/reachable from your device, there could be typo in PRO Adhoc Server IP address or the IP you choose is on the wrong network, or the one who host AdhocServer have their port blocked.  
_**Note:** Try to `ping` the AdhocServer IP address to make sure they're reachable from your device._  
<details>
<summary>Click to view the screenshot</summary>

![QQ截图20210215120603](https://user-images.githubusercontent.com/5364709/107905571-eea62280-6f89-11eb-8a25-c94c721b33fc.png)
</details>

* **"Disconnected from AdhocServer"**: Connection to the AdhocServer is lost, either the AdhocServer is no longer running/reachable, or you're getting kicked out of AdhocServer.  
_**Note:** PPSSPP will try to reconnects to the AdhocServer again when the game need to access AdHoc functions._  
  **Reason for getting kicked out of AdhocServer:**  
   * You're using an IP address that is already used by another player, usually when you're using the same public IP/internet connection to connect to public AdhocServer.  
   * The game is trying to leave a group while not in a group (ie. during group transition when the quest/mission started, or at the end of multiplayer session), in this case there might be a bug on PPSSPP, _please report this issue_.  
   * You are connected to a customized AdhocServer that implements banning system and happened to be banned (legacy AdhocServers didn't have banning/kicking feature).  
<details>
<summary>Click to view the screenshot</summary>

![QQ截图20210215131623](https://user-images.githubusercontent.com/5364709/107908061-24e6a080-6f90-11eb-8374-05d5056567d6.png)
</details>

* **"Failed to Bind Port xxx"**: The port the game is trying to use might already be taken by a different application, you may need to change the Port Offset value to shift the port, so it won't bumped into an already used port.  
_**Note:** For Windows user, if you keeps seeing this error message regardless which port offset value you use, you may need to disable Hyper-V (hypervisor),  
or running `net stop hns && net start hns` might fix this issue too._
<details>
<summary>Click to view the screenshot</summary>

![Screenshot_20210215-133348](https://user-images.githubusercontent.com/5364709/107909171-9b849d80-6f92-11eb-8298-bc31d11d001a.png)
</details>

* **"AM/GM: Data from Unknown Port"**: The sender port was remapped to a different (random unique) port by the router/hotspot/ISP(ie. the sender is behind NAT), PPSSPP will keep track of the new port for further communication. However, if you're still getting communication issue because of this unknown port (as any arbitrary ports used by the game might be remapped too), try switching side of who hosted the game and who joined, or try changing the Port Offset value.  
_(**AM** stands for AdhocMatching, and **GM** stands for GameMode, both use connection-less protocol and supposed to use the same port for sending and receiving data)._  
_**Note:** If you are seeing this message it means you are not the one who have the problem, but the player who send data to you have an issue (ie. they might be behind NAT)._  

* **"Unable to find UPnP device"**: UPnP is not enabled on your router or your router doesn't support UPnP feature, or it took a longer time to detects your router (we use 2 seconds timeout on UPnP).
<details>
<summary>Click to view the screenshot</summary>

![QQ截图20210215132145](https://user-images.githubusercontent.com/5364709/107908441-059c4300-6f91-11eb-9225-7054878f58e5.png)
</details>  

* **"UPnP need to be reinitialized"**: The connection to the UPnP device (ie. the router) was lost (ie. got timed out).  
  * _If you're on Wifi, the signal might be unstable, thus can cause data packet to be lost._  
  * _If you're using wired connection to the router, check your wiring._  
  * _The router might also be too busy to process UPnP request, thus getting timed out, in this case try rebooting your router._  
  * _The router might be using an old version of UPnP and doesn't recognize UPnP request from newer version, thus ignored/dropped, in this case try updating your router's firmware (be careful not to brick your router when updating firmware)._  


### How To Find Out If A Player Have Blocked Ports Or Not?
_**Note:** Ports can be blocked by Firewall/Internet Security software, and can also be blocked by Router or ISP (ie. 3G/4G/LTE connection).  
      And Most Adhoc games required all of the players to have open ports, Not only the host._  
1. Enable built-in Adhoc Server on the player that suspected to have blocked port, and run a game.  
   * _If you are playing over the Internet, you may need to Enable UPnP/DMZ or manually port-forwarding TCP port 27312 for this test._
2. Other players (ie. You) Changes the PRO Adhoc Server IP address to that suspected Player's IP address, and try to play Multiplayer.
   * If you see **"Network Initialized"** white message on screen, that means the suspected Player Doesn't have Blocked port.
   * If you see **"Failed to connect to Adhoc Server"** red message on screen, that means the suspected Player have Blocked port, or You're not in the same network with him (ie. Wrong IP address)  

### How To Find Out What Ports The Game Uses?
_**Note:** You could also see the ports on your router page if you use UPnP.  
      Useful for port forwarding the ports that are needed only for the game(s) you wanna play._  
1. Go to Tools -> Developer Tools -> Logging Channels and put SCENET to Info
2. Go to Debug -> Log console option by using PPSSPP taskbar (If on Linux the log would appear from launching PPSSPP using the terminal).
3. When you connect to adhoc in-game and than connect to other players you could see the ports that the game uses on the log console.
  Dont forget to also add/subtract the Port Offset from the port you see there for getting the original port.  

### Important Links
* [PPSSPP Ad-Hoc Forums](https://forums.ppsspp.org/forumdisplay.php?fid=34)
* [PPSSPP Buildbot](https://buildbot.orphis.net/ppsspp/)
* [PPSSPP Discord Server](https://discord.com/invite/5NJB6dD)   
* [HunsterVerse](https://hunstermonter.net/index.php)
* [Video Tutorial by Zakilj3](https://www.youtube.com/watch?v=H8uTB93aoBU).
