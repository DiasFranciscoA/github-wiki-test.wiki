<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseAuthentication_ChangeDisplayName">FirebaseAuthentication_ChangeDisplayName

  This function changes a user&#39;s display name and returns a listener identifier that can be used for tracking progress on the request.
  This is an asynchronous function that will trigger the **Async Social** event during progress and when finished.

> **:warning: IMPORTANT**
>
> This function call requires re-authentication.

<br>

**Syntax:**

```gml
FirebaseAuthentication_ChangeDisplayName(name)
```

|Argument|Type|Description|
|----|----|----|
|name|string|The new display name to be assigned to the current user.|

<br>

**Returns:**

```gml
Real (Asynchronous Listener ID)
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"FirebaseAuthentication_ChangeDisplayName"`|
|listener|real|The asynchronous listener ID.|
|status|real|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|errorMessage|string|The readable error message **<strong><strong>:eight_pointed_black_star: OPTIONAL** </strong></strong>|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_ChangeDisplayName("YoYoUser");
```
  In the code above we initiate a task to change the display name of the user. The function call will then return a listener ID (`listenerId`) that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "FirebaseAuthentication_ChangeDisplayName")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("The display name was changed.");
    }
    else
    {
        show_debug_message("There was an error changing the display name.");
    }
}
```
  The code above matches the response against the correct event **type** , checks for a **status** value of `200` meaning that it was successful and logs the result of the task.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseAuthentication_ChangeEmail">FirebaseAuthentication_ChangeEmail

  This function changes a user&#39;s email and returns a listener identifier that can be used for tracking progress on the request.
  This is an asynchronous function that will trigger the **Async Social** event during progress and when finished.

> **:warning: IMPORTANT**
>
> This function call requires re-authentication.

<br>

**Syntax:**

```gml
FirebaseAuthentication_ChangeEmail(email)
```

|Argument|Type|Description|
|----|----|----|
|email|string|The new email address to be assigned to the current user.|

<br>

**Returns:**

```gml
Real (Asynchronous Listener ID)
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"FirebaseAuthentication_ChangeEmail"`|
|listener|real|The asynchronous listener ID.|
|status|real|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|errorMessage|string|The readable error message **<strong><strong>:eight_pointed_black_star: OPTIONAL** </strong></strong>|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_ChangeEmail("YoYoUser@yoyo.com");
```
  In the code above we initiate a task to change the email of the user. The function call will then return a listener ID (`listenerId`) that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "FirebaseAuthentication_ChangeEmail")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("The email was changed.");
    }
    else
    {
        show_debug_message("There was an error changing the email.");
    }
}
```
  The code above matches the response against the correct event **type** , checks for a **status** value of `200` meaning that it was successful and logs the result of the task.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseAuthentication_ChangePassword">FirebaseAuthentication_ChangePassword

  This function changes a user&#39;s password and returns a listener identifier that can be used for tracking progress on the request.
  This is an asynchronous function that will trigger the **Async Social** event during progress and when finished.

> **:warning: IMPORTANT**
>
> This function call requires re-authentication.

<br>

**Syntax:**

```gml
FirebaseAuthentication_ChangePassword(password)
```

|Argument|Type|Description|
|----|----|----|
|password|string|The new password for the current user account.|

<br>

**Returns:**

```gml
Real (Asynchronous Listener ID)
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"FirebaseAuthentication_ChangePassword"`|
|listener|real|The asynchronous listener ID.|
|status|real|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|errorMessage|string|The readable error message **<strong><strong>:eight_pointed_black_star: OPTIONAL** </strong></strong>|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_ChangePassword("Password123!");
```
  In the code above we initiate a task to change the password of the user. The function call will then return a listener ID (`listenerId`) that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "FirebaseAuthentication_ChangePassword")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("The email was changed.");
    }
    else
    {
        show_debug_message("There was an error changing the email.");
    }
}
```
  The code above matches the response against the correct event **type** , checks for a **status** value of `200` meaning that it was successful and logs the result of the task.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseAuthentication_ChangePhotoURL">FirebaseAuthentication_ChangePhotoURL

  This function changes a user&#39;s photo URL and returns a listener identifier that can be used for tracking progress on the request.
  This is an asynchronous function that will trigger the **Async Social** event during progress and when finished.

> **:warning: IMPORTANT**
>
> This function call requires re-authentication.

<br>

**Syntax:**

```gml
FirebaseAuthentication_ChangePhotoURL(url)
```

|Argument|Type|Description|
|----|----|----|
|url|string|The new photo url to be assign to the current user account.|

<br>

**Returns:**

```gml
Real (Asynchronous Listener ID)
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"FirebaseAuthentication_ChangePhotoURL"`|
|listener|real|The asynchronous listener ID.|
|status|real|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|errorMessage|string|The readable error message **<strong><strong>:eight_pointed_black_star: OPTIONAL** </strong></strong>|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_ChangePhotoURL(global.photoURL);
```
  In the code above we initiate a task to change the photo URL of the user to a new value store in a global variable (`global.photoURL`). The function call will then return a listener ID (`listenerId`) that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "FirebaseAuthentication_ChangePhotoURL")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("The photo URL was changed.");
    }
    else
    {
        show_debug_message("There was an error changing the photo URL.");
    }
}
```
  The code above matches the response against the correct event **type** , checks for a **status** value of `200` meaning that it was successful and logs the result of the task.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseAuthentication_DeleteAccount">FirebaseAuthentication_DeleteAccount

  This function deletes the current user account and returns a listener identifier that can be used for tracking progress on the request.
  This is an asynchronous function that will trigger the **Async Social** event during progress and when finished.

> **:warning: IMPORTANT**
>
> This function call requires re-authentication.

<br>

**Syntax:**

```gml
FirebaseAuthentication_DeleteAccount()
```

<br>

**Returns:**

```gml
Real (Asynchronous Listener ID)
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"FirebaseAuthentication_DeleteAccount"`|
|listener|real|The asynchronous listener ID.|
|status|real|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|errorMessage|string|The readable error message **<strong><strong>:eight_pointed_black_star: OPTIONAL** </strong></strong>|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_DeleteAccount();
```
  In the code above we initiate a task to delete the current user account. The function call will then return a listener ID (`listenerId`) that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "FirebaseAuthentication_DeleteAccount")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("The account was deleted.");
    }
    else
    {
        show_debug_message("There was an error deleting the account.");
    }
}
```
  The code above matches the response against the correct event **type** , checks for a **status** value of `200` meaning that it was successful and logs the result of the task.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseAuthentication_GetDisplayName">FirebaseAuthentication_GetDisplayName

  This function returns the display name of the current user.

<br>

**Syntax:**

