Mobile Console Kit comes with a few built-in commands that may help you identify an issue on devices. These commands can be accessed in Command View under **System** category

![](https://i.imgur.com/Y8flnun.png)

## [App and Device Infos](#app-and-device-infos)
This command will show most of information of app and device. You can share it via the share button at the bottom right corner. These information will be added when you share log by default

![](https://i.imgur.com/tmz2UVn.png?s=200)


## [Persistent Data Inspector](#persistent-data-inspector)
This command show which data has been downloaded or written to persistent data folder, you can even inspect it if it's a text or image file.
You can share one or multiple files via Native Share

![](https://i.imgur.com/Z3jf5Bt.png) ![](https://i.imgur.com/RiSjjGh.png)


## [PlayerPrefs Inspector](#player-prefs-inspector)
You can view or even update the data that are saved in Player Prefs. This command supports view PlayerPrefs data on Editor Mac & Windows, iOS and Android.

By default, all key starts with **MobileConsole.** will be hidden as those are used for the tool only and make no sense to your game

![](https://i.imgur.com/dP0e2rx.png)

## [Search GameObject](#search-game-object)
You can search any GameObject that is in current scenes.
There are 3 types of search:
- Name: GameObject name
- Tag: Please note that when searching with Tag, the **Ignore Case** value has no effect as Unity doesn't allow that
- Component: This will compare your search string with the full qualifier class name of the MonoBehaviour class. For example if you have a class named GameEngine.PlayerController, search for string player will return all the objects that have this component

![](https://i.imgur.com/qpqgMMW.png) ![](https://i.imgur.com/9MdWDND.png)


When you have the result, you can inspect the GameObject components, even private values will be shown here

![](https://i.imgur.com/3ueQ451.png)