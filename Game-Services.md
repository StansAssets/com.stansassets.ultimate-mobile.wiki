List of Game Services related Ultimate Mobile Playmaker actions.

#### **UM_GameServiceSignIn**

Use this action to connect to the Game Service.

**Events:**

*   <u>Success Event</u> - fires when successfully connected to Game Service.
*   <u>Fail</u> <u>Event</u> - fires when failed to connect to the Game Service.

#### **UM_GetPlayerData**

Use this action to get information about a player.

**Fileds:**

*   <u>Player Id</u> [string] - id of a player.
*   <u>Player name</u> [string] - a name of a player.
*   <u>Player Avatar</u> [Texture] - an avatar of a player.

**Events:**

*   <u>Success Event</u> - fires when successfully loaded information about a player.
*   <u>Fail</u> <u>Event</u> - fires when failed to load information about a player.

### Achievements

**UM_GetAchievementsProgress**

Use this action to get achievement progress by id.

**Fileds:**

*   <u>Achievement Id</u> [**string**] - id of the achievement.
*   <u>Achievement Progress</u> [**float**] - current achievement progress.

#### **UM_IncrementAchievement**

Use this action to increment achievement by the steps for the currently authenticated player.

**Fileds:**

*   <u>Achievement Id</u> [**string**] - id of achievement.
*   <u>Progress</u> [**Float**] - increments the steps of the achievement with the given ID for the currently authenticated player.

**Events:**

*   <u>Success Event</u> - fires on action success.
*   <u>Fail</u> <u>Event</u> - - fires if action is failed.

#### **UM_ShowAchievementsUI**

Use this action to show a player's achievements in default UI.

### Leaderboards

#### **UM_GetCurrentPlayerScore**

Use this action to get a current player score from the leaderboard, and save the result into the variable.

**Fileds:**

*   <u>Leaderboard Id</u> [**string**] - leaderboard id.
*   Span [[**UM_LeaderboardTimeSpan**](https://api.stansassets.com/ultimate-mobile/SA.CrossPlatform.GameServices.UM_LeaderboardTimeSpan.html)] - score time span.
*   Collection [[**UM_LeaderboardCollection**](https://api.stansassets.com/ultimate-mobile/SA.CrossPlatform.GameServices.UM_LeaderboardCollection.html)] - score collection.
*   <u>Score</u> [**Int32**] - save the score into the variable.
*   <u>Rank</u> [**Int32**] - save the rank into the variable.

#### **UM_SubmitScore**

Use this action to submit a score for certain Leaderboard.

**Fileds:**

*   <u>Leaderboard Id</u> [**string**] - leaderboard in which you will submit a score.
*   <u>Score</u> [**Int32**] - count of the score which you will submit.

**Events:**

*   <u>Success Event</u> - fires on action success.
*   <u>Fail</u> <u>Event</u> - - fires if action is failed.

#### **UM_ShowLeaderBoardsUI**

Use this action to show a player's achievements in default UI.

#### **UM_ShowLeaderBoardUI**

Use this action to show leaderboard UI by a leaderboard id.

**Fileds:**

*   <u>Leaderboard Id</u> [**string**] - leaderboard id.