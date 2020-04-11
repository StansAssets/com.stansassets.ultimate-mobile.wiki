The plugin now contains playmaker actions.

The actions scripts can be found in the zip archive at:

**Assets/Extensions/UltimateMobile/Addons/PlayMakerActions**

You can simply unzip it to the same folder and Ultimate Mobile actions will appear under playmaker actions menu.

### Action List:

#### Billing Actions:

1.  [**UM_Billing Events Listener**](https://github.com/StansAssets/com.stansassets.ultimate-mobile/wiki/Actions-List#um_billing-events-listener)

2.  [**UM_Billing_Init**](https://github.com/StansAssets/com.stansassets.ultimate-mobile/wiki/Actions-List#um_billing_init)

3.  [**UM_Check Billing Connected State**](https://github.com/StansAssets/com.stansassets.ultimate-mobile/wiki/Actions-List#um_check-billing-connected-state)

4.  [**UM_Get Product Data**](https://github.com/StansAssets/com.stansassets.ultimate-mobile/wiki/Actions-List#um_get-product-data)

5.  [**UM_Is Product Purchased**](https://github.com/StansAssets/com.stansassets.ultimate-mobile/wiki/Actions-List#um_is-product-purchased)

6.  [**UM_Purchased Action**](https://github.com/StansAssets/com.stansassets.ultimate-mobile/wiki/Actions-List#um_purchased-action)

7.  [**UM_Restore Purchases**](https://github.com/StansAssets/com.stansassets.ultimate-mobile/wiki/Actions-List#um_restore-purchases)

#### Camera and Gallery Actions:

1.  [**UM_Get Image From Camera**](https://github.com/StansAssets/com.stansassets.ultimate-mobile/wiki/Actions-List#um_get-image-from-camera)

2.  [**UM_Get Image From Gallery**](https://github.com/StansAssets/com.stansassets.ultimate-mobile/wiki/Actions-List#um_get-image-from-gallery)

3.  [**UM_Save Image To Gallery**](https://github.com/StansAssets/com.stansassets.ultimate-mobile/wiki/Actions-List#um_save-image-to-gallery)

4.  [**UM_Save Screenshot To Gallery**](https://github.com/StansAssets/com.stansassets.ultimate-mobile/wiki/Actions-List#um_save-screenshot-to-gallery)

#### Game Service Actions:

1.  [**UM_Game Service Sign In**](https://github.com/StansAssets/com.stansassets.ultimate-mobile/wiki/Actions-List#um_game-service-sign-in)

2.  [**UM_Get Achievements Progress**](https://github.com/StansAssets/com.stansassets.ultimate-mobile/wiki/Actions-List#um_get-achievements-progress)

3.  [**UM_Get Current Player Score**](https://github.com/StansAssets/com.stansassets.ultimate-mobile/wiki/Actions-List#um_get-current-player-score)

4.  [**UM_Get Player Data**](https://github.com/StansAssets/com.stansassets.ultimate-mobile/wiki/Actions-List#um_get-player-data)

5.  [**UM_Increment Achievement**](https://github.com/StansAssets/com.stansassets.ultimate-mobile/wiki/Actions-List#um_increment-achievement)

6.  [**UM_Reset Achievement**](https://github.com/StansAssets/com.stansassets.ultimate-mobile/wiki/Actions-List#um_reset-achievement)

7.  [**UM_Show Achievement UI**](https://github.com/StansAssets/com.stansassets.ultimate-mobile/wiki/Actions-List#um_show-achievement-ui)

8.  [**UM_Show Leader Board UI**](https://github.com/StansAssets/com.stansassets.ultimate-mobile/wiki/Actions-List#um_show-leader-board-ui)

9.  [**UM_Show Leader Boards UI**](https://github.com/StansAssets/com.stansassets.ultimate-mobile/wiki/Actions-List#um_show-leader-boards-ui)

10.  [**UM_Submit Score**](https://github.com/StansAssets/com.stansassets.ultimate-mobile/wiki/Actions-List#um_submit-score)

11.  [**UM_Unlock Achievement**](https://github.com/StansAssets/com.stansassets.ultimate-mobile/wiki/Actions-List#um_unlock-achievement)

#### Notifications Actions:

1.  [**UM_Cancel All Local Notifications**](https://github.com/StansAssets/com.stansassets.ultimate-mobile/wiki/Actions-List#um_cancel-all-local-notifications)

2.  [**UM_Cancel Local Notification**](https://github.com/StansAssets/com.stansassets.ultimate-mobile/wiki/Actions-List#um_cancel-local-notification)

3.  [**UM_Retrieve Device Push Id**](https://github.com/StansAssets/com.stansassets.ultimate-mobile/wiki/Actions-List#um_retrieve-device-push-id)

4.  [**UM_Schedule Local Notification**](https://github.com/StansAssets/com.stansassets.ultimate-mobile/wiki/Actions-List#um_schedule-local-notification)

5.  [**UM_Show Notification PopUp**](https://github.com/StansAssets/com.stansassets.ultimate-mobile/wiki/Actions-List#um_show-notification-popup)

#### Social Actions:

1.  [**UM_Facebook Share**](https://github.com/StansAssets/com.stansassets.ultimate-mobile/wiki/Actions-List#um_facebook-share)

2.  [**UM_Share Media**](https://github.com/StansAssets/com.stansassets.ultimate-mobile/wiki/Actions-List#um_share-media)

3.  [**UM_Twitter Share**](https://github.com/StansAssets/com.stansassets.ultimate-mobile/wiki/Actions-List#um_twitter-share)

## _Billing Actions:_

#### UM_Billing Events Listener

Use this action to track billing events. of the current product.

**Events:**

*   <u>Billing Connected</u> - fires when billing is connected.
*   <u>Transactions Restored</u> - fires when transactions are restored.
*   <u>Item Purchased</u> - fires when item is purchased.

**Fileds:**

*   <u>Purchased Item Id</u> [**string**] - id of the item.

#### UM_Billing_Init

Use this action to init Billing. You need to call this actions before any other Billing Actions.

**Events:**

*   <u>Success Event</u> - event is fired when billing initialization is completed.
*   <u>Fail Event</u> - event is fired when billing initialization is failed.

#### UM_Check Billing Connected State

Use this action to check connection status of the billing.

**Events:**

*   <u>Billing State Connected</u> - fires when billing is connected.
*   <u>Billing State Disconnected</u> - fires when billing is disconnected.

#### UM_Get Product Data

Use this action to retrieve the product data. You can save the result of the product info into the variables and operate with them in future.

**Events:**

*   <u>Product Found Event</u> - fires when successfully retrieve product data.
*   <u>Product Not Found Event</u> - fires when failed to retrieve product data.

**Fileds:**

*   <u>Product Identifier</u> [**string**] - id of the product which you need to get data.
*   <u>Title</u> [**string**] - title of the product.
*   <u>Description</u> [**string**] - description of the product
*   <u>Price</u> [**string**] - price of the product.

#### UM_Is Product Purchased

Use this action to check if product is purchased. You need to fill the field Product Identifier, which you need to check.

**Events:**

*   <u>Product State Purchased</u> - fires when product is purchased.
*   <u>Product State Unknown</u> - fires when product is not purchased.

**Fileds:**

*   <u>Product Identifier</u> [**string**] - id of the product which you need to check.
*   <u>Is Purchased</u> [**Boolean**] - return true if purchased and false if not.

#### UM_Purchased Action

Use this action to purchase an item. You need to type id in-app product in field Product ID.

**Events:**

*   <u>Purchased Event</u> - fires when purchasing is successful.
*   <u>Fail Event</u> - fires when purchase failed.

**Fileds:**

*   <u>Product ID</u> [**string**] - purchase product id.

#### UM_Restore Purchases

Use this action to restore purchased.

**Fileds:**

*   <u>Restored Product ID</u> [**string**] - product id you need to restore.

**Events:**

*   <u>Product Restored</u> - fires when successfully restored.
*   <u>Restore Action Finished</u> - fires when restore action finished.

## _Camera and Gallery Actions:_

#### UM_Get Image From Camera

Use this action to get an image from the camera. You need to save the result into the variable if you need to use this image in future.

**Events:**

*   <u>Success Event</u> - fires when successfully load image from the camera.
*   <u>Fail</u> <u>Event</u> - fires when fail to get the image from the camera.

**Fileds:**

*   <u>Image</u> [**Texture**] - you need to save this image into the variable if you want to to operate with this image.

#### UM_Get Image From Gallery

Use this action to get an image from the gallery. You need to save the result into the variable if you need to use this image in future.

**Events:**

*   <u>Success Event</u> - fires when getting an image from the gallery.
*   <u>Fail</u> <u>Event</u> - fires when fail to get an image from the gallery.

**Fileds:**

*   <u>Image</u> [**Texture**] - you need to save this image into the variable if you want to to operate with this image.

#### UM_Save Image To Gallery

Use this action to save the image to the gallery. You can choose variable from action AN_GetImageFromCamera and it will be saved into the gallery.

**Events:**

*   <u>Success Event</u> - fires when saving an image to the gallery.
*   <u>Fail</u> <u>Event</u> - fires when fail to save an image to the gallery.

**Fileds:**

*   <u>Image</u> [**Texture**] - You need to choose the same variable as in AN_GetImageFromCamera, and the image will be saved in the gallery.

#### UM_Save Screenshot To Gallery

Use this action to save the screenshot of you devise screen in the gallery. You can change destination folder of screenshot in the settings of our plugin.

**Events:**

*   <u>Success Event</u> - fires when saving a screenshot to the gallery.
*   <u>Fail</u> <u>Event</u> - fires when failing to save a screenshot to the gallery

## _Game Service Actions:_

#### UM_Game Service Sign In

Use this action to connect to the Game Service.

**Events:**

*   <u>Success Event</u> - fires when successfully connected to Game Service.
*   <u>Fail</u> <u>Event</u> - fires when failed to connect to the Game Service.

#### UM_Get Achievements Progress

Use this action to get achievement progress by id.

**Fileds:**

*   <u>Achievement Id</u> [**string**] - id of the achievement.
*   <u>Achievement Progress</u> [**float**] - current achievement progress.

#### UM_Get Current Player Score

Use this action to get current player score from leaderboard, and save the result into the variable.

**Fileds:**

*   <u>Leaderboard Id</u> [**string**] - leaderboard id.
*   <u>Score</u> [**Int32**] - save the score into the variable.

#### UM_Get Player Data

Use this action to get information about a player.

**Fileds:**

*   <u>Player Id</u> [string] - id of a player.
*   <u>Player name</u> [string] - name of a player.
*   <u>Player Avatar</u> [Texture] -avatar of a player.

**Events:**

*   <u>Success Event</u> - fires when successfully loaded information about a player.
*   <u>Fail</u> <u>Event</u> - fires when failed to load information about a player.

#### UM_Increment Achievement

Use this action to increment achievement by the steps for the currently authenticated player.

**Fileds:**

*   <u>Achievement Id</u> [**string**] - id of achievement.
*   <u>Progress</u> [**Float**] - increments the steps of the achievement with the given ID for the currently authenticated player.

#### UM_Reset Achievement

Use this action to reset all achievements of the current player.

#### UM_Show Achievement UI

Use this action to show a player's achievements in default UI.

#### UM_Show Leader Board UI

Use this action to show leaderboard by id.

**Fileds:**

*   <u>Leaderboard Id</u> [**string**] - leaderboard id.

#### UM_Show Leader Boards UI

Use this action to load all leaderboards.

#### UM_Submit Score

Use this action to submit score to the leaderboard.

**Fileds:**

*   <u>Leaderboard Id</u> [**string**] - leaderboard in which you will submit score.
*   <u>Score</u> [**Int32**] - count of the score which you will submit.

#### UM_Unlock Achievement

Use this action to unlock the achievement.

**Fileds:**

*   <u>Achievement id</u> [**string**] - put the id of achievement where you want to report the number of additional steps the user has made.
*   <u>Notification Text</u> [**string**] - you can add custom notification text when a player unlocked the achievement.

**Checklist:**

*   <u>Use Custom Notification</u> - you can add custom notification to message.

## _Notifications Actions:_

#### UM_Cancel All Local Notifications

Use this action to cancel all local notifications.

#### UM_Cancel Local Notification

Use this action to cancel notification by id.

**Fileds:**

*   <u>Notification Id</u> [**Int32**] - cancel local notification by id.

#### UM_Retrieve Device Push Id

Use this action to retrieve device push id.

**Fileds:**

*   <u>Device Push Id</u> [**string**] - save result - device push id in the variable.

**Events:**

*   <u>Success Event</u> - fires when successfully retrieved push id.
*   <u>Fail</u> <u>Event</u> - fires when failed to retrieve push id.

#### UM_Schedule Local Notification

Use this action call schedule local notification.

**Fileds:**

*   <u>Notification Title</u> [**string**] - title of local notification.
*   <u>Notification Message</u> [**string**] - main message of local notification.
*   <u>Notification Time</u> [**Int32**] - count of second when local notification will show after start of application.
*   <u>Notification Id</u> [**Int32**] - id of this local notification.

#### UM_Show Notification PopUp

Use this action to create and show notification PopUp.

**Fileds:**

*   <u>PopUp Title</u> [**string**] - title of the message.
*   <u>PopUp Message</u> [**string**] - text of the message.

## _Social Actions:_

#### UM_Facebook Share

Use this action to share in facebook.

**Fileds:**

*   <u>Message</u> [**string**] - text of the post.
*   <u>Texture</u> [**Texture**] - image of the post

#### UM_Share Media

Use this action to share in media, and choose where you want to share.

**Fileds:**

*   <u>Caption</u> [**string**] - title of a post.
*   <u>Message</u> [**string**] - text of a post.
*   <u>Texture</u> [**Texture**] - image of a post

#### UM_Twitter Share

Use this action to share in twitter.

**Fileds:**

*   <u>Status</u> [**string**] - status of a post.
*   <u>Texture</u> [**Texture**] - image of a post