This unified API will provide you with basic build info. See the example below:
```csharp
    using SA.CrossPlatform.App;
    ...
    UM_iBuildInfo buildInfo = UM_Build.Info;

    Debug.Log("buildInfo.Identifier: " + buildInfo.Identifier);
    Debug.Log("buildInfo.Version: " + buildInfo.Version);
```