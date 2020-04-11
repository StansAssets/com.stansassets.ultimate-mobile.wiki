**Refactor:**

Flash Like event system now uses its own namespace: UnionAssets.FLE

This means that you can get errors after updating the plugin, if you get erros like:
```csharp
    The type or namespace name `CEvent' could not be found. 
    The type or namespace name `EventDispatcher' could not be found. 
    The type or namespace name `EventDispatcher' could not be found. 
    The type or namespace name `BaseEvent' could not be found. 
    The type or namespace name `IDispatcher' could not be found. 
```
Simply add
```csharp
    using UnionAssets.FLE;
```
To your scipt wich throws such error.