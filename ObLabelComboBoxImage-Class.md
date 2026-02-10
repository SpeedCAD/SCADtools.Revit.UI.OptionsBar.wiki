### Description
Namespace: **SCADtools.Revit.UI.OptionsBar**

This class is used to add an element that combines a **ComboBox** with a **Label** to the options bar. Allows incorporating images into its elements. Each item within the ComboBox can include both images and descriptive text.

### Example
The following example creates a ObLabelComboBoxImage.

**C#**
```c#
ObLabelComboBoxImage labelComboBoxImage = new ObLabelComboBoxImage()
{
    ItemsTextImage = GetRebarImages(),

    ControlWidth = 220
};

private ObservableCollection<ComboBoxItemTextImage> GetRebarImages()
{
    string title = "Rebar Shape : ";
    string imageBaseUri = "pack://application:,,,/OptionsBarSample;component/Images/";

    string[] shapes = { "B1", "B2", "B3" };

    return new ObservableCollection<ComboBoxItemTextImage>(
        shapes.Select(shape => new ComboBoxItemTextImage
        {
            ItemTitle = title,
            ItemText = shape,
            ItemImage = new BitmapImage(
                new Uri($"{imageBaseUri}{shape}.png", UriKind.Absolute)),
            IsVisibleImageCollapsed = true
        })
    );
}
```

### Constructors
| Name | Description |
|:-|:-|
| [ObLabelComboBoxImage()](ObLabelComboBoxImage-Class) | Initializes a new instance of the ObLabelComboBoxImage class. |

### Properties
| Name | Description |
|:-|:-|
| [ControlWidth](ControlWidth-Property) | Gets or sets the width of the ComboBox. |
| [ObExpandedToolTip](ObExpandedToolTip-Class) | This class implements the standard tooltip. |
| [ItemsTextImage](ItemsTextImage-Property) | Gets or sets a collection used to generate the content of the [ObLabelComboBoxImage](ObLabelComboBoxImage-class). |
| [Label](Label-Property) | The user-visible text on the Label. |
| [MarginLeft](MarginLeft-Property) | Gets or sets the separation of the Control with some control that is to its left. |
| [ShowLabel](ShowLabel-Property) | Gets or sets the value indicating whether the label text is visible. |
| [SelectedIndex](SelectedIndex-Property) | Gets or sets the index of the selected item. |
| [SelectedItem](SelectedItem-Property) | Gets or sets the currently selected item. |