```gml
FirebaseAuthentication_GetDisplayName()
```

<br>

**Returns:**

```gml
String
```

<br>

**Example:**

```gml
var displayName = FirebaseAuthentication_GetDisplayName();
```
  The code above will retrieve the current user&#39;s display name and store it in a local variable.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseAuthentication_GetEmail">FirebaseAuthentication_GetEmail

  This function returns the email of the current user.

<br>

**Syntax:**

```gml
FirebaseAuthentication_GetEmail()
```

<br>

**Returns:**

```gml
String
```

<br>

**Example:**

```gml
var email = FirebaseAuthentication_GetEmail();
```
  The code above will retrieve the current user&#39;s email and store it in a local variable.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseAuthentication_GetEmailVerified">FirebaseAuthentication_GetEmailVerified

  This function returns whether or not the email of the current user is verified.

<br>

**Syntax:**

```gml
FirebaseAuthentication_GetEmailVerified()
```

<br>

**Returns:**

```gml
Bool
```

<br>

**Example:**

```gml
var emailVerified = FirebaseAuthentication_GetEmailVerified();

if (!emailVerified)
{
    listenerId = FirebaseAuthentication_SendEmailVerification();
}

```
  The code above will check if the current user&#39;s email is verified, and if it&#39;s not, it&#39;ll call [FirebaseAuthentication_SendEmailVerification](#FirebaseAuthentication_SendEmailVerification) to start the verification process.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseAuthentication_GetIdToken">FirebaseAuthentication_GetIdToken

  This function requests a callback to get the current **idToken** and returns a listener identifier that can be used for tracking progress on the request.
  This is an asynchronous function that will trigger the **Async Social** event during progress and when finished.

<br>

**Syntax:**

```gml
FirebaseAuthentication_GetIdToken()
```

<br>

**Returns:**

```gml
Real (Asynchronous Listener ID)
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"FirebaseAuthentication_GetIdToken"`|
|listener|real|The asynchronous listener ID.|
|status|real|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|string|The idToken (if status == 200) **<strong>:eight_pointed_black_star: OPTIONAL** </strong>|
|errorMessage|string|The readable error message **<strong>:eight_pointed_black_star: OPTIONAL** </strong>|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_GetIdToken();
```
  In the code above we request for the current session&#39;s **idToken** . The function call will then return a listener ID (`listenerId`) that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "FirebaseAuthentication_ReauthenticateWithEmail")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message(json_parse(async_load[? "value"]));
    }
    else
    {
        show_debug_message(async_load[? "errorMessage"]);
    }
}
```
  The code above matches the response against the correct event **type** , checks for a **status** value of `200` meaning that it was successful and logs the result of the task.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseAuthentication_GetLocalId">FirebaseAuthentication_GetLocalId

  This function returns the local identifier (uid) of the current user.

