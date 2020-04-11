As an alternative, you can show a standard sharing dialogue box, and let the user decide where to post on his own. The sharing dialogue will look similar to the screenshots below:

![Default Sharing Dialog](https://user-images.githubusercontent.com/63166821/79039239-90c9e100-7be8-11ea-8318-739c2e8e8684.png)
![Default Sharing Dialog2](https://user-images.githubusercontent.com/63166821/79039240-91fb0e00-7be8-11ea-8b31-242a00692036.jpg)

API calls example are posted bellow:
```csharp
    UM_ShareUtility.ShareMedia("This is my text to share");
    UM_ShareUtility.ShareMedia("This is my text to share", ImageToShare);
```