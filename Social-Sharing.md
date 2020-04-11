Plugin contains the Cross-platform native platform sharing API implementation.

**Advantages:**

*   You do not need to create any social app on Facebook or Twitter website
*   You do not need to prompt user to authenticate with your app with requested permissions before you can use API
*   User will not leave your app for Twitter authentication.
*   Posting looks natively for a platform

**Disadvantages**

*   You can only prompt user to post messages / images to twitter.
*   You will not know or be able to respond if the users cancels their post from the native app.

If you are looking for OAuth Twitter or Facebook API, please have a look at [<u>Mobile Social Plugin</u>](/redirect?url=https%3A%2F%2Fwww.assetstore.unity3d.com%2Fen%2F%23%21%2Fcontent%2F15066)

#### Posting to Twitter
```csharp
    UM_ShareUtility.TwitterShare("This is my text to share");
    UM_ShareUtility.TwitterShare("This is my text to share", ImageToShare);
```
Result of this API calls would be similar to screenshot below:

![Twitter](https://user-images.githubusercontent.com/63166821/79039156-ff5a6f00-7be7-11ea-9a26-9c9749a77930.png)
![Twitter2](https://user-images.githubusercontent.com/63166821/79039157-008b9c00-7be8-11ea-8634-6b85013a75ed.png)

#### Posting to Facebook
```csharp
    UM_ShareUtility.FacebookShare("This is my text to share");
    UM_ShareUtility.FacebookShare("This is my text to share", ImageToShare);
```
Result of this API calls would be similar to the screenshot below:

![Facebook](https://user-images.githubusercontent.com/63166821/79039102-9a067e00-7be7-11ea-9de6-d5f0724d39ce.png)
![Facebook2](https://user-images.githubusercontent.com/63166821/79039104-9b37ab00-7be7-11ea-8f03-0c55bc3cc916.png)

#### Sharing Media
```csharp
    UM_ShareUtility.ShareMedia("This is my text to share");
    UM_ShareUtility.ShareMedia("This is my text to share", ImageToShare);
```
Result of this API calls would be similar to the screenshot below:

![Default Sharing Dialog](https://user-images.githubusercontent.com/63166821/79039239-90c9e100-7be8-11ea-8318-739c2e8e8684.png)
![Default Sharing Dialog2](https://user-images.githubusercontent.com/63166821/79039240-91fb0e00-7be8-11ea-8b31-242a00692036.jpg)

#### Sending E-mail:

Send an e-mail API is a bit different because it gives us the possibility to add recipients.
```csharp
    UM_ShareUtility.SendMail( "My E-mail Subject", "This is my text to share", "mail1@gmail.com, mail2@gmail.com", textureForPost);
```
**Note**: You can also use HTML format for your e-mail. See the example below:
```csharp
    UM_ShareUtility.SendMail( "My E-mail Subject", "This is my text to share <br> <strong> html text </strong>", "mail1@gmail.com, mail2@gmail.com", textureForPost);
```