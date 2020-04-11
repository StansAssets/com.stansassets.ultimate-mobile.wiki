The best practice is to start the sign-in flow right after the application start.

All you need to do is to call the **Connect** function:
```csharp
    UM_GameServiceManager.instance.Connect();
```
![](http://d19oqafiwfkr0c.cloudfront.net/content-image/original-6c914042-556504be33d96.gif)![](http://d19oqafiwfkr0c.cloudfront.net/content-image/original-a195c85a-556504be3d17a.gif)

The following code snippet shows how you can subscribe for the connect / disconnect actions:
```csharp
    UM_GameServiceManager.OnPlayerConnected += OnPlayerConnected;
    UM_GameServiceManager.OnPlayerDisconnected += OnPlayerDisconnected;

    private void OnPlayerConnected() {
    	Debug.Log("Player Connected");
    }

    private void OnPlayerDisconnected() {
    	Debug.Log("Player Disconnected");
    }
```
You can always find out the current connection state with the **ConnectionSate** property.
```csharp
    UM_GameServiceManager.instance.ConnectionSate
```
![](http://d19oqafiwfkr0c.cloudfront.net/content-image/original-1b1010bd-556504be45f98.gif)![](http://d19oqafiwfkr0c.cloudfront.net/content-image/original-9e1a60eb-556504be61dbe.gif)

You may also use **Disconnect** method if you want to disconnect from the Game Service.
```csharp
    UM_GameServiceManager.instance.Disconnect();
```
**Note**: The Method does nothing on the IOS platform due to the Game Center API guidelines.

The code snippet below shows how to check if a player is currently connected to the game service.
```csharp
    if(UM_GameServiceManager.instance.ConnectionSate == UM_ConnectionState.CONNECTED) 
```
![](http://d19oqafiwfkr0c.cloudfront.net/content-image/original-1ba2f30f-556504be6b069.gif)![](http://d19oqafiwfkr0c.cloudfront.net/content-image/original-385f70b4-556504be74d6d.gif)

Available connection states:
```csharp
    public enum UM_ConnectionState  {
    	UNDEFINED,
    	CONNECTING,
    	CONNECTED,
    	DISCONNECTED
    }
```
![](http://d19oqafiwfkr0c.cloudfront.net/content-image/original-05f6027b-556504be7ff3b.gif)![](http://d19oqafiwfkr0c.cloudfront.net/content-image/original-6ab24ed7-556504be89b65.gif)

After a player is successfully connected, you may use **player's** properties to retrieve information about a current player. The code snippet below shows how to display player's name, id and avatar with Unity GUI:
```csharp
    if(UM_GameServiceManager.instance.player != null) {
    	GUI.Label(new Rect(100, 10, Screen.width, 40), "ID: " + UM_GameServiceManager.instance.player.PlayerId);
    	GUI.Label(new Rect(100, 20, Screen.width, 40), "Name: " +  UM_GameServiceManager.instance.player.Name);
    	if(UM_GameServiceManager.instance.player.Avatar != null) {
    		GUI.DrawTexture(new Rect(10, 10, 75, 75), UM_GameServiceManager.instance.player.Avatar);
    	}
    }
```
![](http://d19oqafiwfkr0c.cloudfront.net/content-image/original-549c9184-556504be93ccc.gif)![](http://d19oqafiwfkr0c.cloudfront.net/content-image/original-9ec02565-556504be9df39.gif)

The player property is represented as **GameServicePlayerTemplate** object.
```csharp
    public class GameServicePlayerTemplate  {
        public string PlayerId {get;}
        public string Name {get;}
        public Texture2D Avatar {get;}
        public GameCenterPlayerTemplate GameCenterPlayer {get;}
        public GooglePlayerTemplate GooglePlayPlayer {get;}
    }

    public class GameCenterPlayerTemplate {
        public string playerId {get;}
    	public string alias {get;}
    	public string displayName {get;} 
    	public Texture2D avatar {get;}
    }

    public class GooglePlayerTemplate {
        public string playerId {get;}
    	public string name {get;}
    	public bool hasIconImage {get;}
    	public bool hasHiResImage {get;}
    	public string iconImageUrl {get;}
    	public string hiResImageUrl {get;}
    	public Texture2D icon {get;}
    	public Texture2D image {get;}
    }
```
![](http://d19oqafiwfkr0c.cloudfront.net/content-image/original-60f5c850-556504beaa92e.gif)![](http://d19oqafiwfkr0c.cloudfront.net/content-image/original-53641c8a-556504beb68ec.gif)

The full API use example can be found under the **UM_GameServiceBasics** example scene.