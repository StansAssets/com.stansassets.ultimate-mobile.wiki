You can ask users to rate and review your app at appropriate times throughout the user experience. Make the request when users are most likely to feel satisfied with your app, such as when they’ve completed an action, level, or task. Make sure not to interrupt their activity.

See the example below:
```csharp
    SA.CrossPlatform.UI;
    ...

    UM_ReviewController.RequestReview();
```
You can't get the result of the review request, or find out how many stars user has given your app. The reason is, Apple & Google wants users to only do a fair review, and this is prohibited for app developers to give any kind of reward to users for a positive feedback.

The result will be a popup similar to the one on a picture below:

**iOS**

![Rate Us Dialog](https://user-images.githubusercontent.com/63166821/79121679-83eeee00-7d9e-11ea-971c-4d966318bab3.jpg)

**Android:**

![Rate Us Dialog2](https://user-images.githubusercontent.com/63166821/79121673-82252a80-7d9e-11ea-9ecf-6f54f751d1ec.jpg)

**Unity Editor:**

![Rate Us Dialog3](https://user-images.githubusercontent.com/63166821/79121678-83565780-7d9e-11ea-8f39-fa5411eed8e2.jpg)