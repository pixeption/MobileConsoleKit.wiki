The UnityEngine.Debug logging APIs are not stripped from release/production builds, it's mentioned here in [Unity Documentation](https://docs.unity3d.com/Manual/BestPracticeUnderstandingPerformanceInUnity7.html)

Log is a wrapper class for UnityEngine.Debug which uses **[Conditional]** attribute and will be stripped out automatically when you disable Mobile Console Kit. Using Log is exactly the same as UnityEngine.Debug:
- `Log.Debug`
- `Log.Warning`
- `Log.Error`
- `Log.Exception`

For convenience, the `Log` class doesn't have namespace so you can use it anywhere without using namespace. However there might be a chance that the Log class will be conflicted with other frameworks, in that case please follow these steps to build your own Log dll:
- Delete **Log.dll** under **Assets/Mobile Console/Plugin/Log.dll**
- Unzip **Log.cs.zip** source file
- Using Visual Studio to create a new library, the library dependencies are **Console.dll**, **UnityEngine** and **System**)
- From there, you can rename the class or put it in namespace. It's your choice

> Why do we need Log dll instead of source? The reason is on Unity Editor, if the Log is source class, when you double click on the log in Unity Console, the editor will bring you to the **Log.cs** source instead of the place that you implemented the log.

If you have any trouble with the building dll process, please contact me so I can help you