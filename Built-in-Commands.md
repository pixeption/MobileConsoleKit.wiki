Mobile Console Kit comes with a few built-in commands that may help you identify an issue on devices. These commands can be accessed in Command View under **System** category

![](https://github.com/pixeption/MobileConsoleKit/blob/master/images/command_view.png)

## [App and Device Infos](#app-and-device-infos)
This command will show most of information of app and device. You can share it via the share button at the bottom right corner. These information will be added when you share log by default

![](https://github.com/pixeption/MobileConsoleKit/blob/master/images/app_and_device_info.png?s=200)


## [Persistent Data Inspector](#persistent-data-inspector)
This command show which data has been downloaded or written to persistent data folder, you can even inspect it if it's a text or image file.
You can share one or multiple files via Native Share

![](https://github.com/pixeption/MobileConsoleKit/blob/master/images/persistent_data_inspector.png) ![](https://github.com/pixeption/MobileConsoleKit/blob/master/images/text_inspector.png)


## [PlayerPrefs Inspector](#player-prefs-inspector)
You can view or even update the data that are saved in Player Prefs. This command supports view PlayerPrefs data on Editor Mac & Windows, iOS and Android.

By default, all key starts with **MobileConsole.** will be hidden as those are used for the tool only and make no sense to your game

![](https://github.com/pixeption/MobileConsoleKit/blob/master/images/player_prefs_inspector.png)

## [Search GameObject](#search-game-object)
You can search any GameObject that is in current scenes.
There are 3 types of search:
- Name: GameObject name
- Tag: Please note that when searching with Tag, the **Ignore Case** value has no effect as Unity doesn't allow that
- Component: This will compare your search string with the full qualifier class name of the MonoBehaviour class. For example if you have a class named GameEngine.PlayerController, search for string player will return all the objects that have this component

![](https://github.com/pixeption/MobileConsoleKit/blob/master/images/search_game_object.png) ![](https://github.com/pixeption/MobileConsoleKit/blob/master/images/search_game_object_result.png)


When you have the result, you can inspect the GameObject components, even private values will be shown here

![](https://github.com/pixeption/MobileConsoleKit/blob/master/images/game_object_inspector.png)