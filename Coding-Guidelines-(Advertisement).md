First of all, you need to initialize an ad manager. Best practise is to do this on your app start.
```csharp
    UM_AdManager.Init(); 
```
### Banners

Banner ads use a small portion of the screen to entice users to "click through" to a richer, full-screen experience such as a website or an app store page.

Following code snipped shows how simple you can create a banner view in your app.
```csharp
    int bannerId = UM_AdManager.CreateAdBanner(TextAnchor.UpperLeft);
```
The banner can be anchored using the [TextAnchor](/redirect?url=http%3A%2F%2Fdocs.unity3d.com%2FScriptReference%2FTextAnchor.html) Unity class.

The **bannerId** returned by **CreateAdBanner** method, can be used in order to control created banner instance with the following methods:
```csharp
    UM_AdManager.HideBanner(bannerId1);
    UM_AdManager.ShowBanner(bannerId1);
    UM_AdManager.RefreshBanner(bannerId1);
    UM_AdManager.DestroyBanner(bannerId1);
```
or checking banner states:
```csharp
    UM_AdManager.IsBannerLoaded(bannerId1)
    UM_AdManager.IsBannerOnScreen(bannerId1)
```
### Interstitial

Starting interstitial ad is fairly simple, all you have to do is to call:
```csharp
    UM_AdManager.StartInterstitialAd();
```
it will initialize an interstitial request and an interstitial will show up as soon as it’s loaded.

In order to implement more advanced interstitial ad managing, you may use the following methods:
```csharp
    UM_AdManager.LoadInterstitialAd();
    UM_AdManager.ShowInterstitialAd();
```
and events
```csharp
    public static event Action OnInterstitialLoaded 
    public static event Action OnInterstitialLoadFail
    public static event Action OnInterstitialClosed
```
Implementation example can be found below:
```csharp
    void Awake() {

    	//subscribing to the Interstitial events
    	UM_AdManager.OnInterstitialLoaded += HandleOnInterstitialLoaded;
    	UM_AdManager.OnInterstitialLoadFail += HandleOnInterstitialLoadFail;
    	UM_AdManager.OnInterstitialClosed += HandleOnInterstitialClosed;

    	//pre-loading Interstitial content
    	UM_AdManager.LoadInterstitialAd();
    }

    void HandleOnInterstitialClosed () {
    	Debug.Log ("Interstitial Ad was closed");
    	UM_AdManager.ResetActions();
    }

    void HandleOnInterstitialLoadFail () {
    	Debug.Log ("Interstitial is failed to load");
    	UM_AdManager.ResetActions();
    }

    void HandleOnInterstitialLoaded () {
    	Debug.Log ("Interstitial ad content ready");

    	//Content was loaded, we can now show the Interstitial ad.
    	UM_AdManager.ShowInterstitialAd();
    }
```
Full use example can be found at **UM_AdExample.cs** script.