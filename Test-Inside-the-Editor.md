You can test your implementation while you are inside the Unity Editor environment. The Ultimate Mobile API will emulate native services responses. Responses all always be successful.

**Note:** Product list inside an editor will be chosen based on the current editor build target, and will be same as [configured for the platform](https://github.com/StansAssets/com.stansassets.ultimate-mobile/wiki/Connecting-to-The-Service#define-your-in-app-products).

There some additional thins you may configure for an editor testing.

#### Restore Purchases

When you try to [Restore completed transactions](https://github.com/StansAssets/com.stansassets.ultimate-mobile/wiki/Purchase-flow#restore-completed-transactions), all non-consumable products will be restored. However, you may add specific products id's you want to be restored, using the Editor testing section.

![Test Inside the Editor](https://user-images.githubusercontent.com/63166821/79122089-8867d680-7d9f-11ea-8e0e-9fd4a45725d1.jpg)

If 1 or more ids are specified, instead of restoring all the non-consumable products, Editor emulator will look if there are non-consumable products with matching ids are [<span>configured</span> for a current platform](https://github.com/StansAssets/com.stansassets.ultimate-mobile/wiki/Connecting-to-The-Service#define-your-in-app-products). Only matched products will be restored.