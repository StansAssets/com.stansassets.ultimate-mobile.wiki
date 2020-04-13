The guide covers the Google AdMob advertisement platform set up.

### Installation

Expand the Google AdMob tab, and follow the installation instructions. Let's also described the whole process step by step here.

#### Admob Plugin

Assuming you do not have yet Google Admob plugin in your project, when you expand the AdMob settings you will be prompted to download and install the Google AdMob plugin.

![Google AdMob](https://user-images.githubusercontent.com/63166821/79126007-c7018f00-7da7-11ea-972a-f5929e4e1aca.jpg)

In case you sure that plugin is installed, but you till see the same UI, press the **Refresh** button. If that doesn't work as well, please [contact us](mailto:support@stansassets.com).

#### Ultimate Admob Add-on

Once the Google AdMob plugin is detected, the system will ask you to download Ultimate Mobile Addon.

![Google AdMob2](https://user-images.githubusercontent.com/63166821/79126008-c79a2580-7da7-11ea-9606-418f33e51bb2.jpg)

There are a few reasons why you need to download an additional package.

1.  I want an initial package to be as clean as possible
2.  The code in add-on is based on 3-rd party SDK. Google Admob in this case.
3.  I can't keep those scripts inside [Plugins](/redirect?url=https%3A%2F%2Fdocs.unity3d.com%2FManual%2FSpecialFolders.html) folder, so Addon has to be located outside of the [Plugins](/redirect?url=https%3A%2F%2Fdocs.unity3d.com%2FManual%2FSpecialFolders.html) folder.

[Download an Add-on using this URL.](/redirect?url=https%3A%2F%2Fwww.dropbox.com%2Fs%2Fe3lkqyetumf7ebf%2Fum_addon.unitypackage%3Fdl%3D0)

Please note that you only need a **GoogleMobileAdsClient** addon.

![Google AdMob3](https://user-images.githubusercontent.com/63166821/79126002-c49f3500-7da7-11ea-8e3c-59c140da6a82.jpg)

Once Admob Client addon is installed you may proceed to fill the plugin client settings.

### Settings

Feel free to fill setting using the Editor UI. See the screenshot below.

![Google AdMob4](https://user-images.githubusercontent.com/63166821/79126003-c5d06200-7da7-11ea-84c0-1f4810ea9e88.jpg)

In case you prefer to fill setting using scripting, you can also do this. Please see the code sample below:
```csharp
    using SA.CrossPlatform.Advertisement
    ...

    var settins = UM_GoogleAdsSettings.Instance;
    var android = settins.AndroidIds;

    android.AppId = "ca-app-pub-6101605888755494~6591356173";
    android.BannerId = "ca-app-pub-6101605888755494/8666994797";
    android.RewardedId = "ca-app-pub-6101605888755494/4727749786";
    android.NonRewardedId = "ca-app-pub-6101605888755494/6084105626";

    var ios = settins.IOSIds;
    ios.AppId = "ca-app-pub-6101605888755494~3384895876";
    ios.BannerId = "ca-app-pub-6101605888755494/5025280606";
    ios.RewardedId = "ca-app-pub-6101605888755494/7756628990";
    ios.NonRewardedId = "ca-app-pub-6101605888755494/2207545572";
```
**Note:** Please note **NonRewarded** ads type stands for **Interstitial** Admob ads type.

### Consent from European Users

Under the Google [EU User Consent Policy](/redirect?url=https%3A%2F%2Fwww.google.com%2Fabout%2Fcompany%2Fconsentstaging.html), you must make certain disclosures to your users in the European Economic Area (EEA) and obtain their consent to use cookies or other local storage, where legally required, and to use personal data (such as AdID) to serve ads. This policy reflects the requirements of the EU ePrivacy Directive and the General Data Protection Regulation (GDPR).

Ads served by Google can be categorized as personalized or non-personalized, both requiring consent from users in the EEA. By default, ad requests to Google serve personalized ads, with ad selection based on the user's previously collected data. Google also supports configuring ad requests to serve non-personalized ads. [Learn more about personalized and non-personalized ads](/redirect?url=https%3A%2F%2Fsupport.google.com%2Fadmob%2Fanswer%2F7676680).

If a user has consented to receive only non-personalized ads, you can configure an `AdRequest` object with settings UI:

![Google AdMob5](https://user-images.githubusercontent.com/63166821/79126004-c668f880-7da7-11ea-9c19-721e018ad068.jpg)

Or using C#
```csharp
    using SA.CrossPlatform.Advertisement
    ...

    var settins = UM_GoogleAdsSettings.Instance;
    settins.NPA = false;
```