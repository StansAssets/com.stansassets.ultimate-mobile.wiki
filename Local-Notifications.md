List of Local Notifications related Ultimate Mobile Playmaker actions.

#### **UM_RemoveAllPendingNotifications**

Cancel all scheduled notifications.

#### **UM_RemovePendingNotification**

Cancel specified local notification.

**Fileds:**

*   <u>Notification Id</u> [**Int32**] - id of the local notification request you want to cancel.

#### **UM_ScheduleLocalNotification**

Use this action call schedule new local notification.

**Fileds:**

*   <u>Notification Title</u> [**string**] - title of local notification.
*   <u>Notification Message</u> [**string**] - main message of local notification.
*   <u>Notification Time</u> [**Int32**] - a number of seconds after local notification will be delivered
*   <u>Notification Id</u> [**Int32**] - id of this local notification. Any unique id. If local notification with the same id was already scheduled, it will be replaced with a new one.

**Events:**

*   <u>Success Event</u> - fires on action success.
*   <u>Fail</u> <u>Event</u> - - fires if action is failed.