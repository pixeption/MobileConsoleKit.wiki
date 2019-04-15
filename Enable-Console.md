To **enable/disable** Mobile Console Kit, navigate to **Tools/Mobile Console** and choose either enable or disable

![](https://github.com/pixeption/MobileConsoleKit/blob/master/images/console_enable.png)

In case you want to enable/disable Mobile Console Kit programmatically, you can use these APIs:
- `MobileConsole.MobileconsoleSetupHelper.EnableMobileConsole()`
- `MobileConsole.MobileconsoleSetupHelper.DisableMobileConsole()`

#### What does the tool really do when you enable it?
- Add **LogConsole** scene to build setting, so it can be loaded at runtime
- Add **DebugLog** define symbol to your project
- Enable **Development Build** so the tool can get stacktraces