**下文参照PPSSPP V1.11界面。**  
**确保启“启用联网/无线网络(测试)”选项为开启状态。**
![QQ截图20210212181723](https://user-images.githubusercontent.com/5364709/107762262-b45d3b00-6d67-11eb-961c-e95f5872f969.png)  
**确保PPSSPP没有被联网防火墙阻止, 除此以外你还需要以管理员身份运行PPSSPP。（管理员身份这条在windows中并不是必要的，只是照搬英语WIKI）**
### 局域网内多设备联机
1. 转到"网络设置"选项
2. 点击"更改PROAdHoc服务器IP地址 (localhost = multiple instances)"
3. 以下是主游戏的步骤，一个游戏只有一台主机。
   * 3.1 点击“Toggle List”并找到内网IP (类似10.X.X.X或192.168.X.X或172.16.X.X) 。  <br>
         注意: 不同设备联机时不要使用“localhost”, “localhost”仅用于单设备多实例联机。
   * 3.2 点击“启用内置PRO Ad Hoc服务器”。
   * 3.3 Go to the game you wanna play and be in a lobby or press on "host a game" (or a similar option) until you see the message "Network Initialized".
 4. Steps for the clients which are the players that gonna join the host player
    * 4.1 The clients need to use the private IP that the host used from step 3.1
    * 4.2 They need to join the game that the host player created either by using the lobby or via a similar option like "join a game".
### Multiplayer With Multiple Instances (PC only)
1. Go to Networking option.
2. Press on "Change PRO ad hoc server IP address (localhost = multiple instances)".
3. Press on "Toggle List" and then press on "localhost" or write "localhost" into the text box.
4. Open another instance of PPSSPP by either using the option "File -> Open new instance" or just manually open another PPSSPP instance or instances with the PPSSPP executable.
4. Refer to steps 3.2 , 3.3 for the host player and step 4 for the clients from "Multiplayer with multiple devices".  
   Note: Multiple instances on one device can't play together with other players on a different device.
### Multiplayer With A Public Server
**Note : needs Wi-Fi/Ethernet connection to work , won't work over a mobile connection and it won't work over LAN only over Internet**.
1. Go to networking option.
2. Press on "Change PRO ad hoc server IP address (localhost = multiple instances)".
3. Press on "Toggle List" and either choose "socom.cc" or "myneighborsushicat.com" (all players need to use the same address).
4. Make sure "Enable UPnP (need a few seconds to detect)" is enabled (needs UPnP enabled on router) or alternatively enable DMZ (not recommended).
   Note: You might need UPnP or DMZ to play over a public server.

The default configuration should look like [this](https://imgur.com/a/mar41tM) (Ignoring the MAC Address).
### Options That May Affect Multiplayer
* In Networking options:
   * Port Offset (all players need to use the same Port Offset value) - Set to 0 if you wanted to play with players using real PSP or non-PPSSPP emulators.  
     Note: If playing from Android or from an OS with non-administrative permissions - Port Offset needs to be above 1024
   * Minimum Timeout (can be used to prevent disconnection when your ping is too high)
   * TCP No Delay (faster response on TCP/PTP connection) - This option may be removed and always enabled in the future
   * Forced First Connect (forcing blocking behavior on the first attempt to connect to get connected faster)
* In System options:
   * I/O on thread and I/O Timing method (recommended to use Fast or Simulate UMD)
   * Force real clock sync (recommended to enable for some games)
   * Cheats and Speedhacks (cheats or overclock could cause desync issue)
   * Change emulated PSP's CPU clock (for games made by Eighting like Bleach Heat The Soul series and other games) - needs to be lower , depends on the device.

The default configuration for system settings should look like [this](https://imgur.com/KHPejDE).
### Red Error Messages on Screen
* **"Failed to connect to AdhocServer"**: AdhocServer is not accessible/reachable from your device, there could be typo in AdhocServer IP address or the IP you choose is on the wrong network, or the one who host AdhocServer have their port blocked.
* **"Disconnected from AdhocServer"**: Connection to the AdhocServer is lost, either the AdhocServer is no longer running/reachable, or you're getting kicked out of AdhocServer (ie. if you're using an IP address that is already used by another player, usually when you're using the same public IP/internet connection to connect to public AdhocServer)
* **"Failed to Bind Port xxx"**: The port the game is trying to use might already be taken by a different application, you may need to change the Port Offset value to shift the port, so it won't bumped into an already used port.
* **"Failed to detect UPnP device**: UPnP is not enabled on your router or your router doesn't support UPnP feature.