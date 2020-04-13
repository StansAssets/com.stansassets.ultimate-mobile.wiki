List of native UI Ultimate Mobile Playmaker actions.

#### **UM_LockScreen**

Action will show native preloader and block the screen.

#### **UM_UnlockScreen**

Action will hide native preloader and unblock the screen.

#### **UM_ShowMessage**

Action will show native message popup.

**Fileds:**

*   <u>Title</u> [**string**] - a title of the dialog.
*   <u>Message</u> [**string**] - the dialog message
*   <u>Notification Time</u> [**Int32**] - a number of seconds after local notification will be delivered

#### **UM_ShowDialog**

Action will show native dialog popup.

**Fileds:**

*   <u>Title</u> [**string**] - a title of the dialog.
*   <u>Message</u> [**string**] - the dialog message
*   <u>YesBtnText</u> [**string**] - yes button caption.
*   <u>NoBtnText</u> [**string**]- ynos button caption.

**Events:**

*   <u>Yes Button Pressed</u> - user pressed yes button.
*   <u>No Button Pressed</u> - user pressed no button.

#### **UM_ShowRateUsDialog**

Show app review request to a user.