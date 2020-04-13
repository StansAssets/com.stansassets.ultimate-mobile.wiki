The guide covers the Unity Ads advertisement platform set up.

### Installation

Expand the Unity Ads tab, and follow the installation instructions.

![Unity Ads](https://user-images.githubusercontent.com/63166821/79125882-8bff5b80-7da7-11ea-8717-7eb55301807f.jpg)

All you need to do is to download and install Unity Monetization SDK into your project. Once it's done you can fill the client settings.

### Settings

Feel free to fill setting using the Editor UI. See the screenshot below.

![Unity Ads2](https://user-images.githubusercontent.com/63166821/79125886-8dc91f00-7da7-11ea-8bbd-7fc1db5c2bc7.jpg)

In case you prefer to fill setting using scripting, you can also do this. Please see the code sample below:
```csharp
    using SA.CrossPlatform.Advertisement
    ...

    var settins = UM_UnityAdsSettings.Instance;
    var android = settins.AndroidIds;

    android.AppId = "2941900";
    android.BannerId = "banner";
    android.RewardedId = "video";
    android.NonRewardedId = "rewardedVideo";

    var ios = settins.IOSIds;
    ios.AppId = "2941899";
    ios.BannerId = "banner";
    ios.RewardedId = "video";
    ios.NonRewardedId = "rewardedVideo";
```