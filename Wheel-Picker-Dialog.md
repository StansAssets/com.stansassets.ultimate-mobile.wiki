The [`UM_WheelPickerDialog`](https://api.stansassets.com/ultimate-mobile/SA.CrossPlatform.UI.UM_WheelPickerDialog.html) is a simple dialog containing native `NumberPicker` for Android and `UIPickerView` for iOS. This component allows your app user to pick any data from wheel picker that you want.
```csharp
using SA.CrossPlatform.UI;
```
First al all you need to set data for our picker and then create a new instance of it:
```csharp
var values = new List{"Test 1", "Test 2", "Test 3"};
var picker = new UM_WheelPickerDialog(values);
```
You can also define the default value if you need it.
For example, if you want "Test 3" preselected as the default value:
```csharp
var picker = new UM_WheelPickerDialog(values, 2);
```

Then just call [`Show()`](https://api.stansassets.com/ultimate-mobile/SA.CrossPlatform.UI.UM_WheelPickerDialog.html#SA_CrossPlatform_UI_UM_WheelPickerDialog_Show_Action_SA_CrossPlatform_UI_UM_WheelPickerResult__) to show your picker:
```csharp
picker.Show(result => 
{
    if(result.IsSucceeded)
    {
        // result.Value return picked value.
        Debug.Log("User picked - " + result.Value);
    }
    else
    {
        Debug.Log("Failed to pick value - " + result.Error.FullMessage);
    }
});
```
Also, you can look on native wheel pickers here for [iOS](https://github.com/StansAssets/com.stansassets.ios-native/wiki/Wheel-Picker-Dialog) and for [Android](https://github.com/StansAssets/com.stansassets.android-native/wiki/Wheel-Picker-Dialog).