The camera and gallery API allow you to read images from camera and gallery, and save an image from your app to the device gallery.

**Saving** [<u>Texture2D</u>](/redirect?url=http%3A%2F%2Fdocs.unity3d.com%2FScriptReference%2FTexture2D.html) **to the gallery.**

Note: Texture Should be marked as [<u>readable</u>](/redirect?url=http%3A%2F%2Fdocs.unity3d.com%2FScriptReference%2FTextureImporter-isReadable.html).
```csharp
    UM_Camera.instance.SaveImageToGalalry(hello_texture);
```
or you can save the app screenshot using
```csharp
    UM_Camera.instance.SaveScreenshotToGallery();
```
The example how to listen for image save event:
```csharp
    UM_Camera.instance.OnImageSaved += OnImageSaved;
    UM_Camera.instance.SaveScreenshotToGallery();

    void OnImageSaved (UM_ImageSaveResult result) {
           if(result.IsSucceeded) {
               //no image path for IOS
               new MobileNativeMessage("Image Saved", result.imagePath);
           } else {
               new MobileNativeMessage("Failed", "Image Save Failed");
           }
    }
```
**Getting** [<u>Texture2D</u>](/redirect?url=http%3A%2F%2Fdocs.unity3d.com%2FScriptReference%2FTexture2D.html) **from Camera or Gallery.**

Subscribe to the image load event:
```csharp
    UM_Camera.instance.OnImagePicked += OnImage;
```
Then retrieve the image with
```csharp
    UM_Camera.instance.GetImageFromGallery();
```
or
```csharp
    UM_Camera.instance.GetImageFromCamera();
```
Example if data retrieving when **OnImage** action fired
```csharp
    private void OnImage (UM_ImagePickResult result) {
           if(result.IsSucceeded) {
               darawTexgture = result.image;
           }
           UM_Camera.instance.OnImagePicked -= OnImage;
    }
```
**Note**: Managing multiple full-sized images can be tricky with limited memory. If you find your application running out of memory after displaying just a few images, you can dramatically reduce the amount of dynamic heap used by expanding the JPEG into a memory, by setting low max image size. This settings with the other Gallery settings can be found under the “Camera And Gallery” menu in the Ultimate Mobile Plugins Settings.

_Window → Ultimate Mobile → Edit Settings_

![Camera and Gallery](https://user-images.githubusercontent.com/63166821/79039469-18fcb600-7bea-11ea-9c24-130dd08a2477.png)

**Warning**: After you are done with using loaded texture (for example user going to load another one instead) do not forget to destroy with the Unity [Destroy](/redirect?url=http%3A%2F%2FObject.Destroy) method it as in the code snippet below, or it may cause memory leak.
```csharp
    Texture2D myOldTexture;
    Destroy(myOldTexture);
```