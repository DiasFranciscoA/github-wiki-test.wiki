<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="StatData">StatData

  The stat data is represented by a struct and contains information for a specific stat. This struct is returned by the following functions:

* [EpicGames_Stats_CopyStatByIndex](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Stats\EpicGames_Stats_CopyStatByIndex.htm)
* [EpicGames_Stats_CopyStatByName](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\Stats\EpicGames_Stats_CopyStatByName.htm)

|Key|Type|Description|
|----|----|----|
|Name|string|Name of the stat.|
|StartTime|real|If not EpicGames_STATS_TIME_UNDEFINED then this is the POSIX timestamp for start time|
|EndTime|real|If not EpicGames_STATS_TIME_UNDEFINED then this is the POSIX timestamp for end time|
|Value|real|Current value for the stat|


<br><br>

---