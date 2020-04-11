The Local Storage module was created to provide our access to the device local disk. The following article describes how to use an app local cache.

**What files can I save / load from app local cache?** - Any files you want.

**Are those files will be available on other user devices?** - No. Files you save locally are only available on the current device.

**Is it better to use Ultimate Mobile local cache API than standard Unity [Player Prefs](https://unionassets.com/redirect?url=https%3A%2F%2Fdocs.unity3d.com%2FScriptReference%2FPlayerPrefs.html)?** - It's a bit different, both systems are served the same purpose. But Player Prefs it's like a big Dictionary file. And all of your records are stored in the same file. With Ultimate Mobile local cache API each key is a different file. This means that Player Prefs suits better for saving small Key / Value records. But if you save big data files or images locally, you should do that with this API.

#### Save data

You can save simple strings (feets greater for big JSON files data), byte[] (feets for any file type) and textures. The code snippet bellow demonstrates how to save those data type to a local app storage
```csharp
    UM_Storage.Save ("TEST_KEY", "Some String");

    Texture2D image = GetTexture();
    UM_Storage.Save ("TEST_IMAGE_KEY", image);

    byte[] data = GetData();
    UM_Storage.Save ("TEST_DATA_KEY", data);
```
#### Load data

You can easily load any data you've saved earlier. See the code snippet bellow:
```csharp
    string val = UM_Storage.GetString ("TEST_KEY");
    Texture2D cachedImage = UM_Storage.GetTexture ("TEST_IMAGE_KEY");
    byte cachedData = UM_Storage.GetData ("TEST_DATA_KEY");
```