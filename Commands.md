# Command
When in development, you may want to do lots of thing on your device without rebuilding or reinstalling like clear all saved data, add items, make player invincible ... You can create your own commands for any purpose

There are 2 types of command:
- **Setting Command**: Used for quick settings (Show/hide FPS text, Enable/Disable Player Invincible, Change player damage ...)
- **Executable Command**: Used for more complex actions which can be executed with inputs (Reset level, Add items, Prints out inventory ...)

Both Setting and Executable Command are shared the same class, thus most of their behaviours are the same, the only difference is **Execute** function do nothing on Setting Command

## Variables
By default, any **primitive public variable** will be exposed on the tool

### Supported controls
**Input**
Support types:
- numeric: int, float, double, long ...
- string

#### Checkbox
Support Types:
- bool

### Slider
Support types:
- int, float

### Dropdown
Support types:
- Enum (default)
- numeric: int float, double, long ...
- string

### InitDefaultVariableValue
Normally, you can define default value of variable by define and assign it
```csharp
public float _backgroundTransparency = 1.0f;
```

However, if the value is not pre-defined and can only obtain at runtime. You can init its default value in **InitDefaultVariableValue** function, this function will be called right after the command is created
```csharp
public override void InitDefaultVariableValue()
{
	_showFPS = LogConsoleSettings.Instance.showFPS;
	_showTimestamp = LogConsoleSettings.Instance.showTimestamp;
	_showChannel = LogConsoleSettings.Instance.showLogChannel;
	_windowWidth = LogConsoleSettings.Instance.windowWidth;
	_windowHeight = LogConsoleSettings.Instance.windowHeight;
	_windowPosX = LogConsoleSettings.Instance.windowPosX;
	_windowPosY = LogConsoleSettings.Instance.windowPosY;
	_backgroundTransparency = LogConsoleSettings.Instance.backgroundTransparency;
}
```

### Variable value
For convenience
- Variable value will be saved automatically to PlayerPrefs when it's changed
- Variable value will be loaded automatically after the command is created

### Handle when value changed
To handle on value changed, you need to add `VariableAttribute` to the variable and indicate the function name that will be called when the value is changed.

```csharp
[Range(0.1f, 1.0f)]
[Variable(OnValueChanged = "UpdateBackgroundTransparency")]
public float _backgroundTransparency = 1.0f;

void UpdateBackgroundTransparency()
{
	LogConsoleSettings.Instance.backgroundTransparency = _backgroundTransparency;
	EventBrigde.NotifyBackgroundTransparencyChanged();
}
```

**Note**: As mentioned above, the variable will be loaded automatically after the command is created, thus the OnValueChanged function will be called too so the game will update the state of current settings

**AsVariableAttribute** is introduced to reduce the pain of duplicated code in the version 1.0, **OnVariableValueLoaded** and **OnValueChanged(string varName)** have been deprecated. These functions still work but you should use **VariableAttribute** instead