> **:information_source: NOTE**
>
> This function returns the same value as [FirebaseAuthentication_GetUID](#FirebaseAuthentication_GetUID).

<br>

**Syntax:**

```gml
FirebaseAuthentication_GetLocalId()
```

<br>

**Returns:**

```gml
String
```

<br>

**Example:**

```gml
var uid = FirebaseAuthentication_GetLocalId();
```
  The code above will retrieve the local identifier (uid) of the current user and store it in a local variable.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseAuthentication_GetPhotoUrl">FirebaseAuthentication_GetPhotoUrl

  This function returns the URL of the current user&#39;s photo.

<br>

**Syntax:**

```gml
FirebaseAuthentication_GetPhotoUrl()
```

<br>

**Returns:**

```gml
String
```

<br>

**Example:**

```gml
var photoUrl = FirebaseAuthentication_GetPhotoUrl();
```
  The code above will retrieve current user&#39;s photo URL and store it in a local variable.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseAuthentication_GetProviderUserInfo">FirebaseAuthentication_GetProviderUserInfo

  This function returns an array of structs with the information of each provider of the current user (or an empty string if unavailable).
  Below is a sample of the returned information string parsed as an array (using the [json_parse](https://manual-en.yoyogames.com/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm) function) for a user authenticated with Apple, Facebook, Google Play Games and Phone.

```gml
[
    {
        "email":"******@privaterelay.appleid.com",
        "providerId":"apple.com",
        "rawId":"**********",
        "federatedId":"************"
    },
    {
        "displayName":"*********",
        "photoUrl":"https:***********",
        "providerId":"facebook.com",
        "rawId":"*********",
        "federatedId":"********"
    },
    {
        "displayName":"****",
        "photoUrl":"https:************",
        "providerId":"playgames.google.com",
        "rawId":"**********",
        "federatedId":"***********"
    },
    {
        "phoneNumber":"***********",
        "providerId":"phone"
    }
]
```

<br>

**Syntax:**

```gml
FirebaseAuthentication_GetProviderUserInfo()
```

<br>

**Returns:**

```gml
String (JSON formatted string representation of an array)
```

<br>

**Example:**

```gml
var providerUserInfo = FirebaseAuthentication_GetProviderUserInfo()
```
  The code above will return a JSON formatted string of an array containing provider information.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseAuthentication_GetUID">FirebaseAuthentication_GetUID

  This function returns the unique identifier (uid) of the current user.

> **:information_source: NOTE**
>
> This function returns the same value as [FirebaseAuthentication_GetLocalId](#FirebaseAuthentication_GetLocalId).

<br>

**Syntax:**

```gml
FirebaseAuthentication_GetUID()
```

<br>

**Returns:**

```gml
String
```

<br>

**Example:**

```gml
var uid = FirebaseAuthentication_GetUID();
```
  The code above will retrieve the unique identifier (uid) of the current user and stores it in a local variable.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseAuthentication_GetUserData_raw">FirebaseAuthentication_GetUserData_raw

  This function returns a raw user representation as a JSON formatted string.
  Below is a sample of the returned information string parsed as a struct (using the [json_parse](https://manual-en.yoyogames.com/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm) function) with information for some of the supported providers: Apple, Facebook, Google Play Games and Phone.

```gml
{
   "kind":"identitytoolkit#GetAccountInfoResponse",
   "users":[
      {
         "email":"**********",
         "localId":"************8",
         "emailVerified":true,
         "phoneNumber":true,
         "providerUserInfo":[
            {
               "email":"******@privaterelay.appleid.com",
               "providerId":"apple.com",
               "rawId":"**********",
               "federatedId":"************"
            },
            {
               "displayName":"*********",
               "photoUrl":"https:***********",
               "providerId":"facebook.com",
               "rawId":"*********",
               "federatedId":"********"
            },
            {
               "displayName":"****",
               "photoUrl":"https:************",
               "providerId":"playgames.google.com",
               "rawId":"**********",
               "federatedId":"***********"
            },
            {
               "phoneNumber":"***********",
               "providerId":"phone"
            }
         ]
      }
   ]
}
```

> **:information_source: NOTE**
>
> It is recommended to use one of the `FirebaseAuthentication_Get*` functions to get the information you need.

<br>

**Syntax:**

```gml
FirebaseAuthentication_GetUserData_raw();
```

|Argument|Description|
|----|----|
|arg|The argument to be passed in|

<br>

**Returns:**

```gml
String (JSON formatted string representation of a struct)
```

<br>

**Example:**

```gml
var raw_user_data = FirebaseAuthentication_GetUserData_raw()
```
  The code above will return a JSON formatted string of an array with raw user data.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseAuthentication_LinkWithEmailPassword">FirebaseAuthentication_LinkWithEmailPassword

  This function establishes a link between an email/password pair and the current user (used for [Email](LogIns_Authentication#Email_Authentication) based authentication). The returned value is a listener identifier that can be used for tracking progress on the request.
  This is an asynchronous function that will trigger the **Async Social** event during progress and when finished.

<br>

**Syntax:**

```gml
FirebaseAuthentication_LinkWithEmailPassword(email, pass)
```

|Argument|Type|Description|
|----|----|----|
|email|string|The email to link the current user to.|
|pass|string|The password to link to the current user account.|

<br>

**Returns:**

```gml
Real (Asynchronous Listener ID)
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"FirebaseAuthentication_LinkWithEmailPassword"`|
|listener|real|The asynchronous listener ID.|
|status|real|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|string|User raw data (if status == 200) **<strong>:eight_pointed_black_star: OPTIONAL** </strong>|
|errorMessage|string|The readable error message **<strong>:eight_pointed_black_star: OPTIONAL** </strong>|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_LinkWithEmailPassword("super_user@example.com", "myPass123!");
```
  In the code above we attempt to link the current user with a email/password pair. The function call will then return a listener ID (`listenerId`) that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "FirebaseAuthentication_LinkWithEmailPassword")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message(json_parse(async_load[? "value"]));
    }
    else
    {
        show_debug_message("There was an error linking email/pass to current user.");
    }
}
```
  The code above matches the response against the correct event **type** , checks for a **status** value of `200` meaning that it was successful and logs the result of the task.
  <br>


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseAuthentication_LinkWithOAuthCredential">FirebaseAuthentication_LinkWithOAuthCredential

  This function establishes a link between an OAuth credential and the current user  (used for [Apple](LogIns_Authentication#Apple Authentication), [Facebook](LogIns_Authentication#Facebook Authentication), [Google](LogIns_Authentication#Google Authentication) and [GooglePlay](LogIns_Authentication#Google_Play_Services_Authentication) based authentications). The returned value is a listener identifier that can be used for tracking progress on the request.
  This is an asynchronous function that will trigger the **Async Social** event during progress and when finished.

<br>

**Syntax:**

```gml
FirebaseAuthentication_LinkWithOAuthCredential(token, token_kind, provider, [redirect_uri]);
```

|Argument|Type|Description|
|----|----|----|
|token|string|The provider token.|
|token_kind|string|One of the provided strings `"id_token"`, `"access_token"` or `"serverAuthCode"`|
|provider|string|The provider identifier (e.g. `"apple.com"`, `"google.com"`, etc)|
|redirect_uri|string|:eight_pointed_black_star: OPTIONAL Only for REST API (can be checked on the Firebase Console for your provider)|

<br>

**Returns:**

```gml
Real (Asynchronous Listener ID)
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"FirebaseAuthentication_LinkWithOAuthCredential"`|
|listener|real|The asynchronous listener ID.|
|status|real|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|string|User raw data (if status == 200) **<strong>:eight_pointed_black_star: OPTIONAL** </strong>|
|errorMessage|string|The readable error message **<strong>:eight_pointed_black_star: OPTIONAL** </strong>|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_LinkWithOAuthCredential(token, token_kind, provider, redirect_uri);
```
  In the code above we attempt to link the current user with an OAuth credential. The function call will then return a listener ID (`listenerId`) that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "FirebaseAuthentication_LinkWithEmailPassword")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message(json_parse(async_load[? "value"]));
    }
    else
    {
        show_debug_message("There was an error linking OAuth credential to current user.");
    }
}
```
  The code above matches the response against the correct event **type** , checks for a **status** value of `200` meaning that it was successful and logs the result of the task.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseAuthentication_LinkWithPhoneNumber">FirebaseAuthentication_LinkWithPhoneNumber

  This function establishes a link between a phone number and the current user. The returned value is a listener identifier that can be used for tracking progress on the request.
  This is an asynchronous function that will trigger the **Async Social** event during progress and when finished.

<br>

**Syntax:**

```gml
FirebaseAuthentication_LinkWithPhoneNumber(token, token_kind, provider);
```

|Argument|Type|Description|
|----|----|----|
|phone|string|The phone number, including country number (ie.: `"+44123456789"`)|
|code|string|The code from the SMS.|
|session_info|string|Session info from the re-catcha puzzle.|

<br>

**Returns:**

```gml
Real (Asynchronous Listener ID)
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"FirebaseAuthentication_LinkWithPhoneNumber"`|
|listener|real|The asynchronous listener ID.|
|status|real|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|string|User raw data (if status == 200) **<strong>:eight_pointed_black_star: OPTIONAL** </strong>|
|errorMessage|string|The readable error message **<strong>:eight_pointed_black_star: OPTIONAL** </strong>|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_LinkWithPhoneNumber(phone, code, sessionInfo);
```
  In the code above we attempt to link the current user with a phone number. The function call will then return a listener ID (`listenerId`) that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "FirebaseAuthentication_LinkWithPhoneNumber")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message(json_parse(async_load[? "value"]));
    }
    else
    {
        show_debug_message("There was an error linking phone number to current user.");
    }
}
```
  The code above matches the response against the correct event **type** , checks for a **status** value of `200` meaning that it was successful and logs the result of the task.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseAuthentication_ReauthenticateWithEmail">FirebaseAuthentication_ReauthenticateWithEmail

  This function re-authenticates the current user using an email/password (used for [Email](LogIns_Authentication#Email_Authentication) based authentication). The returned value is a listener identifier that can be used for tracking progress on the request.
  This is an asynchronous function that will trigger the **Async Social** event during progress and when finished.

<br>

**Syntax:**

```gml
FirebaseAuthentication_ReauthenticateWithEmail(email, pass)
```

|Argument|Type|Description|
|----|----|----|
|email|string|The email to link the current user to.|
|pass|string|The password to link to the current user account.|

<br>

**Returns:**

```gml
Real (Asynchronous Listener ID)
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"FirebaseAuthentication_ReauthenticateWithEmail"`|
|listener|real|The asynchronous listener ID.|
|status|real|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|string|User raw data (if status == 200) **<strong>:eight_pointed_black_star: OPTIONAL** </strong>|
|errorMessage|string|The readable error message **<strong>:eight_pointed_black_star: OPTIONAL** </strong>|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_ReauthenticateWithEmail("super_user@example.com", "myPass123!");
```
  In the code above we attempt to re-authenticate the current user with a email/password pair. The function call will then return a listener ID (`listenerId`) that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "FirebaseAuthentication_ReauthenticateWithEmail")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message(json_parse(async_load[? "value"]));
    }
    else
    {
        show_debug_message(async_load[? "errorMessage"]);
    }
}
```
  The code above matches the response against the correct event **type** , checks for a **status** value of `200` meaning that it was successful and logs the result of the task.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseAuthentication_ReauthenticateWithOAuth">FirebaseAuthentication_ReauthenticateWithOAuth

  This function re-authenticates the current user using an OAuth credential  (used for [Apple](LogIns_Authentication#Apple Authentication), [Facebook](LogIns_Authentication#Facebook Authentication), [Google](LogIns_Authentication#Google Authentication) and [GooglePlay](LogIns_Authentication#Google_Play_Services_Authentication) based authentications). The returned value is a listener identifier that can be used for tracking progress on the request.
  This is an asynchronous function that will trigger the **Async Social** event during progress and when finished.

<br>

**Syntax:**

```gml
FirebaseAuthentication_ReauthenticateWithOAuth(token, token_kind, provider, [redirect_uri]);
```

|Argument|Type|Description|
|----|----|----|
|token|string|The provider token.|
|token_kind|string|One of the provided strings `"id_token"` or `"access_token"` or `"serverAuthCode"`|
|provider|string|The provider identifier (ie.: `"apple.com"`, `"google.com"`, etc)|
|redirect_uri|string|:eight_pointed_black_star: OPTIONAL Only for REST API (can be checked on the Firebase Console for your provider)|

<br>

**Returns:**

```gml
Real (Asynchronous Listener ID)
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"FirebaseAuthentication_ReauthenticateWithOAuth"`|
|listener|real|The asynchronous listener ID.|
|status|real|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|string|User raw data (if status == 200) **:eight_pointed_black_star: OPTIONAL** |
|errorMessage|string|The readable error message **:eight_pointed_black_star: OPTIONAL** |

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_ReauthenticateWithOAuth(token, token_kind, provider, redirect_uri);
```
  In the code above we attempt to re-authenticate the current user with an OAuth credential. The function call will then return a listener ID (`listenerId`) that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "FirebaseAuthentication_ReauthenticateWithOAuth")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message(json_parse(async_load[? "value"]));
    }
    else
    {
        show_debug_message(async_load[? "errorMessage"]);
    }
}
```
  The code above matches the response against the correct event **type** , checks for a **status** value of `200` meaning that it was successful and logs the result of the task.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseAuthentication_ReauthenticateWithPhoneNumber">FirebaseAuthentication_ReauthenticateWithPhoneNumber

  This function re-authenticates the current user using a phone number. The returned value is a listener identifier that can be used for tracking progress on the request.
  This is an asynchronous function that will trigger the **Async Social** event during progress and when finished.

<br>

**Syntax:**

```gml
FirebaseAuthentication_ReauthenticateWithPhoneNumber(phone, code, session_info);
```

|Argument|Type|Description|
|----|----|----|
|phone|string|The phone number, including country number (ie.: `"+44123456789"`)|
|code|string|The code from the SMS.|
|session_info|string|Session info from the re-catcha puzzle.|

<br>

**Returns:**

```gml
Real (Asynchronous Listener ID)
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"FirebaseAuthentication_ReauthenticateWithPhoneNumber"`|
|listener|real|The asynchronous listener ID.|
|status|real|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|string|User raw data (if status == 200) **:eight_pointed_black_star: OPTIONAL** |
|errorMessage|string|The readable error message **<strong>:eight_pointed_black_star: OPTIONAL** </strong>|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_ReauthenticateWithPhoneNumber(phone, code, sessionInfo);
```
  In the code above we try to re-authenticate the current user with a phone number. The function call will then return a listener ID (`listenerId`) that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "FirebaseAuthentication_ReauthenticateWithPhoneNumber")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message(json_parse(async_load[? "value"]));
    }
    else
    {
        show_debug_message(async_load[? "errorMessage"]);
    }
}
```
  The code above matches the response against the correct event **type** , checks for a **status** value of `200` meaning that it was successful and logs the result of the task.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseAuthentication_RecaptchaParams">FirebaseAuthentication_RecaptchaParams

  This function requests a **recaptchaSiteKey** and returns a listener identifier that can be used for tracking progress on the request.
  This is an asynchronous function that will trigger the **Async Social** event during progress and when finished.

<br>

**Syntax:**

```gml
FirebaseAuthentication_RecaptchaParams()
```

<br>

**Returns:**

```gml
Real (Asynchronous Listener ID)
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"FirebaseAuthentication_RecaptchaParams"`|
|listener|real|The asynchronous listener ID.|
|status|real|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|string|A json formatted string with **recaptchaSiteKey** (if status == 200) **<strong>:eight_pointed_black_star: OPTIONAL** </strong>|
|errorMessage|string|The readable error message **<strong>:eight_pointed_black_star: OPTIONAL** </strong>|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_RecaptchaParams();
```
  In the code above we attempt to get the recaptcha parameters that can be used for phone number authentication (see [FirebaseAuthentication_LinkWithPhoneNumber](#FirebaseAuthentication_LinkWithPhoneNumber)). The function call will then return a listener ID (`listenerId`) that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "FirebaseAuthentication_RecaptchaParams")
{
    if (async_load[? "status"] == 200)
    {
        var data = json_decode(async_load[? "value"]);
        var recaptchaSiteKey = data.recaptchaSiteKey;
    }
    else
    {
        show_debug_message(async_load[? "errorMessage"]);
    }
}
```
  The code above matches the response against the correct event **type** , checks for a **status** value of `200` meaning that it was successful and logs the result of the task.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseAuthentication_RefreshUserData">FirebaseAuthentication_RefreshUserData

  This function can be used to refresh the user data and returns a listener identifier that can be used for tracking progress on the request.
  This is an asynchronous function that will trigger the **Async Social** event during progress and when finished.

<br>

**Syntax:**

```gml
FirebaseAuthentication_RefreshUserData()
```

<br>

**Returns:**

```gml
Real (Asynchronous Listener ID)
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"FirebaseAuthentication_RefreshUserData"`|
|listener|real|The asynchronous listener ID.|
|status|real|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|string|A json formatted string with the **recaptchaSiteKey** value (if status == 200) **<strong>:eight_pointed_black_star: OPTIONAL** </strong>|
|errorMessage|string|The readable error message **<strong>:eight_pointed_black_star: OPTIONAL** </strong>|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_RefreshUserData();
```
  In the code above we attempt to refresh the current user&#39;s data. The function call will then return a listener ID (`listenerId`) that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "FirebaseAuthentication_RefreshUserData")
{
    if (async_load[? "status"] == 200)
    {
        var data = json_decode(async_load[? "value"]);
        show_debug_message(data);
    }
    else
    {
        show_debug_message(async_load[? "errorMessage"]);
    }
}
```
  The code above matches the response against the correct event **type** , checks for a **status** value of `200` meaning that it was successful and logs the result of the task.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseAuthentication_SendEmailVerification">FirebaseAuthentication_SendEmailVerification

  This function sends an email verification to the current user (used for [Email](LogIns_Authentication#Email_Authentication) based authentication) and returns a listener identifier that can be used for tracking progress on the request.
  This is an asynchronous function that will trigger the **Async Social** event during progress and when finished.

<br>

**Syntax:**

```gml
FirebaseAuthentication_SendEmailVerification(email)
```

|Argument|Type|Description|
|----|----|----|
|email|string|The email to be verified.|

<br>

**Returns:**

```gml
Real (Asynchronous Listener ID)
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"FirebaseAuthentication_SendEmailVerification"`|
|listener|real|The asynchronous listener ID.|
|status|real|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|errorMessage|string|The readable error message **<strong>:eight_pointed_black_star: OPTIONAL** </strong>|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_SendEmailVerification();
```
  In the code above we attempt to send an email verification to the current user. The function call will then return a listener ID (`listenerId`) that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "FirebaseAuthentication_RefreshUserData")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("Email verification succeeded");
    }
    else
    {
        show_debug_message(async_load[? "errorMessage"]);
    }
}
```
  The code above matches the response against the correct event **type** , checks for a **status** value of `200` meaning that it was successful and logs the result of the task.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseAuthentication_SendPasswordResetEmail">FirebaseAuthentication_SendPasswordResetEmail

  This function sends a password reset email to the current user (used for [Email](LogIns_Authentication#Email_Authentication) based authentication) and returns a listener identifier that can be used for tracking progress on the request.
  This is an asynchronous function that will trigger the **Async Social** event during progress and when finished.

<br>

**Syntax:**

```gml
FirebaseAuthentication_SendPasswordResetEmail(email)
```

|Argument|Type|Description|
|----|----|----|
|email|string|The email to send the password reset email to.|

<br>

**Returns:**

```gml
Real (Asynchronous Listener ID)
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"FirebaseAuthentication_SendPasswordResetEmail"`|
|listener|real|The asynchronous listener ID.|
|status|real|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|string|The return value (if status == 200) **<strong>:eight_pointed_black_star: OPTIONAL** </strong>|
|errorMessage|string|The readable error message **<strong>:eight_pointed_black_star: OPTIONAL** </strong>|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_SendPasswordResetEmail("myemail@example.com");
```
  In the code above we attempt to send a password reset email to the current user. The function call will then return a listener ID (`listenerId`) that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "FirebaseAuthentication_SendPasswordResetEmail")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("Email verification succeeded");
    }
    else
    {
        show_debug_message(async_load[? "errorMessage"]);
    }
}
```
  The code above matches the response against the correct event **type** , checks for a **status** value of `200` meaning that it was successful and logs the result of the task.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseAuthentication_SendVerificationCode">FirebaseAuthentication_SendVerificationCode

  This function sends a verification code and requests for a **sessionInfo** ****** key (used for [Phone](LogIns_Authentication#Phone Authentication) based authentication), it then returns a listener identifier that can be used for tracking progress on the request.
  This is an asynchronous function that will trigger the **Async Social** event during progress and when finished.

<br>

**Syntax:**

```gml
FirebaseAuthentication_SendVerificationCode(phoneNumber, recaptchaToken)
```

|Argument|Description|
|----|----|
|phoneNumber|The phone number to send the verification code to, including country code (ie.: `"+44123456789"`)|
|recaptchaToken|The recaptcha token (obtained from solving the reCAPTCHA puzzle).|

<br>

**Returns:**

```gml
Real (Asynchronous Listener ID)
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"FirebaseAuthentication_SendVerificationCode"`|
|listener|real|The asynchronous listener ID.|
|status|real|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|string|A json formatted string with the **sessionInfo** ****** value (if status == 200) **<strong>:eight_pointed_black_star: OPTIONAL** </strong>|
|errorMessage|string|The readable error message **<strong>:eight_pointed_black_star: OPTIONAL** </strong>|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_SendVerificationCode(phoneNumber, recaptchaToken);
```
  In the code above we attempt to send a verification code to the current user. The function call will then return a listener ID (`listenerId`) that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "FirebaseAuthentication_SendVerificationCode")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("Verification code sent!");
    }
    else
    {
        show_debug_message(async_load[? "errorMessage"]);
    }
}
```
  The code above matches the response against the correct event **type** , checks for a **status** value of `200` meaning that it was successful and logs the result of the task.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseAuthentication_SignIn_Anonymously">FirebaseAuthentication_SignIn_Anonymously

  This function signs in a user anonymously and returns a listener identifier that can be used for tracking progress on the request.
  This is an asynchronous function that will trigger the **Async Social** event during progress and when finished.

<br>

**Syntax:**

```gml
FirebaseAuthentication_SignIn_Anonymously()
```

<br>

**Returns:**

```gml
Real (Asynchronous Listener ID)
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"FirebaseAuthentication_SignIn_Anonymously"`|
|listener|real|The asynchronous listener ID.|
|status|real|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|string|A json formatted string with the user's raw data ****** (if status == 200) **<strong>:eight_pointed_black_star: OPTIONAL** </strong>|
|errorMessage|string|The readable error message **<strong>:eight_pointed_black_star: OPTIONAL** </strong>|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_SignIn_Anonymously();
```
  In the code above we attempt to sign in the current user anonymously. The function call will then return a listener ID (`listenerId`) that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "FirebaseAuthentication_SignIn_Anonymously")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("Signed in successfully!");
    }
    else
    {
        show_debug_message(async_load[? "errorMessage"]);
    }
}
```
  The code above matches the response against the correct event **type** , checks for a **status** value of `200` meaning that it was successful and logs the result of the task.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseAuthentication_SignIn_Email">FirebaseAuthentication_SignIn_Email

  This function signs in a user with an email and password (used for [Email](LogIns_Authentication#Email_Authentication) based authentication) and returns a listener identifier that can be used for tracking progress on the request.
  This is an asynchronous function that will trigger the **Async Social** event during progress and when finished.

<br>

**Syntax:**

```gml
FirebaseAuthentication_SignIn_Email(email, pass)
```

|Argument|Tyoe|Description|
|----|----|----|
|email|string|The email to sign in with.|
|pass|string|The password associated with the email above (not the actual email's password).|

<br>

**Returns:**

```gml
Real (Asynchronous Listener ID)
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"FirebaseAuthentication_SignIn_Email"`|
|listener|real|The asynchronous listener ID.|
|status|real|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|string|A json formatted string with the user's raw data ****** (if status == 200) **<strong>:eight_pointed_black_star: OPTIONAL** </strong>|
|errorMessage|string|The readable error message **<strong>:eight_pointed_black_star: OPTIONAL** </strong>|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_SignIn_Email("myemail@example.com", "mypass123!");
```
  In the code above we attempt to sign in the current user using an email/password. The function call will then return a listener ID (`listenerId`) that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "FirebaseAuthentication_SignIn_Email")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("Signed in successfully!");
    }
    else
    {
        show_debug_message(async_load[? "errorMessage"]);
    }
}
```
  The code above matches the response against the correct event **type** , checks for a **status** value of `200` meaning that it was successful and logs the result of the task.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseAuthentication_SignIn_OAuth">FirebaseAuthentication_SignIn_OAuth

  This function signs in a user with an OAuth credential (used for [Apple](LogIns_Authentication#Apple Authentication), [Facebook](LogIns_Authentication#Facebook Authentication), [Google](LogIns_Authentication#Google Authentication) and [GooglePlay](LogIns_Authentication#Google_Play_Services_Authentication) based authentications) and returns a listener identifier that can be used for tracking progress on the request.
  This is an asynchronous function that will trigger the **Async Social** event during progress and when finished.

<br>

**Syntax:**

```gml
FirebaseAuthentication_SignIn_OAuth(token, token_kind, provider, [redirect_uri])
```

|Argument|Type|Description|
|----|----|----|
|token|string|The provider token.|
|token_kind|string|One of the provided strings `"id_token"`, `"access_token"` or `"serverAuthCode"`|
|provider|string|The provider identifier (ie.: `"apple.com"`, `"google.com"`, etc)|
|redirect_uri|string|:eight_pointed_black_star: OPTIONAL The redirect URI if using REST API (can be checked on the Firebase Console for your provider)|

<br>

**Returns:**

```gml
Real (Asynchronous Listener ID)
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"FirebaseAuthentication_SignIn_OAuth"`|
|listener|real|The asynchronous listener ID.|
|status|real|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|string|A json formatted string with the user's raw data ****** (if status == 200) **<strong>:eight_pointed_black_star: OPTIONAL** </strong>|
|errorMessage|string|The readable error message **<strong>:eight_pointed_black_star: OPTIONAL** </strong>|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_SignIn_OAuth(token, token_kind, provider, redirect_uri);
```
  In the code above we attempt to sign in the current user using an OAuth credential. The function call will then return a listener ID (`listenerId`) that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "type"] == "FirebaseAuthentication_SignIn_OAuth")
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("Signed in successfully!");
    }
    else
    {
        show_debug_message(async_load[? "errorMessage"]);
    }
}
```
  The code above matches the response against the correct event **type** , checks for a **status** value of `200` meaning that it was successful and logs the result of the task.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseAuthentication_SignInWithCustomToken">FirebaseAuthentication_SignInWithCustomToken

  This function tries to sign in a user with a given custom token. Use this function after you retrieve a Firebase Auth Custom Token from your server (used with [Custom](LogIns_Authentication#Custom Authentication) authentication). The function returns a listener identifier that can be used for tracking progress on the request.
  This is an asynchronous function that will trigger the **Async Social** event during progress and when finished.

<br>

**Syntax:**

```gml
FirebaseAuthentication_SignInWithCustomToken(customToken)
```

|Argument|Type|Description|
|----|----|----|
|customToken|string|The user's Firebase custom token.|

<br>

**Returns:**

```gml
Real (Asynchronous Listener ID)
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"FirebaseAuthentication_SignInWithCustomToken"`|
|listener|real|The asynchronous listener ID.|
|status|real|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|string|A json formatted string with the user's raw data ****** (if status == 200) **<strong>:eight_pointed_black_star: OPTIONAL** </strong>|
|errorMessage|string|The readable error message **<strong>:eight_pointed_black_star: OPTIONAL** </strong>|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_SignIn_OAuth(token, token_kind, provider, redirect_uri);
```
  In the code above we attempt to sign in the current user using an OAuth credential. The function call will then return a listener ID (`listenerId`) that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "id"] == listenerId)
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("Signed in successfully!");
    }
    else
    {
        show_debug_message(async_load[? "errorMessage"]);
    }
}
```
  The code above matches the response against the correct event listener **id** , checks for a **status** value of `200` meaning that it was successful and logs the result of the task.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseAuthentication_SignInWithPhoneNumber">FirebaseAuthentication_SignInWithPhoneNumber

  This function signs in a user with a phone number (used for [Phone](LogIns_Authentication#Phone Authentication) based authentication) and returns a listener identifier that can be used for tracking progress on the request.
  This is an asynchronous function that will trigger the **Async Social** event during progress and when finished.

<br>

**Syntax:**

```gml
FirebaseAuthentication_SignInWithPhoneNumber(phone, code, sessionInfo)
```

|Argument|Type|Description|
|----|----|----|
|phone|string|The phone number, including country code (ie.: `"+44123456789"`)|
|code|string|The code from the SMS.|
|session_info|string|Session info from the re-captcha puzzle.|

<br>

**Returns:**

```gml
Real (Asynchronous Listener ID)
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"FirebaseAuthentication_SignInWithPhoneNumber"`|
|listener|real|The asynchronous listener ID.|
|status|real|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|string|A json formatted string with the user's raw data ****** (if status == 200) **<strong>:eight_pointed_black_star: OPTIONAL** </strong>|
|errorMessage|string|The readable error message **<strong>:eight_pointed_black_star: OPTIONAL** </strong>|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_SignInWithPhoneNumber(phone, code, sessionInfo);
```
  In the code above we attempt to sign in the current user using a phone number. The function call will then return a listener ID (`listenerId`) that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "id"] == listenerId)
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("Signed in successfully!");
    }
    else
    {
        show_debug_message(async_load[? "errorMessage"]);
    }
}
```
  The code above matches the response against the correct event listener **id** , checks for a **status** value of `200` meaning that it was successful and logs the result of the task.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseAuthentication_SignOut">FirebaseAuthentication_SignOut

  This function signs out the current user.

<br>

**Syntax:**

```gml
FirebaseAuthentication_SignOut()
```

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
FirebaseAuthentication_SignOut();
```
  The code above will log the current user out of the Firebase Authentication system.

<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseAuthentication_SignUp_Email">FirebaseAuthentication_SignUp_Email

  This functions signs up a user with an email and password (used for [Email](LogIns_Authentication#Email_Authentication) based authentication) and returns a listener identifier that can be used for tracking progress on the request.
  This is an asynchronous function that will trigger the **Async Social** event during progress and when finished.

<br>

**Syntax:**

```gml
FirebaseAuthentication_SignUp_Email(email, pass)
```

|Argument|Type|Description|
|----|----|----|
|email|string|The email to to be used during sign-up.|
|pass|string|The password to be associated with the email provided (not the actual email's password)|

<br>

**Returns:**

```gml
Real (Asynchronous Listener ID)
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"FirebaseAuthentication_SignUp_Email"`|
|listener|real|The asynchronous listener ID.|
|status|real|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|string|A json formatted string with the user's raw data ****** (if status == 200) **<strong>:eight_pointed_black_star: OPTIONAL** </strong>|
|errorMessage|string|The readable error message **<strong>:eight_pointed_black_star: OPTIONAL** </strong>|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_SignUp_Email("myemail@example.com", "mypass123!");
```
  In the code above we attempt to sign up the current user using an email and password. The function call will then return a listener ID (`listenerId`) that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "id"] == listenerId)
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("Signed up successfully!");
    }
    else
    {
        show_debug_message(async_load[? "errorMessage"]);
    }
}
```
  The code above matches the response against the correct event listener **id** , checks for a **status** value of `200` meaning that it was successful and logs the result of the task.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="FirebaseAuthentication_UnlinkProvider">FirebaseAuthentication_UnlinkProvider

  This function unlinks a provider from the current user and returns a listener identifier that can be used for tracking progress on the request.
  This is an asynchronous function that will trigger the **Async Social** event during progress and when finished.

<br>

**Syntax:**

```gml
FirebaseAuthentication_UnlinkProvider(provider_identifer)
```

|Argument|Description|
|----|----|
|provider_identifer|The provider identifier (e.g. `"apple.com"`, `"google.com"`, `"phone"`, etc)|

<br>

**Returns:**

```gml
Real (Asynchronous Listener ID)
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"FirebaseAuthentication_UnlinkProvider"`|
|listener|real|The asynchronous listener ID.|
|status|real|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|errorMessage|string|The readable error message **<strong>:eight_pointed_black_star: OPTIONAL** </strong>|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_UnlinkProvider("apple.com");
```
  In the code above we attempt to unlink the provider `&quot;apple.com&quot;` from the current user. The function call will then return a listener ID (`listenerId`) that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "id"] == listenerId)
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("Unliked provider successfully!");
    }
    else
    {
        show_debug_message(async_load[? "errorMessage"]);
    }
}
```
  The code above matches the response against the correct event listener **id** , checks for a **status** value of `200` meaning that it was successful and logs the result of the task.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="SDKFirebaseAuthentication_LinkWithGameCenter">SDKFirebaseAuthentication_LinkWithGameCenter

  This function links a Game Center account to the current user (used for [GameCenter](LogIns_Authentication#GameCenter Authentication) based authentication) and returns a listener identifier that can be used for tracking progress on the request.
  This is an asynchronous function that will trigger the **Async Social** event during progress and when finished.

> **:warning: IMPORTANT**
>
>  This function is only available on iOS.

<br>

**Syntax:**

```gml
SDKFirebaseAuthentication_LinkWithGameCenter()
```

<br>

**Returns:**

```gml
Real (Asynchronous Listener ID)
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"FirebaseAuthentication_LinkWithGameCenter"`|
|listener|real|The asynchronous listener ID.|
|status|real|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|string|A json formatted string with the user's raw data ****** (if status == 200) **<strong>:eight_pointed_black_star: OPTIONAL** </strong>|
|errorMessage|string|The readable error message **<strong>:eight_pointed_black_star: OPTIONAL** </strong>|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_LinkWithGameCenter();
```
  In the code above we attempt to link the current user to a game center account. The function call will then return a listener ID (`listenerId`) that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "id"] == listenerId)
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("Account linked successfully!");
    }
    else
    {
        show_debug_message(async_load[? "errorMessage"]);
    }
}
```
  The code above matches the response against the correct event listener **id** , checks for a **status** value of `200` meaning that it was successful and logs the result of the task.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="SDKFirebaseAuthentication_LinkWithProvider">SDKFirebaseAuthentication_LinkWithProvider

  This function links the user account with a specific provider (the user needs to be signed in) and returns a listener identifier that can be used for tracking progress on the request.
  This is an asynchronous function that will trigger the **Async Social** event during progress and when finished.

> **:warning: IMPORTANT**
>
> This function is only available on Android, iOS and Web.

<br>

**Syntax:**

```gml
SDKFirebaseAuthentication_LinkWithProvider(provider)
```

|Argument|Type|Description|
|----|----|----|
|provider|string|The provider identifier (ie.: `"apple.com"`, `"google.com"`, etc)|

<br>

**Returns:**

```gml
Real (Asynchronous Listener ID)
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"SDKFirebaseAuthentication_LinkWithProvider"`|
|listener|real|The asynchronous listener ID.|
|status|real|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|string|A json formatted string with the user's raw data ****** (if status == 200) **<strong>:eight_pointed_black_star: OPTIONAL** </strong>|
|errorMessage|string|The readable error message **<strong>:eight_pointed_black_star: OPTIONAL** </strong>|

<br>

**Example:**

```gml
listenerId = SDKFirebaseAuthentication_LinkWithProvider("apple.com");
```
  In the code above we attempt to link the current user to the `&quot;apple.com&quot;` provider (see [Apple](LogIns_Authentication#Apple Authentication) for more information on this authentication method). The function call will then return a listener ID (`listenerId`) that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "id"] == listenerId)
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("Account linked successfully!");
    }
    else
    {
        show_debug_message(async_load[? "errorMessage"]);
    }
}
```
  The code above matches the response against the correct event listener **id** , checks for a **status** value of `200` meaning that it was successful and logs the result of the task.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="SDKFirebaseAuthentication_ReauthenticateWithGameCenter">SDKFirebaseAuthentication_ReauthenticateWithGameCenter

  This function re-authenticates the user using a Game Center account (used for [GameCenter](LogIns_Authentication#GameCenter Authentication) based authentication) and returns a listener identifier that can be used for tracking progress on the request.
  This is an asynchronous function that will trigger the **Async Social** event during progress and when finished.

> **:warning: IMPORTANT**
>
>  This function is only available on iOS.

<br>

**Syntax:**

```gml
SDKFirebaseAuthentication_ReauthenticateWithGameCenter()
```

<br>

**Returns:**

```gml
Real (Asynchronous Listener ID)
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"FirebaseAuthentication_ReauthenticateWithGameCenter"`|
|listener|real|The asynchronous listener ID.|
|status|real|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|string|A json formatted string with the user's raw data ****** (if status == 200) **<strong>:eight_pointed_black_star: OPTIONAL** </strong>|
|errorMessage|string|The readable error message **<strong>:eight_pointed_black_star: OPTIONAL** </strong>|

<br>

**Example:**

```gml
listenerId = FirebaseAuthentication_ReauthenticateWithGameCenter();
```
  In the code above we attempt to re-authenticate the current user using a game center account. The function call will then return a listener ID (`listenerId`) that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "id"] == listenerId)
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("Account linked successfully!");
    }
    else
    {
        show_debug_message(async_load[? "errorMessage"]);
    }
}
```
  The code above matches the response against the correct event listener **id** , checks for a **status** value of `200` meaning that it was successful and logs the result of the task.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="SDKFirebaseAuthentication_ReauthenticateWithProvider">SDKFirebaseAuthentication_ReauthenticateWithProvider

  This function re-authenticates the user account with a specific provider (the user needs to be signed in) and returns a listener identifier that can be used for tracking progress on the request.
  This is an asynchronous function that will trigger the **Async Social** event during progress and when finished.

> **:warning: IMPORTANT**
>
> This function is only available on Android, iOS and Web.

<br>

**Syntax:**

```gml
SDKFirebaseAuthentication_ReauthenticateWithProvider(provider)
```

|Argument|Type|Description|
|----|----|----|
|provider|string|The provider identifier (ie.: `"apple.com"`, `"google.com"`, etc)|

<br>

**Returns:**

```gml
Real (Asynchronous Listener ID)
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"SDKFirebaseAuthentication_ReauthenticateWithProvider"`|
|listener|real|The asynchronous listener ID.|
|status|real|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|string|A json formatted string with the user's raw data ****** (if status == 200) **<strong>:eight_pointed_black_star: OPTIONAL** </strong>|
|errorMessage|string|The readable error message **<strong>:eight_pointed_black_star: OPTIONAL** </strong>|

<br>

**Example:**

```gml
listenerId = SDKFirebaseAuthentication_ReauthenticateWithProvider("apple.com");
```
  In the code above we attempt to re-authenticate the current user to the `&quot;apple.com&quot;` provider (see [Apple](LogIns_Authentication#Apple Authentication) for more information on this authentication method). The function call will then return a listener ID (`listenerId`) that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "id"] == listenerId)
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("Account re-authenticated successfully!");
    }
    else
    {
        show_debug_message(async_load[? "errorMessage"]);
    }
}
```
  The code above matches the response against the correct event listener **id** , checks for a **status** value of `200` meaning that it was successful and logs the result of the task.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="SDKFirebaseAuthentication_SignIn_GameCenter">SDKFirebaseAuthentication_SignIn_GameCenter

  This function signs in the current user with a Game Center account (used for [GameCenter](LogIns_Authentication#GameCenter Authentication) based authentication) and returns a listener identifier that can be used for tracking progress on the request.
  This is an asynchronous function that will trigger the **Async Social** event during progress and when finished.

> **:warning: IMPORTANT**
>
>  This function is only available on iOS.

<br>

**Syntax:**

```gml
SDKFirebaseAuthentication_SignIn_GameCenter()
```

<br>

**Returns:**

```gml
Real (Asynchronous Listener ID)
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"SDKFirebaseAuthentication_SignIn_GameCenter"`|
|listener|real|The asynchronous listener ID.|
|status|real|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|string|A json formatted string with the user's raw data ****** (if status == 200) **<strong>:eight_pointed_black_star: OPTIONAL** </strong>|
|errorMessage|string|The readable error message **<strong>:eight_pointed_black_star: OPTIONAL** </strong>|

<br>

**Example:**

```gml
listenerId = SDKFirebaseAuthentication_SignIn_GameCenter();
```
  In the code above we attempt to sign in the current using a game center account. The function call will then return a listener ID (`listenerId`) that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "id"] == listenerId)
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("Account linked successfully!");
    }
    else
    {
        show_debug_message(async_load[? "errorMessage"]);
    }
}
```
  The code above matches the response against the correct event listener **id** , checks for a **status** value of `200` meaning that it was successful and logs the result of the task.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="SDKFirebaseAuthentication_SignInWithProvider">SDKFirebaseAuthentication_SignInWithProvider

  This function signs in the user using the browser account native to a specific provider and returns a listener identifier that can be used for tracking progress on the request.
  This is an asynchronous function that will trigger the **Async Social** event during progress and when finished.

> **:warning: IMPORTANT**
>
> This function is only available on Android, iOS and Web.

<br>

**Syntax:**

```gml
SDKFirebaseAuthentication_SignInWithProvider(provider)
```

|Argument|Type|Description|
|----|----|----|
|provider|string|The provider identifier (ie.: `"apple.com"`, `"google.com"`, etc)|

<br>

**Returns:**

```gml
Real (Asynchronous Listener ID)
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|The string `"SDKFirebaseAuthentication_SignInWithProvider"`|
|listener|real|The asynchronous listener ID.|
|status|real|The HTTP status response code (see [reference](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes))|
|value|string|A json formatted string with the user's raw data ****** (if status == 200) **<strong>:eight_pointed_black_star: OPTIONAL** </strong>|
|errorMessage|string|The readable error message **:eight_pointed_black_star: OPTIONAL** |

<br>

**Example:**

```gml
listenerId = SDKFirebaseAuthentication_SignInWithProvider("apple.com");
```
  In the code above we attempt to sign in the current user using the `&quot;apple.com&quot;` provider (see [Apple](LogIns_Authentication#Apple Authentication) for more information on this authentication method). The function call will then return a listener ID (`listenerId`) that can be used inside an [Async Social](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) event.

```gml
if (async_load[? "id"] == listenerId)
{
    if (async_load[? "status"] == 200)
    {
        show_debug_message("User signed in successfully!");
    }
    else
    {
        show_debug_message(async_load[? "errorMessage"]);
    }
}
```
  The code above matches the response against the correct event listener **id** , checks for a **status** value of `200` meaning that it was successful and logs the result of the task.


<br><br>

---