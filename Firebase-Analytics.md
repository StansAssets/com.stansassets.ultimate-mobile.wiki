A free and unlimited analytics solution. Analytics integrates across Firebase features and provides you with unlimited reporting for up to 500 distinct events that you can define using the Firebase SDK. Analytics reports help you understand clearly how your users behave, which enables you to make informed decisions regarding app marketing and performance optimizations.

**Note:** Plugin also provides an ability to use Firebase Analytics [directly](https://github.com/StansAssets/com.stansassets.ultimate-mobile/wiki/Analytics-(Firebase)).

### Installation

Assuming you do not have yet Firebase Analytics plugin in your project, when you expand the Firebase settings you will be prompted to download and install the Firebase Analytics plugin.

![Firebase Analytics](https://user-images.githubusercontent.com/63166821/79126675-10061300-7da9-11ea-9a78-562d243f70c1.jpg)

In case you sure that plugin is installed, but you till see the same UI, press the **Refresh** button. If that doesn't work as well, please [contact us](mailto:support@stansassets.com).

Once you will import the analytics plugin into your project, the Unified analytics module will be activated and ready to use, and you will also be able to modify some additional settings for the Firebase Analytics client.

![Firebase Analytics2](https://user-images.githubusercontent.com/63166821/79126680-11374000-7da9-11ea-9080-7d577aa4870b.jpg)

Those setting can also be provided via the code if you prefer, see the snippet below:
```csharp
    using SA.CrossPlatform;
    ...

    UM_Settings.Instance.Analytics.FirebaseClient.MinimumSessionDuration = 10;
    UM_Settings.Instance.Analytics.FirebaseClient.SessionTimeoutDuration = 30;
```
You may also need to do additional configuration for Firebase analytic in your project. Check out the [Official Firebase Documentation](https://firebase.google.com/docs/analytics/unity/start) for details.