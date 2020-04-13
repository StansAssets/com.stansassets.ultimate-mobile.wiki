The main entry point for the Application APIs. Provides APIs and interfaces to access the Application services functionality.

### Send To Background

Will send an application to background. The method can be used to emulate pressing a Home button.
```csharp
    using SA.CrossPlatform.App;
    ...

    UM_Application.SendToBackground();
```