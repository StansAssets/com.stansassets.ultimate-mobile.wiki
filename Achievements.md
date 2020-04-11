First of all, make sure that you have filled achievements info under the plugin editor settings.

_Windows → Ultimate Mobile → Edit Settings_

![Achievements](https://user-images.githubusercontent.com/63166821/79038063-23658280-7bdf-11ea-97b2-a4dd310f9c35.png)

Show achievements UI by using the method below:
```csharp

    UM_GameServiceManager.instance.ShowAchievementsUI();
```
![](http://d19oqafiwfkr0c.cloudfront.net/content-image/original-0bfd0363-556504bf00917.gif)<span>![](http://d19oqafiwfkr0c.cloudfront.net/content-image/original-b3938416-556504bf0bc40.gif "Click and drag to move")</span></div>

The Achievement progress can be reported with following methods:  

```csharp
    UM_GameServiceManager.instance.UnlockAchievement(TEST_ACHIEVEMENT_1_ID);

    //Or for incremental Achievement
    UM_GameServiceManager.instance.IncrementAchievement(TEST_ACHIEVEMENT_2_ID, 20f);
```
![](http://d19oqafiwfkr0c.cloudfront.net/content-image/original-d21ea61e-556504bf171b4.gif)<span>![](http://d19oqafiwfkr0c.cloudfront.net/content-image/original-acd95929-556504bf1fe09.gif "Click and drag to move")</span></div>

In IOS there are no such things as incremental achievements, every achievement has percentage of completions from 0 to 100\. But in Android we can specify the exact number of steps which the achievement has. And the Android Play Service UI will show the percentage which depends on the current steps to completed steps ratio. Since **UM_GameServiceManager** is supposed to be the cross-platform solution, it will work the same as IOS achievements. It means that you need to set the completed percentage of achievements, and UM_GameServiceManager will calculate required completed step quantity from android automatically. The following snippet will show the implementation of **IncrementAchievement** method inside **UM_GameServiceManager**.
```csharp
    public void IncrementAchievement(string id,  float percentages) {
        IncrementAchievement(UltimateMobileSettings.Instance.GetAchievementById(id), percentages);
    }

    public void IncrementAchievement(UM_Achievement achievement, float percentages) {
        switch(Application.platform) {
        case RuntimePlatform.IPhonePlayer:
            GameCenterManager.submitAchievement(percentages, achievement.IOSId);
            break;
        case RuntimePlatform.Android:

            GPAchievement a = GooglePlayManager.instance.GetAchievement(achievement.AndroidId);
            if(a != null) {
                if(a.type == GPAchievementType.TYPE_INCREMENTAL) {
                    int steps = Mathf.CeilToInt((a.totalSteps / 100f) * percentages);
                    GooglePlayManager.instance.IncrementAchievementById(achievement.AndroidId, steps);
                } else {
                    GooglePlayManager.instance.UnlockAchievementById(achievement.AndroidId);
                }
            }
            break;
        }
    }
```
The current Achievement progress can be retrieved with the following functions:

```csharp
    public float GetAchievementProgress(string id)
    public float GetAchievementProgress(UM_Achievement achievement)
```
![](http://d19oqafiwfkr0c.cloudfront.net/content-image/original-65a8f2dc-556504bf28d52.gif)![](http://d19oqafiwfkr0c.cloudfront.net/content-image/original-050e693a-556504bf58f10.gif "Click and drag to move")

You can use **UM_Achievement** object from the plugin settings.

```csharp
    public class UM_Achievement  {
    	public string id {get;}

    	public bool IsIncremental {get;}
    	public string IOSId {get;}
    	public string AndroidId {get;}

    }
```
![](http://d19oqafiwfkr0c.cloudfront.net/content-image/original-02f7612a-556504bf636b2.gif)<span>![](http://d19oqafiwfkr0c.cloudfront.net/content-image/original-8f8120ae-556504bf6daf6.gif "Click and drag to move")</span></div>

The **UM_Achievement** object is stored in plugin settings and can be obtained with the help of following methods:

```csharp
    public UM_Achievement GetAchievementById(string id)
    public UM_Achievement GetAchievementByIOSId(string id)
    public UM_Achievement GetAchievementByAndroidId(string id)
```
![](http://d19oqafiwfkr0c.cloudfront.net/content-image/original-1f001ff4-556504bf78b54.gif)![](http://d19oqafiwfkr0c.cloudfront.net/content-image/original-ba11ee39-556504bf8461c.gif "Click and drag to move")

Example:

```csharp
    UM_Achievement achievement = UltimateMobileSettings.Instance.GetAchievementById("my_achievement_id")
```
![](http://d19oqafiwfkr0c.cloudfront.net/content-image/original-15a3c4e1-556504bf8e9dc.gif)![](http://d19oqafiwfkr0c.cloudfront.net/content-image/original-03dfb515-556504bfa205d.gif "Click and drag to move")

You can also reset player's achievements progress for testing purposes:

```csharp
    UM_GameServiceManager.instance.ResetAchievements();
```
![](http://d19oqafiwfkr0c.cloudfront.net/content-image/original-3af4384b-556504bfad159.gif)![](http://d19oqafiwfkr0c.cloudfront.net/content-image/original-fa253cf8-556504bfc9641.gif "Click and drag to move")

The full API use example can be founded under the **UM_GameServiceBasics** example scene.