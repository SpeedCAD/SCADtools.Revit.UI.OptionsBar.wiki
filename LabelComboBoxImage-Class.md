### Description
Namespace: **SCADtools.Revit.UI**

This class is used to add an element that combines a **ComboBox** with a **Label** to the options bar. Allows incorporating images into its elements. Each item within the ComboBox can include both images and descriptive text.

### Example
The following example creates a LabelComboBoxImage.

**C#**
```c#
List<ComboBoxItemTextImage> comboBoxItemsTextImage = new List<ComboBoxItemTextImage>()
{
    new ComboBoxItemTextImage() { ItemTitle = "Rebar Shape : ", ItemText = "B1",
           ItemImage = new BitmapImage(new Uri("pack://application:,,,/OptionsBarSample;component/Images/B1.png", UriKind.Absolute)),
           IsVisibleImageCollapsed = true },
    new ComboBoxItemTextImage() { ItemTitle = "Rebar Shape : ", ItemText = "B2",
           ItemImage = new BitmapImage(new Uri("pack://application:,,,/OptionsBarSample;component/Images/B2.png", UriKind.Absolute)),
           IsVisibleImageCollapsed = true },
    new ComboBoxItemTextImage() { ItemTitle = "Rebar Shape : ", ItemText = "B3",
           ItemImage = new BitmapImage(new Uri("pack://application:,,,/OptionsBarSample;component/Images/B3.png", UriKind.Absolute)),
           IsVisibleImageCollapsed = true }
};
LabelComboBoxImage labelComboBoxImage = new LabelComboBoxImage()
{
    Label = "Diameter:",
    ItemsTextImage = comboBoxItemsTextImage,
    MarginLeft = 10,
    ComboBoxWidth = 52,
    ControlToolTip = new ControlToolTip()
    {
        Title = "Bar Diameter",
        Content = "Specifies the bar diameter.",
    }
};
```

### Constructors
| Name | Description |
|:-|:-|
| [LabelComboBoxImage()](LabelComboBoxImage-Class) | Initializes a new instance of the LabelComboBoxImage class. |

### Properties
| Name | Description |
|:-|:-|
| **ComboBoxControl** | Represents a native [ComboBox](https://learn.microsoft.com/en-us/dotnet/api/system.windows.controls.combobox?view=windowsdesktop-7.0) class. |
| [ComboBoxWidth](ComboBoxWidth-Property) | Gets or sets the width of the ComboBox. |
| [ControlToolTip](ControlToolTip-Class) | This class implements the standard tooltip. |
| [ItemsTextImage](ItemsTextImage-Property) | Gets or sets a collection used to generate the content of the [LabelComboBoxImage](LabelComboBoxImage). |
| [Label](Label-Property) | The user-visible text on the Label. |
| [MarginLeft](MarginLeft-Property) | Gets or sets the separation of the Control with some control that is to its left. |
| [ShowLabel](ShowLabel-Property) | Gets or sets the value indicating whether the label text is visible. |
| [SelectedIndex](SelectedIndex-Property) | Gets or sets the index of the first item in the current selection. |