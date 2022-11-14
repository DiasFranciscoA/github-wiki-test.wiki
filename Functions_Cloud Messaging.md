<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseCloudMessaging_DeleteToken">FirebaseCloudMessaging_DeleteToken

  Deletes the FCM registration token for this Firebase project. Note that if auto-init is enabled, a new token will be generated the next time the app is started. Disable auto-init (using the function [FirebaseCloudMessaging_SetAutoInitEnabled](#FirebaseCloudMessaging_SetAutoInitEnabled)) to avoid this behavior.
  This is an asynchronous function that will trigger the **Async Social** event when the task is finished.

<br>

**Syntax:**

```gml
FirebaseCloudMessaging_DeleteToken();
```

<br>

**Returns:**

```gml
N/A
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The constant `"FirebaseCloudMessaging_DeleteToken"`|
|success|boolean|Whether or not the function task succeeded.|

<br>

**Example:**

```gml
FirebaseCloudMessaging_DeleteToken()
```
  In the code above we request for the FCM token to be deleted. The function callback can be caught inside an [Async Social](https://manual-en.yoyogames.com/#t=The_Asset_Editors%2FObject_Properties%2FAsync_Events%2FSocial.htm) event.

```gml
if(async_load[?"type"] == "FirebaseCloudMessaging_DeleteToken")
{
    if(async_load[?"success"])
    {
       show_debug_message(FCM token deleted")
    }
}
```
  The code above matches the response against the correct event **type** , and provides a success message if **success** is true.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseCloudMessaging_GetToken">FirebaseCloudMessaging_GetToken

  Requests the FCM registration token for this Firebase project. This sends information about the application and the device where it&#39;s running to the Firebase backend. See [FirebaseCloudMessaging_DeleteToken](#FirebaseCloudMessaging_DeleteToken) for information on deleting the token.
  This is an asynchronous function that will trigger the **Async Social** event when the task is finished.

<br>

**Syntax:**

```gml
FirebaseCloudMessaging_GetToken();
```

<br>

**Returns:**

```gml
N/A
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The constant `"FirebaseCloudMessaging_GetToken"`|
|success|boolean|Whether or not the function task succeeded.|
|value|string|The FCM registration token.|

<br>

**Example:**

```gml
FirebaseCloudMessaging_GetToken()
```
  In the code above we request for the current FCM token. The function callback can be caught inside an [Async Social](https://manual-en.yoyogames.com/#t=The_Asset_Editors%2FObject_Properties%2FAsync_Events%2FSocial.htm) event.

```gml
if(async_load[?"type"] == "FirebaseCloudMessaging_GetToken")
{
    if(async_load[?"success"])
    {
        global.fcmToken = async_load[? "value"];
    }
}
```
  The code above matches the response against the correct event **type** , and if the tasks succeeds it stores the token value into a global variable (`global.fcmToken`).


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseCloudMessaging_IsAutoInitEnabled">FirebaseCloudMessaging_IsAutoInitEnabled

  Returns whether FCM auto-initialization is enabled or disabled.

<br>

**Syntax:**

```gml
FirebaseCloudMessaging_IsAutoInitEnabled()
```

<br>

**Returns:**

```gml
Bool
```

<br>

**Example:**

```gml
if (FirebaseCloudMessaging_IsAutoInitEnabled())
{
    FirebaseCloudMessaging_SetAutoInitEnabled(false)
}
```
  The code above checks if auto-initialization is enabled and if it is it disables it (using [FirebaseCloudMessaging_SetAutoInitEnabled](#FirebaseCloudMessaging_SetAutoInitEnabled)).

<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseCloudMessaging_SetAutoInitEnabled">FirebaseCloudMessaging_SetAutoInitEnabled

  Enables or disables auto-initialization of Firebase Cloud Messaging.
  When enabled, Firebase Cloud Messaging generates a registration token on app startup if there is no valid one (see [FirebaseCloudMessaging_GetToken](#FirebaseCloudMessaging_GetToken)) and periodically sends data to the Firebase backend to validate the token. This setting is persistent across app restarts.

> **:information_source: NOTE**
>
> By default, Firebase Cloud Messaging auto-initialization is enabled.

<br>

**Syntax:**

```gml
FirebaseCloudMessaging_SetAutoInitEnabled(enabled)
```

|Argument|Type|Description|
|----|----|----|
|enabled|boolean|Whether auto-initialization should be turned on or off.|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
if (FirebaseCloudMessaging_IsAutoInitEnabled())
{
    FirebaseCloudMessaging_SetAutoInitEnabled(false)
}
```
  The code above checks if auto-initialization is enabled (using the [FirebaseCloudMessaging_IsAutoInitEnabled](#FirebaseCloudMessaging_IsAutoInitEnabled) function) and if it is disables it.

<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseCloudMessaging_SubscribeToTopic">FirebaseCloudMessaging_SubscribeToTopic

  Subscribes the user to the given topic in the background. The subscription operation is persistent and will keep retrying until it is successful. This uses the FCM registration token to identify the app instance, generating one if it does not exist (see [FirebaseCloudMessaging_GetToken](#FirebaseCloudMessaging_GetToken)), which periodically sends data to the Firebase backend when auto-init is enabled. To delete the data, delete the token (see [FirebaseCloudMessaging_DeleteToken](#FirebaseCloudMessaging_DeleteToken)).
  This is an asynchronous function that will trigger the **Async Social** event when the task is finished.

<br>

**Syntax:**

```gml
FirebaseCloudMessaging_SubscribeToTopic(topic)
```

|Argument|Type|Description|
|----|----|----|
|topic|string|The name of the topic to subscribe to.|

<br>

**Returns:**

```gml
N/A
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The constant `"FirebaseCloudMessaging_SubscribeToTopic"`|
|success|boolean|Whether or not the function task succeeded.|
|value|string|The name of topic subscription requested.|

<br>

**Example:**

```gml
FirebaseCloudMessaging_SubscribeToTopic("my_awesome_topic")
```
  In the code above we request a subscription to a topic (`&quot;my_awesome topic&quot;`). The function callback can be caught inside an [Async Social](https://manual-en.yoyogames.com/#t=The_Asset_Editors%2FObject_Properties%2FAsync_Events%2FSocial.htm) event.

```gml
if(async_load[?"type"] == "FirebaseCloudMessaging_SubscribeToTopic")
{
    var _topic = async_load[? "topic"];

    if(async_load[?"success"])
    {
        show_debug_message(Subscription to " + _topic + " SUCCEEDED")
    }
    else
    {
        show_debug_message(Subscription to " + _topic + " FAILED")
    }
}

```
  The code above matches the response against the correct event **type** , and if the tasks succeeds it stores the topic value in a local variable (`_topic`) and logs the success of the operation.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseCloudMessaging_UnsubscribeFromTopic">FirebaseCloudMessaging_UnsubscribeFromTopic

  Unsubscribes from a previously subscribed topic (see [FirebaseCloudMessaging_SubscribeToTopic](#FirebaseCloudMessaging_SubscribeToTopic)) in the background. The unsubscribe operation is persistent and will keep retrying until it is completed.
  This is an asynchronous function that will trigger the **Async Social** event when the task is finished.

<br>

**Syntax:**

```gml
FirebaseCloudMessaging_UnsubscribeFromTopic(topic)
```

|Argument|Type|Description|
|----|----|----|
|topic|string|The name of the topic to unsubscribe from.|

<br>

**Returns:**

```gml
N/A
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The constant `"FirebaseCloudMessaging_UnsubscribeFromTopic"`|
|success|boolean|Whether or not the function task succeeded.|
|value|string|The name of topic subscription requested.|

<br>

**Example:**

```gml
FirebaseCloudMessaging_UnsubscribeFromTopic("my_awesome_topic")
```
  In the code above we request for the subscription to the topic `&quot;my_awesome topic&quot;` to be canceled. The function callback can be caught inside an [Async Social](https://manual-en.yoyogames.com/#t=The_Asset_Editors%2FObject_Properties%2FAsync_Events%2FSocial.htm) event.

```gml
if(async_load[?"type"] == "FirebaseCloudMessaging_UnsubscribeFromTopic")
{
    var _topic = async_load[? "topic"];

    if(async_load[?"success"])
    {
        show_debug_message(Subscription removed successfully")
    }
    else
    {
        show_debug_message(Subscription could not be removed")
    }
}

```
  The code above matches the response against the correct event **type** , and if the tasks succeeds it stores the topic value in a local variable (`_topic`) and logs the success of the operation.


<br><br>

---