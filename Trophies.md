<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="Trophies">Trophies

  Feed into your player base&#39;s hunger for trophy hunting. Trophies will sync to their Game Jolt profile for all to see as badges of honor.

## Functions

  The following functions are provided for working with trophies:

* [GameJolt_Trophies_Fetch](#GameJolt_Trophies_Fetch)
* [GameJolt_Trophies_Fetch_All](#GameJolt_Trophies_Fetch_All)
* [GameJolt_Trophies_Remove](#GameJolt_Trophies_Remove)
* [GameJolt_Trophies_Update](#GameJolt_Trophies_Update)

## Structs

  Extra details on structs that are returned as trophy fetching results:

* [TrophyData](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\GameJolt\API\Functions\Trophies\Structs\TrophyData.htm)


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GameJolt_Trophies_Fetch">GameJolt_Trophies_Fetch

  This function fetches a trophy data (see [TrophyData](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\GameJolt\API\Functions\Trophies\Structs\TrophyData.htm)).
  This is an asynchronous function that will trigger either the `callback_success` method (if task is successful) or the `callback_failed` method (if task fails).

<br>

**Syntax:**

```gml
GameJolt_Trophies_Fetch(trophy_id, [callback_success], [callback_failed])
```

|Argument|Type|Description|
|----|----|----|
|trophy_id|real|The trophy identifier|
|callback_success|method|The callback function executed if the request succeeds (a [TrophyData](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\GameJolt\API\Functions\Trophies\Structs\TrophyData.htm) struct is passed as argument) :eight_pointed_black_star: OPTIONAL|
|callback_failed|method|The callback function executed if the request fails (error message is passed as argument) :eight_pointed_black_star: OPTIONAL|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
GameJolt_Trophies_Fetch(myTropyID,
    function(_trophyData)
    {
        var _id = _trophyData.id;
        var _title = _trophyData.title;
        var _description = _trophyData.description;
        var _difficulty = _trophyData.difficulty;
        var _image_url = _trophyData.image_url;
        var _achieved = _trophyData.achieved;

        show_debug_message("Trophy info: " + string(_trophyData));
    });

```
  The code sample above will fetch a single trophy data (see [TrophyData](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\GameJolt\API\Functions\Trophies\Structs\TrophyData.htm)) and print it to the debugger if the task succeeds.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GameJolt_Trophies_Fetch_All">GameJolt_Trophies_Fetch_All

  This function fetches an array of trophy data (see [TrophyData](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\GameJolt\API\Functions\Trophies\Structs\TrophyData.htm)).
  This is an asynchronous function that will trigger either the `callback_success` method (if task is successful) or the `callback_failed` method (if task fails).

<br>

**Syntax:**

```gml
GameJolt_Trophies_Fetch_All(achieved, [callback_success], [callback_failed])
```

|Argument|Type|Description|
|----|----|----|
|achieved|boolean|Whether or not to fetch only achieved trophies|
|callback_success|method|The callback function executed if the request succeeds (array of [TrophyData](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\GameJolt\API\Functions\Trophies\Structs\TrophyData.htm) structs is passed as argument) :eight_pointed_black_star: OPTIONAL|
|callback_failed|method|The callback function executed if the request fails (error message is passed as argument) :eight_pointed_black_star: OPTIONAL|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
GameJolt_Trophies_Fetch_All(true,
    function(trophiesArray)
    {
        var _trophyData = trophiesArray[0];

        var _id = _trophyData.id;
        var _title = _trophyData.title;
        var _description = _trophyData.description;
        var _difficulty = _trophyData.difficulty;
        var _image_url = _trophyData.image_url;
        var _achieved = _trophyData.achieved;

        show_debug_message("Trophy info: " + string(trophiesArray));
    });

```
  The code sample above will fetch all achieved trophies (see [TrophyData](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\GameJolt\API\Functions\Trophies\Structs\TrophyData.htm)) and print it to the debugger if the task succeeds.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GameJolt_Trophies_Remove">GameJolt_Trophies_Remove

  This function removes a previously achieved trophy for a particular user.
  This is an asynchronous function that will trigger either the `callback_success` method (if task is successful) or the `callback_failed` method (if task fails).

<br>

**Syntax:**

```gml
GameJolt_Trophies_Remove(trophy_id, [callback_success], [callback_failed])
```

|Argument|Type|Description|
|----|----|----|
|trophy_id|string|The trophy identifier|
|callback_success|method|The callback function executed when the request succeeds :eight_pointed_black_star: OPTIONAL|
|callback_failed|method|The callback function executed if the request fails (error message is passed as argument) :eight_pointed_black_star: OPTIONAL|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
if (cheating == true)
    GameJolt_Trophies_Remove(trophyID, function() { show_message_async("You were caught cheating!"); });
```
  The code sample above checks if the variable cheating is `true` and if so it removes the current trophy from the user and prints a message that he was caught cheating.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GameJolt_Trophies_Update">GameJolt_Trophies_Update

  This function sets a trophy as achieved for a particular user.
  This is an asynchronous function that will trigger either the `callback_success` method (if task is successful) or the `callback_failed` method (if task fails).

<br>

**Syntax:**

```gml
GameJolt_Trophies_Update(trophy_id, [callback_success], [callback_failed])
```

|gument|Type|Description|
|----|----|----|
|trophy_id|string|The trophy identifier|
|callback_success|method|The callback function executed when the request succeeds :eight_pointed_black_star: OPTIONAL|
|callback_failed|method|The callback function executed if the request fails (error message is passed as argument) :eight_pointed_black_star: OPTIONAL|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
if (completeGame == true)
    GameJolt_Trophies_Update(trophyID, function() { show_message_async("You reached the end of the game!"); });
```
  The code sample above checks if the user completed tjat game it updates the current trophy and prints a congratulations message.


<br><br>

---