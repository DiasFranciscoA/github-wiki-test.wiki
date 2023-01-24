<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="Config_Script">Config Script

  The library contains a script called `gxc_api_config`, which holds any configuration options that are provided for altering the behaviour of the library.
  The following macros are currently available in this script:

|Macro|Description|
|----|----|
|`GXC_SUBMIT_SCORE_V2`|This controls whether the library uses the latest version of the `gxc_challenge_submit_score()` function (`true`), or whether it uses the legacy version (`false`). You should only use the legacy version if your game expects a response that the function provided in an earlier version of the library and updating it has broken game functionality.|


<br><br>

---