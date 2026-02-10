### Description
Namespace: **SCADtools.Revit.UI.OptionsBar**

This class is used to add an element that combines a **Checkbox** with a **Label** to the options bar.

### Example
The following example creates a ObLabelCheckBox.

**C#**
```c#
LabelCheckBox ObLabelCheckBox = new ObLabelCheckBox("Lock")
{
    MarginLeft = 10
};
```

### Constructors
| Name | Description |
|:-|:-|
| [ObLabelCheckBox()](ObLabelCheckBox-Class) | Initializes a new instance of the ObLabelCheckBox class. |

### Properties
| Name | Description |
|:-|:-|
| [ObExpandedToolTip](ObExpandedToolTip-Class) | This class implements the standard tooltip. |
| [EnabledElements](EnabledElements-Property) | Gets or sets a list of UIElement objects that can be dynamically enabled or disabled based on the state of the IsChecked property. |
| [IsChecked](IsChecked-Property) | Gets or sets whether the CheckBox is checked. |
| [Label](Label-Property) | The user-visible text on the Label. |
| [MarginLeft](MarginLeft-Property) | Gets or sets the separation of the Control with some control that is to its left. |