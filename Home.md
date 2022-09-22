
  <h1>LocalPushNotification_Cancel</h1>
  <p><span><span>This function will cancel a previously registered notification (using the function <a href="LocalPushNotification_Create.htm">LocalPushNotification_Create</a>), so the notification will not trigger its callback anymore.</span></span></p>
  <h4>Syntax:</h4>
  
```gml
LocalPushNotification_Cancel(uid);
```
  <table>
    <colgroup>
      <col>
      <col>
      <col>
    </colgroup>
    <tbody>
      <tr>
        <th>Argument</th>
        <th>Type</th>
        <th>Description</th>
      </tr>
      <tr>
        <td>uid</td>
        <td>string</td>
        <td>The notification’s unique identification string</td>
      </tr>
    </tbody>
  </table>
  <p> </p>
  <h4>Returns:</h4>
  
```gml
N/A
```
  <p> </p>
  <h4>Example:</h4>
  
```gml
var _data = { name: "John", age: 12 };
    LocalPushNotification_Create("1 hour", 3600, "Hello", json_stringify(_data));
    
    // Later in the code
    
    LocalPushNotification_Create("1 hour");
  
```
  <p>This will create a notification similar to the code sample of the <a href="LocalPushNotification_Create.htm">LocalPushNotification_Create</a> function and afterwards will cancel the notifications. Meaning the notification will no longer trigger its callback event.</p>
  <p> </p>
  <p> </p>



  <h1>LocalPushNotification_Create</h1>
  <p><span>This function creates a new push notification that will trigger after a given amount of time as passed with a given unique identifier. This unique identification string can be whatever the developer wants and is used to access the notification afterwards (for cancelling it, <a href="LocalPushNotification_Cancel.htm">LocalPushNotification_Cancel</a>).</span></p>
  <p><span>This function doesn&#39;t return any value but triggers an <a href="https://manual-en.yoyogames.com/#t=The_Asset_Editors%2FObject_Properties%2FAsync_Events%2FPush_Notifications.htm">Async Push Notification Event</a> callback when the task is completed.</span></p>
  <p class="note"><span class="note">NOTE</span> <span>Notifications work at an OS level meaning they will still fire if your application is in the background or closed.</span></p>
  <h4>Syntax:</h4>
  
```gml
LocalPushNotification_Create(uid, seconds, title, message, data);
```
  <table>
    <colgroup>
      <col>
      <col>
      <col>
    </colgroup>
    <tbody>
      <tr>
        <th>Argument</th>
        <th>Type</th>
        <th>Description</th>
      </tr>
      <tr>
        <td>uid</td>
        <td>string</td>
        <td>The notification’s unique identification string</td>
      </tr>
      <tr>
        <td>seconds</td>
        <td>real</td>
        <td>The number of seconds the notification should be delayed by</td>
      </tr>
      <tr>
        <td>title</td>
        <td>string</td>
        <td>The title shown in the OS notification</td>
      </tr>
      <tr>
        <td>message</td>
        <td>string</td>
        <td>The body text shown in the OS notification</td>
      </tr>
      <tr>
        <td>data</td>
        <td>string</td>
        <td>The data string to be attached to the notification. Note that this string can<br>
          be anything including an array/struct as long as it is in string format</td>
      </tr>
    </tbody>
  </table>
  <p> </p>
  <h4>Returns:</h4>
  
```gml
N/A
```
  <p> </p>
  <h4>Triggers:</h4>
  
```gml
Asynchronous Push Notification Event
```
  <table>
    <colgroup>
      <col style="width: 109px;">
      <col style="width: 129px;">
      <col style="width: 627px;">
    </colgroup>
    <tbody>
      <tr>
        <th colspan="3">async_load Contents</th>
      </tr>
      <tr>
        <th>Key</th>
        <th style="">Type</th>
        <th style="">Description</th>
      </tr>
      <tr>
        <td>type</td>
        <td style="">string</td>
        <td style="">The string value <code>&quot;Local&quot;</code></td>
      </tr>
      <tr>
        <td>id</td>
        <td style="">string</td>
        <td style="">The notification’s unique identification string</td>
      </tr>
      <tr>
        <td>title</td>
        <td style="">string</td>
        <td style=""><span>The notification’s title shown in the OS</span></td>
      </tr>
      <tr>
        <td>message</td>
        <td style="">string</td>
        <td style="">The notification’s body shown in the OS</td>
      </tr>
      <tr>
        <td>data</td>
        <td style="">real</td>
        <td style="">The data string passed into the notification creation function</td>
      </tr>
    </tbody>
  </table>
  <p> </p>
  <h4>Example:</h4>
  
