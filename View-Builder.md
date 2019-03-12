Normally, command detail view is static and can only execute 1 action. What if you want to do more than that?

**ViewBuilder** is introduced in version 2.0 and most of the tool UI (Except for LogView) have been re-built on top of it including 3 new default commands: Persistent Data Inspector, PlayerPrefs Inspector and Search Game Object command

## General layout

## Create a ViewBuilder
To create a ViewBuilder, you need to create a class that inherits from ViewBuilder

```csharp
public class PlayerPrefsViewBuilder : ViewBuilder
{
}
```

## Push ViewBuilder to View hierarchy
You need to create an execute command as an entrance and push the ViewBuilder instance to the View Hierarchy by `LogConsole.PushSubView(_viewBuilder)`

```csharp
[ExecutableCommand(name = "System/Player Prefs Inspector")]
public class PlayerPrefsCommand : Command
{
    PlayerPrefsViewBuilder _viewBuilder;

    public override void Execute()
    {
        // Lazy init, reduce pressure on launch
        if (_viewBuilder == null)
            _viewBuilder = new PlayerPrefsViewBuilder();

        info.shouldCloseAfterExecuted = false;
        LogConsole.PushSubView(_viewBuilder);
    }
}
```

Please note the `info.shouldCloseAfterExecuted = false;` line prevents the view will be closed after executed a Simple Command.

## ViewBuilder Attributes
### Title
Set the title for the view. If the title is set, the filter control will be hidden

```csharp
public MyViewBuilder()
{
    title = "My ViewBuilder";
}
```

### Custom action
- *actionButtonIcon*: The name of the icon that is defined in **Assets/Mobile Consoles/Assets/AssetConfig.asset/Sprites**. You can add your own icon as well
- *actionButtonCallback*: The callback when the action button is pressed
- *closeAllSubViewOnAction* (Default true): Should all subviews (including previous views) will be closed when the action is executed?

```csharp
public PlayerPrefsViewBuilder()
{
    actionButtonIcon = "share";
    actionButtonCallback = Share;

    // Default is true, just put here for demonstration
    closeAllSubViewOnAction = true;
}

void Share()
{
    ...
    NativeShare.Share(sb.ToString());
}
```

### ScrollView Position
- saveScrollViewPosition (Default true): Should the view saves it ScrollView position even after close?

```csharp
public GameObjectDetailViewBuilder()
{
    saveScrollViewPosition = false;
    ...
}
```

## Building your view
ViewBuilder is a node-based tree, here are available nodes that you can create in ViewBuilder

### Category
You can create multiple category by these functions:
- `CategoryNodeView CreateCategories(string path, Node parentNode = null)`
- `CategoryNodeView CreateCategories(string[] paths, Node parentNode = null)`
- `CategoryNodeView CreateCategory(string name)`
- `CategoryNodeView CreateCategory(string name, string icon)`
- `CategoryNodeView CreateCategory(string name, string icon, string iconClose, string id, Node parentNode)`

`CreateCategory` will create a single category when `CreateCategories` creates multiple categories at once.
If the **parentNode** is not specified, *_rootNode* will be used instead

```csharp
public PlayerPrefsViewBuilder()
{
    actionButtonIcon = "share";
    actionButtonCallback = Share;

    Node actionGroup = CreateCategory("Actions");
}
```

The category node has 3 special properties:
- **icon** (string): the name of the icon
- **iconColor** (UnityEngine.Color): override the color of icon, normally the color is set in **AssetConfig**
- **iconClose** (string): the icon for closed state (collapse)

### Button
Add a button to a parent node with an action, the button has **icon** and **iconColor** properties similar to **CategoryNodeView**
- `GenericNodeView AddButton(string name, GenericNodeView.Callback callback)`
- `GenericNodeView AddButton(string name, string icon, GenericNodeView.Callback callback)`
- `GenericNodeView AddButton(string name, GenericNodeView.Callback callback, Node parentNode)`
- `GenericNodeView AddButton(string name, string icon, GenericNodeView.Callback callback, Node parentNode)`
- `GenericNodeView AddButton(string name, string icon, GenericNodeView.Callback callback, string id, Node parentNode)`

```csharp
public PlayerPrefsViewBuilder()
{
    actionButtonIcon = "share";
    actionButtonCallback = Share;

    Node actionGroup = CreateCategory("Actions");
    AddButton("Refresh", "action", RefreshData, actionGroup);
    AddButton("Save/Flush", "action", SaveAll, actionGroup);
    AddButton("Delete All Keys", "delete", DeleteAllKeys, actionGroup);
}

void RefreshData(GenericNodeView nodeView)
{
    FetchData();
    DrawResults();
    Rebuild();
}
```

### Checkbox
Add a checkbox to a parent node
- `CheckboxNodeView AddCheckbox(string name, bool isOn, CheckboxNodeView.Callback callback, Node parentNode)`
- `CheckboxNodeView AddCheckbox(string name, bool isOn, CheckboxNodeView.Callback callback, string id, Node parentNode)`

```csharp
public void MyViewBuilder()
{
    Node settingGroup = CreateCategories("Setting");
    AddCheckbox("Show base classes", _isShowBaseClass, OnShowBaseClassChanged, settingGroup);
}

void OnShowBaseClassChanged(CheckboxNodeView nodeView)
{
    _isShowBaseClass = nodeView.isOn;
    RebuildView();
    Rebuild();
}
```

