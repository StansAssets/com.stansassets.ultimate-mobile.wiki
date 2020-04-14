You may use BadgeNumber property if you want to set the badge counter for your app similar to the image below:

![ApplicationIcon Badge Number](https://user-images.githubusercontent.com/63166821/79124827-cff16100-7da5-11ea-9e9d-0211c262b7e5.jpg)

When the number in this property is 0, the system does not display a badge. When the number is greater than 0, the system displays the badge with the specified number.

See the example below:
```csharp
    using SA.CrossPlatform.Notifications;
    ...

    var client = UM_NotificationCenter.Client;
    var content = new UM_Notification();

    content.SetTitle("Title");
    content.SetBody("Body message");
    content.SetSmallIconName("myIcon.png");
    content.SetSoundName("mySound.wav");
    content.SetBadgeNumber(2);
```
## Platforms

On Andoird If you want more advanced control for the notification badges, consider using Android API directly:

https://github.com/StansAssets/com.stansassets.android-native/wiki/ApplicationIcon-Badge-Number

On iOS you may also control application badges number directly:

https://github.com/StansAssets/com.stansassets.ios-native/wiki/ApplicationIcon-Badge-Number