```gml
var _data = { name: "John", age: 12 };
    LocalPushNotification_Create("5 seconds", 5, "Hello", json_stringify(_data));
```
  <p>This will create a notification with a delay of five seconds and will add some data to it (the data is a struct converted to string format using <a href="https://manual-en.yoyogames.com/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_stringify.htm">json_stringify</a>). This notification will then be handled in the<span> <a href="https://manual-en.yoyogames.com/#t=The_Asset_Editors%2FObject_Properties%2FAsync_Events%2FPush_Notifications.htm">Async Push Notification Event</a> </span><b><a href="https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm"><b></b></a></b>, as shown below.</p>
  
```gml
var _type = async_load[? "type");
    if (_type == "Local")
    {
        var _title = async_load[? "title"];
        var _message = async_load[? "message"];
    
        var _dataJson = async_load[? "data"];
        var _data = json_parse(_dataJson);
        show_debug_message(_data);
    }
  
```
  <p>In the example we are simply reading the information back from the notification converting the data into to a struct using the <a href="https://manual-en.yoyogames.com/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm">json_parse</a> method and then printig it as a debug message to the terminal.</p>
  <p> </p>
  <p> </p>
  <p> </p>



  <h1 style="font-size: 18pt">LocalPushNotification_iOS_Permission_Request</h1>
  <p><span></span><span>This function requests permission to show notifications to the user; this is required under iOS.</span></p>
  <p><span>This function doesn&#39;t return any value but triggers an <a href="https://manual-en.yoyogames.com/#t=The_Asset_Editors%2FObject_Properties%2FAsync_Events%2FPush_Notifications.htm">Async Push Notification Event</a> callback when the task is completed.</span></p>
  <p class="note"><span><span><span class="important">IMPORTANT</span> If no permission is given no notifications will be received.</span></span></p>
  <h4>Syntax:</h4>
  
```gml
LocalPushNotification_iOS_Permission_Request();
```
  <p> </p>
  <h4>Returns:</h4>
  
```gml
N/A
```
  <p> </p>
  <h4>Triggers:</h4>
  
```gml
Asynchronous Push Notification Event
```
  <table>
    <colgroup>
      <col style="width: 109px;">
      <col style="width: 129px;">
      <col style="width: 627px;">
    </colgroup>
    <tbody>
      <tr>
        <th colspan="3">async_load Contents</th>
      </tr>
      <tr>
        <th>Key</th>
        <th style="">Type</th>
        <th style="">Description</th>
      </tr>
      <tr>
        <td>type</td>
        <td style="">string</td>
        <td style="">The string value <code>&quot;LocalPushNotification_iOS_Permission_Request&quot;</code></td>
      </tr>
      <tr>
        <td>success</td>
        <td style="">real</td>
        <td style="">Whether or not the task succeeded</td>
      </tr>
      <tr>
        <td>value</td>
        <td style="">real</td>
        <td style="">Whether or not the permission has been granted</td>
      </tr>
    </tbody>
  </table>
  <p> </p>
  <h4>Example:</h4>
  
```gml
LocalPushNotification_iOS_Permission_Request();
```
  <p>This will request the user for local push notification permission. This callback will then be handled in the<span> <a href="https://manual-en.yoyogames.com/#t=The_Asset_Editors%2FObject_Properties%2FAsync_Events%2FPush_Notifications.htm">Async Push Notification Event</a> </span><b><a href="https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm"><b></b></a></b>, as shown below.</p>
  
