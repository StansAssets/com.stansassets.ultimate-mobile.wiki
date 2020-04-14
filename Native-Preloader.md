The Native preloader feature gives you the ability to show nice looking native preloader, in case you need to lock the screen and show preloader to a user while you performing an operation in the background.

When you need to lock the screen, just call the [**LockScreen**](https://api.stansassets.com/ultimate-mobile/SA.CrossPlatform.UI.UM_Preloader.html#SA_CrossPlatform_UI_UM_Preloader_LockScreen) method:
```csharp
    using SA.CrossPlatform.UI;
    ...

    UM_Preloader.LockScreen();
```
When you are ready to unlock the screen for a user, just use the method:
```csharp
    using SA.CrossPlatform.UI;
    ...

    UM_Preloader.UnlockScreen();
```
Here is an example that will lock an app screen for 2 seconds:
```csharp
    using SA.CrossPlatform.UI;
    ...

    UM_Preloader.LockScreen();

    SA_Coroutine.WaitForSeconds(2f, () => {
        UM_Preloader.UnlockScreen();
    });
```
Here is how preloader will look like on different platforms:

**iOS**

![Native Preloader](https://user-images.githubusercontent.com/63166821/79121507-28246500-7d9e-11ea-963b-a5481e8eaaaa.jpg)

**Android**

![Native Preloader2](https://user-images.githubusercontent.com/63166821/79121510-29559200-7d9e-11ea-8a75-0fa723a2ace5.jpg)

**Unity Editor**

![Native Preloader3](https://user-images.githubusercontent.com/63166821/79121505-26f33800-7d9e-11ea-9998-cfc8bd57c935.jpg)