Before you integrate in-app purchases for your game, you should complete your app setup for platforms are you going to use.

*   [<u>IOS In-App purchases Setup Guide</u>](https://unionassets.com/iosnative/manage-in-app-purchases-8)
*   [<u>WP8 In-App purchases Setup Guide</u>](https://unionassets.com/wp8-native/setup-224)
*   [<u>Android In-App purchases Setup Guide</u>](https://unionassets.com/android-native-plugin/setup-in-developer-console-87)

After you finish the platforms set up, add products info to the plugin settings.

_Windows -> Stan's Assets -> Ultimate Mobile -> Edit Settings_

For example, you have a non-consumable item "Coins Booster" in your game and you want it to be purchasable on iOS and Android platforms. Here is what you need to do:

1.  Add the product to your IOS app in iTunes, with the following id: **ios.booster.id**
2.  Add the product to the developer console, with the following id: **android.booster.id**

Then create this booster product in the UM plugin settings as displayed in the screenshot below:

![Setup](https://user-images.githubusercontent.com/63166821/79037785-c49f0980-7bdc-11ea-9818-6d35ae87478a.png)

As you can see, we created a product with id **booster.** We also specified IOS SKU for this product from iTunes and Android SKU from Google Play Console.

After the product is created inside the plugin settings, you may proceed to the [purchase implementation step](https://github.com/StansAssets/com.stansassets.ultimate-mobile/wiki/Coding-Guidelines).

**Note**: Do not forget to set Base64Key for android, if you are going to use purchases on the android platform.

**Note**: You do not have to provide the product SKU for the platform you will not use.

**Note**: The id you have specified in the **ProductId** field can be used to manage the product in the future.

**Note:** TheDefault Price will be retrieved from **InAppProductTemplate**, if a user starts the application with NO internet connection. In this case, the actual product price is not loaded, HOWEVER, the default price will be used instead. USD is used as a default currency.