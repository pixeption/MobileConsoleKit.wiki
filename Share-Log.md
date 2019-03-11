Mobile Console uses Native Share (iOS & Android) so you can choose any services you like: email, messenger, airdrop ...

## Share a single log
To share a single log: click on the log to view its detail > click on the share button at the bottom right corner.

![](https://github.com/pixeption/MobileConsoleKit/blob/master/images/share_1.png) ![](https://github.com/pixeption/MobileConsoleKit/blob/master/images/share_2.png)

## Share all log
You can access the share log view by clicking on the share button.

![](https://github.com/pixeption/MobileConsoleKit/blob/master/images/share_4.png) ![](https://github.com/pixeption/MobileConsoleKit/blob/master/images/share_3.PNG)

From here you can choose which type of log you want to share, including stack trace or not, share all log or just using current filter.

> Note: if you use *current filter*, this is also affected by Channel filter

## Additional information
When sharing logs, Mobile Console will add App & Device info to the log so you can always know when and where it comes from

```log
App name: DemoProject
Bundle identifier: com.Company.ProductName
App version: 1.0 ()
Unity version: 2018.3.7f1
Device name: Nguyen’s iMac
Device model: iMac15,1
Operation system: Mac OS X 10.14.3
System language: English
System memory size: 8192
Device orientation: Unknown
Connectivity: Local (LAN/Wifi)

------------------


[09:28:04.02]  Onvalue changed ....
------------------
UnityEngine.Debug:Log(Object)
PlayerSettingCommand:UpdateBulletSpeed() (at Assets/Commands/PlayerSettingCommand.cs:76)
System.Reflection.MethodBase:Invoke(Object, Object[])
MobileConsole.CommandExtension:LoadSavedValue(Command)
MobileConsole.LogConsole:InitCommands()
MobileConsole.LogConsole:Awake()


[09:28:05.14]  [Game Controller] Spawn Waves: 10
------------------
UnityEngine.Debug:Log(Object)
Log:Debug(Object)
<SpawnWaves>d__14:MoveNext() (at Assets/_Complete-Game/Scripts/Done_GameController.cs:52)
UnityEngine.SetupCoroutine:InvokeMoveNext(IEnumerator, IntPtr)
```