### Input String
Add input string to a parent node. Please note that if you use this for numeric type, you have to convert to string and back by yourself
- `InputNodeView AddInput(string name, string value, InputNodeView.Callback callback)`
- `InputNodeView AddInput(string name, string value, InputNodeView.Callback callback, Node parentNode)`
- `InputNodeView AddInput(string name, string value, bool isNumeric, InputNodeView.Callback callback, string id, Node parentNode)`

```csharp
public void MyViewBuilder()
{
    Node settingGroup = CreateCategories("Setting");
    AddInput("Filter String", _filterStr, OnFilterStringChanged, settingGroup);
}

void OnFilterStringChanged(InputNodeView nodeView)
{
    _filterStr = nodeView.value;
    RebuildView();
    Rebuild();
}
```

### Dropdown
Add a dropdown to parent node
- `DropdownNodeView AddDropdown(string name, int index, string[] options, DropdownNodeView.Callback callback, Node parentNode)`
- `DropdownNodeView AddDropdown(string name, int index, string[] options, DropdownNodeView.Callback callback, string id, Node parentNode)`

```csharp
public void MyViewBuilder()
{
    Node settingGroup = CreateCategories("Setting");
    AddDropdown("Filter Type", _filterIndex, _filterOptions, OnFilterTypeChanged, settingGroup);
}

void OnFilterTypeChanged(DropdownNodeView nodeView)
{
    _filterIndex = nodeView.index;
    ...
}
```

### Slider
Add a slider to parent node
- `SliderNodeView AddSlider(string name, float value, float min, float max, SliderNodeView.Callback callback)`
- `SliderNodeView AddSlider(string name, float value, float min, float max, SliderNodeView.Callback callback, Node parentNode)`
- `SliderNodeView AddSlider(string name, float value, float min, float max, bool wholeNumbers, SliderNodeView.Callback callback, string id, Node parentNode)`

```csharp
public void MyViewBuilder()
{
    Node settingGroup = CreateCategories("Setting");
    AddSlider("Player Start HP", _startHP, 1.0f, 100.0f, true, OnStartHPChanged, settingGroup);
}

void OnStartHPChanged(SliderNodeView nodeView)
{
    _startHP = nodeView.value;
    ...
}
```


### Resizable Text
The text cell will resized automatically base on its content
- `GenericNodeView AddResizableText(string text)`
- `GenericNodeView AddResizableText(string text, string icon)`
- `GenericNodeView AddResizableText(string text, Node parentNode)`
- `GenericNodeView AddResizableText(string text, string icon, Node parentNode)`
- `GenericNodeView AddResizableText(string text, string icon, string id, Node parentNode)`

```csharp
public AppInfoViewBuilder()
{
    ...

    Node node = CreateCategory("App and device info", "command");
    _infoNode = AddResizableText(AppAndDeviceInfo.FullInfos(), node);
}
```

### Add a command
If you don't need to handle each value changed, you can create a command to store data. After create the command data, you need to call `CacheVariableInfos` to analyze variable infos
- `AddCommandFields(Command command, Node parentNode)`

```csharp
class SearchData : Command
{
    public enum SearchType { Name, Tag, Component }
    public bool ignoreCase = true;
    public bool showHierarchy = true;
    public SearchType searchBy = SearchType.Name;
    public string keyword = string.Empty;
}

public SearchGameObjectViewBuilder()
{
    _searchData = new SearchData();
    _searchData.CacheVariableInfos<SearchData>();
    _detailViewBuilder = new GameObjectDetailViewBuilder();

    Node searchGroup = CreateCategories("Actions");
    AddCommandFields(_searchData, searchGroup);
    AddButton("Search", "search", Search, searchGroup);
}
```

If you just want to add a single variable from Command data, you can use these:
- `AddCommandField(Command command, string fieldName, string displayName)`
- `AddCommandField(Command command, string fieldName, string displayName, Node parentNode)`
- `AddCommandField(Command command, string fieldName, string displayName, string id, Node parentNode)`

```csharp
class ShareLogConfig : Command
{
    public bool infoEnable = true;
    public bool infoStacktraceEnable = true;
    public bool warningEnable = true;
    public bool warningStacktraceEnable = true;
    public bool errorEnable = true;
    public bool errorStacktraceEnable = true;
    public bool useCurrentFilter = false;
    public bool applicationAndDeviceInfos = true;
}

public ShareLogViewBuilder(List<LogInfo> filteredLogs)
{
    _shareConfig.CacheVariableInfos<ShareLogConfig>();
    ...
    AddCommandField(_shareConfig, "useCurrentFilter", "Use Current Filter");
    AddCommandField(_shareConfig, "applicationAndDeviceInfos", "Application and Device infos");
}
```

## Apply View
When you finish creating the tree, you need to call these functions to apply the view
- `Rebuild`: Rebuild the whole tree
- `RefreshUI`: Should be used only if there content of cell changed only, the tree has no structure changed

## Other functions
- `Node FindNodeById(string id)`: Find node by its id
- `RootNode GetRootNode()`: return _rootNode variable
- `public virtual void OnPrepareToShow()`: called before the view is shown
- `public virtual void OnPrepareToHide()`: called before the view is hidden

If you want to save the category state (expanded/collapsed), you can call this function after building the tree
`CategoryPlayerPrefs.LoadCategoryStates(_rootNode, ClassName);`

If you want to add color to category group just like Command and Setting View, call this function after building the tree
`NodeColor.AdjustIconColor(_rootNode);`