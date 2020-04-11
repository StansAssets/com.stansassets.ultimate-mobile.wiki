Setup

First of all, make sure that you have filled the leaderboards info under the plugin editor settings.

_Windows → Ultimate Mobile → Edit Settings_

![Leaderboards](https://user-images.githubusercontent.com/63166821/79038876-9b36ab80-7be5-11ea-8ef8-388012bbbc9c.png)

Showing default UI

After the player is successfully connected to the Game Service, you can use leaderboards API.

You can show leaderboards UI with **ShowLeaderBoardsUI** method
```csharp
    UM_GameServiceManager.Instance.ShowLeaderBoardsUI();
```
Or you can also show the default UI for the specific leaderboard, as showed with the code snippet below.

**Note**: you should pass the Id, you have specified in the plugin settings.
```csharp
    string leaderBoard_Id = "LeadrBoardSample_1";
    UM_GameServiceManager.Instance.ShowLeaderBoardUI(leaderBoard_Id);
```
Score reporting.

You can report new high score using **SubmitScore** method. As soon as the score is reported, you will get **ActionScoreSubmitted** action fired with the [UM_LeaderboardResult](https://github.com/StansAssets/com.stansassets.ultimate-mobile/wiki/Leaderboards#um_leaderboardresult) inside. See the code snippet below:
```csharp
    UM_GameServiceManager.ActionScoreSubmitted += HandleActionScoreSubmitted;
    UM_GameServiceManager.Instance.SubmitScore(leaderBoardId, hiScore);

    void HandleActionScoreSubmitted (UM_LeaderboardResult res) {
    	if(res.IsSucceeded) {
    		UM_Score playerScore = res.Leaderboard.GetCurrentPlayerScore(UM_TimeSpan.ALL_TIME, UM_CollectionType.GLOBAL);
    		Debug.Log("Score submitted, new player high score: " + playerScore.LongScore);
    	} else {
    		Debug.Log("Score submission failed: " + res.Error.Code + " / " + res.Error.Description);
    	}
    }
```
The code snippet below shows how to get current player's global score from the specific leaderboard. The method will return the [UM_Score](https://api.stansassets.com/ultimate-mobile/SA.CrossPlatform.GameServices.UM_Score.html) object which can be used to get score in the format you need.
```csharp
    UM_Score playerScore = res.Leaderboard.GetCurrentPlayerScore(UM_TimeSpan.ALL_TIME, UM_CollectionType.GLOBAL);
```
### Loading other player scores

This can be useful if you want to create your own UI to display leaderboard scores in your game. For loading score list from the leaderboards, you can use several **UM_GameServiceManager** methods described below.
```csharp
    //Asynchronously load the player-centered page of scores for a given leaderboard. If the player does not have a score on this leaderboard, this call will return the top page instead.
    void LoadPlayerCenteredScores(string leaderboardId, int maxResults, UM_TimeSpan timeSpan, UM_CollectionType collection);
    void LoadPlayerCenteredScores(UM_Leaderboard leaderboard, int maxResults, UM_TimeSpan timeSpan, UM_CollectionType collection);

    //Asynchronously load the top page of scores for a given leaderboard.
    void LoadTopScores(string leaderboardId, int maxResults, UM_TimeSpan timeSpan = UM_TimeSpan.ALL_TIME, UM_CollectionType collection = UM_CollectionType.GLOBAL);
    void LoadTopScores(UM_Leaderboard leaderboard, int maxResults, UM_TimeSpan timeSpan = UM_TimeSpan.ALL_TIME, UM_CollectionType collection = UM_CollectionType.GLOBAL);
```
Any for those methods will trigger the **ActionScoresListLoaded** event, with the [UM_LeaderboardResult](https://github.com/StansAssets/com.stansassets.ultimate-mobile/wiki/Leaderboards#um_leaderboardresult) inside. After scores data is loaded you may use [UM_Leaderboard](https://github.com/StansAssets/com.stansassets.ultimate-mobile/wiki/Leaderboards#um_leaderboard) methods to retrieve users' score data and display it with your custom UI.

### References

#### UM_Leaderboard
```csharp
    public class UM_Leaderboard {
    	string Id {get;}
    	string Name {get;}
    	string Description {get;}
    	Texture2D Texture {get;}

    	UM_Score GetCurrentPlayerScore(UM_TimeSpan span, UM_CollectionType collection)
    	UM_Score GetScoreByPlayerId(string playerId, UM_TimeSpan span, UM_CollectionType collection)
    	List<UM_Score> GetScoresList(UM_TimeSpan span, UM_CollectionType collection)
    	UM_Score GetScore(int rank, UM_TimeSpan scope, UM_CollectionType collection)
    }
```
#### UM_Score
```csharp
    public class UM_Score {
    	string LeaderboardId {get;}
    	int Rank {get;}
    	long LongScore {get;}
    	float CurrencyScore {get;}
    	System.TimeSpan TimeScore {get;}
    	UM_TimeSpan TimeSpan {get;}
    	UM_CollectionType Collection {get;}
    	UM_PlayerTemplate Player {get;}
    }
```
#### UM_CollectionType
```csharp
    public enum UM_CollectionType  {
    	GLOBAL = 1,
    	FRIENDS = 0
    }
```
#### UM_TimeSpan
```csharp
    public enum UM_TimeSpan {
        ALL_TIME = 2,
        WEEK = 1,
        TODAY = 0
    }
```
#### UM_LeaderboardResult
```csharp
    public class UM_LeaderboardResult : UM_Result {
    	UM_Leaderboard Leaderboard {get;}
    }
```
#### UM_Result
```csharp
    public class UM_Result {

    	bool IsSucceeded {get;}
    	bool IsFailed {get;}
    	UM_Error Error {get;}

    }
```
The example of full usage of API can be found under the **UM_GameServiceBasics** example scene.