```gml
var _type = async_load[? "type");
    if (_type == "LocalPushNotification_iOS_Permission_Request")
    {
        if (!async_load[?"success"])
        {
            // There was a problem while requesting for permission.
            show_debug_message("Something went wrong");
            return;
        }
            
    
        if(async_load[?"value"])
        {
            // At this point we know we have been authorized to deliver notifications to the user.
            global.have_permission = true;
        }
        else
        {
            // At this point we know we have been denided to deliver notifications to the user.
            global.have_permission = false;
        }
    }
  
```
  <p>In the example above we check if the request was successful providing a debug message if not and we check if the permissionwas given or denied. </p>
  <p> </p>
  <p> </p>



  <h1 style="font-size: 19pt">LocalPushNotification_iOS_Permission_Status</h1>
  <p>This function requests for the permission status. Note that it will not request the user for notification permission, instead it just queries the OS for the current permission status.<span></span></p>
  <p><span>This function doesn&#39;t return any value but triggers an <a href="https://manual-en.yoyogames.com/#t=The_Asset_Editors%2FObject_Properties%2FAsync_Events%2FPush_Notifications.htm">Async Push Notification Event</a> callback when the task is completed.</span></p>
  <p class="note"><span class="note">NOTE</span> <span>For requesting permission use <a href="LocalPushNotification_iOS_Permission_Request.htm">LocalPushNotification_iOS_Permission_Request</a>. </span></p>
  <h4>Syntax:</h4>
  
```gml
LocalPushNotification_iOS_Permission_Status();
```
  <p> </p>
  <h4>Returns:</h4>
  
```gml
N/A
```
  <p> </p>
  <h4>Triggers:</h4>
  
```gml
Asynchronous Push Notification Event
```
  <table>
    <colgroup>
      <col style="width: 109px;">
      <col style="width: 129px;">
      <col style="width: 627px;">
    </colgroup>
    <tbody>
      <tr>
        <th colspan="3">async_load Contents</th>
      </tr>
      <tr>
        <th>Key</th>
        <th style="">Type</th>
        <th style="">Description</th>
      </tr>
      <tr>
        <td>type</td>
        <td style="">string</td>
        <td style="">The string value <code>&quot;LocalPushNotification_iOS_Permission_Status&quot;</code></td>
      </tr>
      <tr>
        <td>success</td>
        <td style="">bool</td>
        <td style="">Whether or not the task succeeded</td>
      </tr>
      <tr>
        <td>value</td>
        <td style=""><a href="../Constants/PermissionStatus.htm">PermissionStatus</a></td>
        <td style="">The current notification permission status</td>
      </tr>
    </tbody>
  </table>
  <p> </p>
  <h4>Example:</h4>
  
```gml
LocalPushNotification_iOS_Permission_Status();
```
  <p>This will query the OS for the current permission status. This callback will then be handled in the<span> <a href="https://manual-en.yoyogames.com/#t=The_Asset_Editors%2FObject_Properties%2FAsync_Events%2FPush_Notifications.htm">Async Push Notification Event</a> </span><b><a href="https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm"><b></b></a></b>, as shown below.</p>
  
```gml
var _type = async_load[? "type");
    if (_type == "LocalPushNotification_iOS_Permission_Status")
    {
        iOS_permission_status =  async_load[? "value"];
        switch(iOS_permission_status)
        {
            case LocalPushNotification_iOS_Permission_Status_Authorized:
                // At this point we know we have been authorized to deliver notifications to the user.
                break;
            
            case LocalPushNotification_iOS_Permission_Status_Denied:
                // At this point we know we have been denided to deliver notifications to the user.
                break;
                
            case LocalPushNotification_iOS_Permission_Status_NotDetermined:
                // At this point we know we haven&#39;t requested for permissions just yet
                // We use this logic to request for the permission.
                LocalPushNotification_iOS_Permission_Request();
                break;
        }
    }
```
  <p>In the example we are check the event type against the string constant <code>LocalPushNotification_iOS_Permission_Status</code> and subsequentialy use a switch case on the value to determine what is the current status (see <a href="../Constants/PermissionStatus.htm">PermissionStatus</a>).</p>
  <p> </p>
  <p> </p>


