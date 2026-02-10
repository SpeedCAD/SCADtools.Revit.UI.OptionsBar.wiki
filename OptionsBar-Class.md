### Description
Namespace: **SCADtools.Revit.UI.OptionsBar**

This class represents a options bar that will be displayed in the native Revit options bar.

### Example
The following example creates a OptionsBar.

**C#**
```c#
OptionsBar optionsBar = new OptionsBar();
```

### Constructors
| Name | Description |
|:-|:-|
| [OptionsBar()](OptionsBar-Class) | Initializes a new instance of the OptionsBar class. |

### Properties
| Name | Description |
|:-|:-|
| [IsEnabled](IsEnabled-Property) | Gets or sets the value that indicates whether this OptionsBar is enabled. |

### Methods
| Name | Description |
|:-|:-|
| [Hide](Hide-Method) | Makes the custom options bar invisible in Revit. |
| [Show(string title, double left, Dock dock)](Show-Method-(title-left-dockStyle)) | Shows itself in the native Revit options bar. |
| [AddControl(UIElement control)](Show-Method-(content-left-dock)) | Adds a new control to the Options Bar and applies the current theme. |