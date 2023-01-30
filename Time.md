<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="Time">Time

  Never miss the beat with a simple query to the server for precise time information.

## Functions

  The following function is provided for working with time:

* [GameJolt_Time](#GameJolt_Time)

## Structs

  Extra details on structs that are returned as time fetching results:

* [TimeData](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\GameJolt\API\Functions\Time\Structs\TimeData.htm)


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="GameJolt_Time">GameJolt_Time

  This function queries the time of the Game Jolt server.
  This is an asynchronous function that will trigger either the `callback_success` method (if task is successful) or the `callback_failed` method (if task fails).

<br>

**Syntax:**

```gml
GameJolt_Time([callback_success], [callback_failed])
```

|Argument|Type|Description|
|----|----|----|
|callback_success|method|The callback function executed if the request succeeds (a [TimeData](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\GameJolt\API\Functions\Time\Structs\TimeData.htm) struct is passed as argument) :eight_pointed_black_star: OPTIONAL|
|callback_failed|method|The callback function executed if the request fails (error message is passed as argument) :eight_pointed_black_star: OPTIONAL|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
GameJolt_Time(function(timeData)
    {
        var _timestamp = timeData.timestamp;
        var _timezone = timeData.timezone;
        var _year = timeData.year;
        var _month = timeData.month;
        var _day = timeData.day;
        var _hour = timeData.hour;
        var _minute = timeData.minute;
        var _second = timeData.second;

        if (timeData.hour > 0 && timeDate.hour < 3)
        {
            show_debug_message("It's too late, time to go to sleep!");
        }
    });

```
  The code sample above queries the time for the Game Jolt server and if it is too late show a sleeping message.


<br><br>

---