If you have added new variable in _Constants.xaml_, it is possible to edit them easily by users with the extension.

## Type variables available
* Boolean
* String
* Double
* Int
* Color
* SolidColorBrush
* LinearGradientBrush
* Visibility
* VerticalAlignment
* HorizontalAlignment

## Information
For Double & Int type, it's possible to define a minimum & maximum value with syntax:
```
Constants:
  - DetailPanelOpacity(10,20): Details Panels Opacity
  - DetailPanelLessOpacity(10,20)
```


## Integrate in new file _thememodifier.yaml_ in same folder that _theme.yaml_
To allow editing of your variables, you must add the key.
![](https://i.imgur.com/Vxx5nER.png?1)

## Title
If the variable does not exist in _Constants.xaml_, it will become a title.
![](https://i.imgur.com/FAO39k4.png)

