<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="Metrics">Metrics

  The [Metrics Interface](https://dev.epicgames.com/docs/game-services/eos-metrics-interface) tracks your game&#39;s usage and populates the  **Game Analytics dashboard**  in the  **Developer Portal** . This data includes active, online instances of the game&#39;s client and server, and past sessions played by local players.

## Functions

  These functions are provided for handling metrics:

* [EpicGames_Metrics_BeginPlayerSession](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Metrics\EOS_Metrics_BeginPlayerSession.htm)
* [EpicGames_Metrics_EndPlayerSession](#EpicGames_Metrics_EndPlayerSession)

## Constants

  These are the constants used by this API:

* [EpicGames AccountId Type](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Metrics\Constants\EpicGames_AccountId_Type.htm)
* [EpicGames Controller Type](Metrics_Constants#EpicGames_Controller_Type)


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Metrics_BeginPlayerSession">EpicGames_Metrics_BeginPlayerSession

  Logs the start of a new game session for a local player. The game client should call this function whenever it joins into a new multiplayer, peer-to-peer or single player game session. Each call to [EpicGames_Metrics_BeginPlayerSession](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Metrics\EpicGames_Metrics_BeginPlayerSession.htm) must be matched with a corresponding call to [EpicGames_Metrics_EndPlayerSession](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Metrics\EpicGames_Metrics_EndPlayerSession.htm).

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Metrics_BeginPlayerSession](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Metrics/EOS_Metrics_BeginPlayerSession/index.html)

<br>

**Syntax:**

```gml
EpicGames_Metrics_BeginPlayerSession(accountID, DisplayName, AccountIdType, ControllerType, ServerIp, GameSessionId)
```

|Argument|Type|Description|
|----|----|----|
|accountID|string|An Epic Account ID. Set this field when AccountIdType is set to `EpicGames_MAIT_Epic`.|
|DisplayName|string|The in-game display name for the user.|
|AccountIdType|[EpicGames AccountId Type](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Metrics\Constants\EpicGames_AccountId_Type.htm)|Account ID type that is set in the union.|
|ControllerType|[EpicGames Controller Type](Metrics_Constants#EpicGames_Controller_Type)|The user's game controller type.|
|ServerIp|string|IP address of the game server hosting the game session. For a localhost session, set to `undefined`. If both IPv4 and IPv6 addresses are available, use the **IPv6** address.|
|GameSessionId|string|Optional, application-defined custom match session identifier. If the identifier is not used, set to `undefined` which will be shown in the Played Sessions listing at the user profile dashboard.|

<br>

**Returns:**

```gml
struct
```

|key|type|Description|
|----|----|----|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|

<br>

**Example:**

```gml
var struct = EpicGames_Metrics_BeginPlayerSession(
        AccountID,
        "YYEpicGames",
        EpicGames_MAIT_Epic,
        EpicGames_UCT_MouseKeyboard,
        "No Server",
        "AnyRandomIDString")

if(struct.status != EpicGames_Success)
{
    show_debug_message("EpicGames_Metrics_BeginPlayerSession Failed")
}

```
  The above code will show an example of how the function should be used.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="EpicGames_Metrics_EndPlayerSession">EpicGames_Metrics_EndPlayerSession

  Logs the end of a game session for a local player. Call once when the game client leaves the active game session. Each call to [EpicGames_Metrics_BeginPlayerSession](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Metrics\EpicGames_Metrics_BeginPlayerSession.htm) must be matched with a corresponding call to [EpicGames_Metrics_EndPlayerSession](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Metrics\EpicGames_Metrics_EndPlayerSession.htm).

> **:eight_pointed_black_star: EXTERNAL**
>
> A wrapper around [EOS_Metrics_EndPlayerSession](https://dev.epicgames.com/docs/services/en-US/API/Members/Functions/Metrics/EOS_Metrics_EndPlayerSession/index.html)

<br>

**Syntax:**

```gml
EpicGames_Metrics_EndPlayerSession(accountID,AccountIdType)
```

|Argument|Type|Description|
|----|----|----|
|accountID|string|Set this field when AccountIdType is set to `EpicGames_MAIT_Epic`|
|AccountIdType|real|The Account ID type that is set in the union|

<br>

**Returns:**

```gml
struct
```

|key|type|Description|
|----|----|----|
|status|[EResult](EpicGames_Result#Heading)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|string|Text representation of the status code|

<br>

**Example:**

```gml
var struct = EpicGames_Metrics_EndPlayerSession(AccountID,EpicGames_MAIT_Epic)
show_debug_message("EpicGames_Metrics_EndPlayerSession: " + string(struct.status_message))
```
  The above code will show an example of how the function should be used.


<br><br>

---