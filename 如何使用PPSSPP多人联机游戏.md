**下文参照PPSSPP V1.11界面。**  
**确保启“启用联网/无线网络(测试)”选项为开启状态。**
<details>
<summary>点击查看图片</summary>

![QQ截图20210212181723](https://user-images.githubusercontent.com/5364709/107762262-b45d3b00-6d67-11eb-961c-e95f5872f969.png)
</details>
 
**确保PPSSPP没有被联网防火墙阻止, 除此以外你还需要以管理员身份运行PPSSPP。（管理员身份这条在windows中并不是必要的，只是照搬英语WIKI）**
### 局域网内多设备联机
1. 转到"网络设置"选项。
2. 点击“更改PROAdHoc服务器IP地址 (localhost = multiple instances)”。
3. 以下是主建游戏的步骤，一个游戏只有一台主机。
   * 3.1 点击“Toggle List”并找到内网IP (类似10.X.X.X或192.168.X.X或172.16.X.X) 。  <br>
         注意: 不同设备联机时不要使用“localhost”, “localhost”仅用于单设备多实例联机。
   * 3.2 点击“启用内置PRO Ad Hoc服务器”。
   * 3.3 转到你想要玩的游戏并进入大厅或者点击“host a game”(类似的选项)（这里是游戏内的选项，每个游戏略有不同，根据实际游戏选项点击）直到你看见消息显示 "网络已初始化"。
<details>
<summary>点击查看图片</summary>
  
![QQ截图20210212195021](https://user-images.githubusercontent.com/5364709/107766299-351f3580-6d6e-11eb-91e5-ff8946b103f1.png)
![QQ截图20210212200437](https://user-images.githubusercontent.com/5364709/107766328-45371500-6d6e-11eb-972d-d426434ddac0.png)
</details>

 4. 以下是客机的步骤（加入主建游戏的玩家）
    * 4.1 客机需要使用步骤3.1中主机的内网IP。
    * 4.2 客机使用大厅或“join a game”类似的选项来加入主建的游戏。
### 多实例联机 (仅限PC)（单设备联机）
1.转到"网络设置"选项。  
2.点击“更改PROAdHoc服务器IP地址 (localhost = multiple instances)”。  
3.点击“Toggle List”，点击列表中的"localhost"或在框内填写"localhost"。
<details>
<summary>点击查看图片</summary>
  
![QQ截图20210212213937](https://user-images.githubusercontent.com/5364709/107775195-f348bc00-6d7a-11eb-9122-5bd6d89eb577.png)
</details>
  
4.使用“文件 -> Open new instance”或手动点击EXE打开另一个PPSSPP实例。 
<details>
<summary>点击查看图片</summary>
  
![QQ截图20210212214543](https://user-images.githubusercontent.com/5364709/107775802-c0eb8e80-6d7b-11eb-97b6-1b2de2f123c5.png)
</details>

5. 主机参考局域网内多设备联机的步骤3.2、3.3 客机参考步骤4。
   注意：单设备多实例联机不能与其它同时设备联机。
### 使用公共服务器联机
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