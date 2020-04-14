Your main control hub is the plugin editor UI. It contains verity of different settings, documentation links, and helper script to get you started with the certain feature as fast and as easy as possible. It's also giving and the ability to enable certain modules and API's.

There reason why we giving and the ability to enable/disable certain modules is because we know that as a good developer you want to keep your project as clean as possible. That's why you can and should enable only features (API's) you are going to use in your project. You may also notice that some features are enabled but default cannot be disabled. The reason for this - if the Ultimate Mobile does not give the ability to disable certain feature it means that there is no point of disabling it since it based on frameworks and API's that are provided by Unity / iOS / Android, by default, so disabling a feature will not save anything for you. For example, you may notice that [Camera API](https://github.com/StansAssets/com.stansassets.ultimate-mobile/wiki/Camera-API) can't be disabled on iOS but can be disabled on Android. The reason is, that **iOS** part is based on [UIKit](https://github.com/StansAssets/com.stansassets.ios-native/wiki#ui-kit) framework that is available by default & required by Unity.

Current native project requirements are always reflected in the [summary tab.](https://github.com/StansAssets/com.stansassets.ultimate-mobile/wiki/Summary-Tab) Please note that all requirements displayed in the tab will be configurated an applied to a project automatically, no manual actions required.

Open UI using top bar menu Stan's Assets -> Cross-Platform -> Services. You will see the UI similar to the one a screenshot.

![Plugin Editor UI](https://user-images.githubusercontent.com/63166821/79078479-590a8880-7d11-11ea-9465-65d5f2e24726.jpg)

#### #1 Current Plugin UI

The tab bar of the plugin will allow you to switch between plugins UI without opening plugin windows. For example, if you switch to the iOS tab, you'll see the same [IOS Native Pro](https://github.com/StansAssets/com.stansassets.ios-native/wiki/How-to-use-IOS-Native-Pro) services UI. And if you will switch to Android, the [Android Native Plugin UI](https://github.com/StansAssets/com.stansassets.android-native/wiki/How-to-use-Android-Native-Pro) will be displayed in the same window.

#### #2 Supported & Active Platforms

The Ultimate Mobile plugin does not provide services by itself, but it provides the cross-platform API for verities of different services provided by another plugin. For example, on the picture, you'll see that In-App Purchasing service is provided for **iOS** & **Android**, and **Android** platform is currently enabled, when **iOS**platform is disabled.

#### #3 Available Service

The name and status if the available service. The labels clickable. Click on a label to go to the service page.

#### #4 Guides & Features

Every service has an expandable caret button. Click on it, and you'll see a list of guides and feature related to the selected service. You can click on any guide name, it will redirect to the related article.

## Service Page

If you'll click on the Game Service label (see the screenshot above) you'll be redirected to service page. The real plugin UI may differ from what you'll see on the screenshot since the plugin is constantly progressing. But I am sure this is enough to get the idea. So here is what you see to when you click it:

![Plugin Editor UI2](https://user-images.githubusercontent.com/63166821/79078481-5a3bb580-7d11-11ea-96ee-849f30aa0bc7.jpg)

#### #1 Service Info

The selected service title + shot description, of why you may want to use this service API in your game.

#### #2 Guides

List of guides and feature links related to the selected service. Click on any you are interested in, and you will be redirected to the related article.

#### #3 Plugins

List of plugins with status for different platforms the service is based on. You Can click on the plugin name, and you will be redirected to the plugin page where you can enable and set up selected service for the selected platform. For example, if you will click on Android (Google Play) you will be redirected to the [Android Native plugin Play Services page](https://github.com/StansAssets/com.stansassets.android-native/wiki/Getting-Started).

#### #4 Additional Settings

Additional Settings block that following after Plugins block, will contain additional settings/information for the selected service. Not all services will have an additional settings block. In most cases it's enough to just enable the platform you need, and then you good to go with the unified API.