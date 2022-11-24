<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="H5GamesAds_Interstitial">H5GamesAds_Interstitial

  This function defines a placement where an ad could show—an opportunity to show an ad. Whether an ad actually shows will depend on a number of things, including:

* The type of ad placement that you declared
      <ul>
        <li>Is this ad at the start of the game? Between levels? At a moment when the player has paused the game? etc.</li>
      </ul>

* Is this ad at the start of the game? Between levels? At a moment when the player has paused the game? etc.
* Whether a suitable ad exists for the current player, that is:
      <ul>
        <li>relevant to them</li>
        <li>consistent with their data privacy and consent settings</li>
      </ul>

* relevant to them
* consistent with their data privacy and consent settings
* How many ads the player has seen recently
* The control settings (e.g. ad frequency) you have configured for this game:
      <ul>
        <li>either as hints in the tag OR</li>
        <li>within AdSense (note the controls available in AdSense will evolve over time)</li>
      </ul>

* either as hints in the tag OR
* within AdSense (note the controls available in AdSense will evolve over time)

  The precise type that you use is important. As it can directly affect the kind of ad experience that will be shown (an interstitial versus a rewarded ad). But it can also have other less visible effects on behavior of the API. It's important that you specify the placement type correctly so the API can work optimally.

|Placement Type|Description|
|----|----|
|<code dir="ltr" translate="no">'start'</code>|Your game has loaded, the UI is visible and sound is enabled, the player can interact with the game, but the game play has not started yet.|
|<code dir="ltr" translate="no">'pause'</code>|The player pauses the game.|
|<code dir="ltr" translate="no">'next'</code>|The player navigates to the next level.|
|<code dir="ltr" translate="no">'browse'</code>|The player explores options outside of the game play.|

> **:information_source: NOTE**
>
> it&#39;s important to realize that a call to [H5GamesAds_Interstitial](#H5GamesAds_Interstitial) may not show an ad at all. It simply declares a place where an ad  *could*  be shown.

<br>

**Syntax:**

```gml
H5GamesAds_Interstitial(placement_type);
```

|Argument|Type|Description|
|----|----|----|
|placement_type|string|State of your game when the ad will be shown.|

<br>

**Returns:**

```gml
undefined
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|One of the following `"H5GamesAds_Interstitial_BreakDone"` - is always triggered; `"H5GamesAds_Interstitial_BeforeAd"` - only triggered if ad is shown; `"H5GamesAds_Interstitial_AfterAd"`- only triggered if ad is shown.|
|breakType|string|The type of break (passed to the function); see above.|
|breakStatus|string|The status of the ad; `"noAdPreloaded"`, `"viewed"`, `"frequencyCapped"`|
|breakFormat|string|The format of the ad; `"interstitial"`|

<br>

**Extended Example:**

```gml
H5GamesAds_Interstitial("next");
```
  With this function call we are defining the placement of an interstitial ad. The callback event can now be caught using the <span data-highlight-container="true"><span data-highlight="true">, with this example code:

```gml
switch(async_load[?"type"])
{
    case "H5GamesAds_Interstitial_BreakDone":
        var breakType = async_load[?"breakType"] // "start", "pause", "next", "browse"
        var breakStatus = async_load[?"breakStatus"] // "noAdPreloaded", "viewed", "frequencyCapped"
        var breakFormat = async_load[?"breakFormat"] // "interstitial"
    break

    case "H5GamesAds_Interstitial_BeforeAd":
    break

    case "H5GamesAds_Interstitial_AfterAd":
    break
}
```
  The function call triggers a bunch of events for each phase it is on. The event type `"H5GamesAds_Interstitial_BreakDone"` is always triggered even if the ad was not displayed and contains additional information.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="H5GamesAds_RewardVideo">H5GamesAds_RewardVideo

  This function defines a reward video placement, for requesting and displaying a reward ad.

> **:information_source: NOTE**
>
> It&#39;s important to realize that a call [H5GamesAds_RewardVideo](#H5GamesAds_RewardVideo) to may not show an ad at all. It simply declares a place where an ad  *could*  be shown.

> **:information_source: NOTE**
>
> If no video can be loaded this can result in an interstitial ad being shown.

<br>

**Syntax:**

```gml
H5GamesAds_RewardVideo();
```

<br>

**Returns:**

```gml
undefined
```

<br>

**Triggers:**

```gml
Asynchronous Social Event
```

|Key|Type|Description|
|----|----|----|
|type|string|One of the following `"H5GamesAds_RewardVideo_BreakDone"` - is always triggered; `"H5GamesAds_RewardVideo_BeforeAd"` - only triggered if ad is shown; `"H5GamesAds_RewardVideo_AfterAd"`- only triggered if ad is shown; `"H5GamesAds_RewardVideo_BeforeReward"`; `"H5GamesAds_RewardVideo_AdDismissed"` - only triggered if ad was dismissed; `"H5GamesAds_RewardVideo_AdViewed"` - only triggered if ad was watched completly (should reward).|
|breakType|string|The type of break (passed to the function); see above.|
|breakStatus|string|The status of the ad; `"noAdPreloaded"`, `"viewed"`, `"frequencyCapped"`|
|breakFormat|string|The format of the ad; `"interstitial"`, `"reward"`|

<br>

**Extended Example:**

```gml
H5GamesAds_RewardVideo();
```
  With this function call we are defining the placement of a reward video ad. The callback event can now be caught using the <span data-highlight-container="true"><span data-highlight="true">, with this example code:

```gml
switch(async_load[?"type"])
{
    case "H5GamesAds_RewardVideo_BreakDone":
        var breakType = async_load[?"breakType"]//"reward"
        var breakStatus = async_load[?"breakStatus"] // "noAdPreloaded", "viewed", "frequencyCapped"
        var breakFormat = async_load[?"breakFormat"] // "reward", "interstitial"
    break

    case "H5GamesAds_RewardVideo_BeforeAd":
    break

    case "H5GamesAds_RewardVideo_AfterAd":
    break

    case "H5GamesAds_RewardVideo_BeforeReward":
    break

    case "H5GamesAds_RewardVideo_AdDismissed":
    break

    case "H5GamesAds_RewardVideo_AdViewed":
       show_debug_message("Video Reward ->  Reward")
    break
}
```
  The function call triggers a bunch of events for each phase it is on. The event type `"H5GamesAds_RewardVideo_BreakDone"` is always triggered even if the ad was not displayed and contains additional information.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="H5GamesAds_Sound">H5GamesAds_Sound

  Enable or disable sound in the advertisements. The default value is sound on.

<br>

**Syntax:**

```gml
H5GamesAds_Sound(sound);
```

|Argument|Type|Description|
|----|----|----|
|sound|bool|Whether the ads should play sound. true: sound; false: mute;|

<br>

**Returns:**

```gml
N/A
```

<br>

**Example:**

```gml
H5GamesAds_Sound(false);
```
  The code sample above will mute the future ads being played.


<br><br>

---