<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# Setup Guide (IDE/Runtime 2022.2)

  To use the Steam API extension you should follow these steps:
  <ol class="Decimal">
    <li>Import this Steamworks extension into your project, if you haven&#39;t done that already.</li>
    <li>The Steam app needs to be **installed**, **running** and with an account **logged in** ([official site](https://store.steampowered.com/)).</li>
    <li>Download Steamworks SDK (1.53a) from Steam&#39;s [partner site](https://partner.steamgames.com/dashboard) and extract the contents of the zip into a directory of your choice (e.g.: `C:\steamworks\sdk`).<br>
      <img class="center_shadow" src="../../../assets/images/Steamworks/setup/steamworks_setup_sdk.jpg">
    </li>
    <li>If you are using Steamworks v1.1.0 or newer: **go to step 6**.</li>
    <li>Check your `&lt;projectFolder&gt;\datafiles` and move the included files into your project&#39;s root folder (next to your `.yyp` file).<br>
      <img class="center_shadow" src="../../../assets/images/Steamworks/setup/steamworks_setup_files.jpg"><img class="center_shadow" src="../../../assets/images/Steamworks/setup/steamworks_setup_files_yyp.jpg" style="cursor: nesw-resize;">

> **:information_source: NOTE**
>
> Depending on the version of the extension (v1.0.10 and newer) `run.sh` file might not be present since it is not required anymore, if that is the case just ignore this file.

    </li>
    <li>Go into your `&lt;projectFolder&gt;` and open `post_build_step.bat` (if you are on Windows) or `post_build_step.sh` (if you are on macOS) with a text editor.<br>
      <br>
      Replace all the text after the `=` symbol with the path to the SDK installed in step 3.<br>
      <br>
      **Windows**<br>
      <img class="center_shadow" src="../../../assets/images/Steamworks/setup/steamworks_setup_bat_edit.jpg">**MacOS ****and Linux**<img class="center_shadow" height="195" src="../../../assets/images/Steamworks/setup/steamworks_setup_sh_edit.jpg" width="1236">
    </li>
    <li>To set up your AppID and environment status, double click on the Steamworks<em>** **</em>extension in your Asset Browser in the IDE.<br>
      <img class="center_shadow" src="../../../assets/images/Steamworks/setup/steamworks_setup_asset_browser.jpg">
    </li>
    <li>In the **Files** section, double click on** Steamworks.dll**.<strong><br>
        <img class="center_shadow" src="../../../assets/images/Steamworks/setup/steamworks_setup_extension.jpg"></strong></li>
    <li>Now open the** Macros** window, and look for the `PreGraphicsInitialisationArgument` macro (it&#39;s defined as a struct).<br>
      <br>
      Here you can configure your **AppID** and set your development status with the **Debug** key<strong>.<br>
        <img class="center_shadow" height="16" src="../../../assets/images/Steamworks/setup/steamworks_setup_dll_properties.jpg" width="16"><img class="center_shadow" src="../../../assets/images/Steamworks/setup/steamworks_setup_macros.jpg">**<strong>**</strong></strong>
    </li>
    <li>You are now ready to use the extension in your Steam project.</li>
  </ol>

> **:information_source: NOTE**
>
> If you set the **Debug** key to `false` this will force your app to be launched by the Steam launcher. This should only be used when you are ready to send your app to production.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# Setup Guide (IDE/Runtime 2022.3 - 2022.5)

  To use the Steam API extension you should follow these steps:
  <ol class="Decimal">
    <li>Import this Steamworks extension into your project, if you haven&#39;t done that already.</li>
    <li>The Steam app needs to be **installed**, **running** and with an account **logged in** ([official site](https://store.steampowered.com/)).</li>
    <li>Download Steamworks SDK (1.53a) from Steam&#39;s [partner site](https://partner.steamgames.com/dashboard) and extract the contents of the zip into a directory of your choice (e.g.: `C:\steamworks\sdk`).<br>
      <img class="center_shadow" src="../../../assets/images/Steamworks/setup/steamworks_setup_sdk.jpg">
    </li>
    <li>Go into your `&lt;projectFolder&gt;\extensions\steamworks` directory, and open `post_build_step.bat` (if you are on Windows) or `post_build_step.sh` (if you are on macOS or Linux) with a text editor.<br>
      <br>
      Replace all the text after the `=` symbol with the path to the SDK installed in step 3.<br>
      <br>
      **Windows**<br>
      <img class="center_shadow" src="../../../assets/images/Steamworks/setup/steamworks_setup_bat_edit.jpg">**MacOS ****and Linux**<img class="center_shadow" height="195" src="../../../assets/images/Steamworks/setup/steamworks_setup_sh_edit.jpg" width="1236">
    </li>
    <li>To set up your AppID and environment status, double click on the Steamworks<em>** **</em>extension in your Asset Browser in the IDE.<br>
      <img class="center_shadow" src="../../../assets/images/Steamworks/setup/steamworks_setup_asset_browser.jpg">
    </li>
    <li>In the **Files** section, double click on** Steamworks.dll**.<strong><br>
        <img class="center_shadow" src="../../../assets/images/Steamworks/setup/steamworks_setup_extension.jpg"></strong></li>
    <li>Now open the** Macros** window, and look for the `PreGraphicsInitialisationArgument` macro (it&#39;s defined as a struct).<br>
      <br>
      Here you can configure your **AppID** and set your development status with the **Debug** key<strong>.<br>
        <img class="center_shadow" height="16" src="../../../assets/images/Steamworks/setup/steamworks_setup_dll_properties.jpg" width="16"><img class="center_shadow" src="../../../assets/images/Steamworks/setup/steamworks_setup_macros.jpg">**<strong>**</strong></strong>
    </li>
    <li>You are now ready to use the extension in your Steam project.</li>
  </ol>

> **:information_source: NOTE**
>
> If you set **Debug** key to `false` this will force your app to be launched by the Steam launcher. This should only be used when you are ready to send your app to production.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# Setup Guide (IDE/Runtime 2022.6+)

  To use the Steam API extension you should follow these steps:
  <ol class="Decimal">
    <li>Import this Steamworks extension into your project, if you haven&#39;t done that already.</li>
    <li>The Steam app needs to be **installed**, **running** and with an account **logged in** ([official site](https://store.steampowered.com/)).</li>
    <li>Download Steamworks SDK (1.53a) from Steam&#39;s [partner site](https://partner.steamgames.com/dashboard) and extract the contents of the zip into a directory of your choice (e.g.: `C:\steamworks\sdk`).<br>
      <img class="center_shadow" src="../../../assets/images/Steamworks/setup/steamworks_setup_sdk.jpg">
    </li>
    <li>To set up your AppID and environment status, double click on the Steamworks<em>** **</em>extension in your Asset Browser in the IDE.<br>
      <img class="center_shadow" src="../../../assets/images/Steamworks/setup/steamworks_setup_asset_browser.jpg">
    </li>
    <li>In the bottom section you will see the new extension options, there is everything you will need to configure to use this extension. The build options require the path to the SDK downloaded on step 3 and the application options required your Application ID.<img class="center_shadow" src="../../../assets/images/Steamworks/setup/steamworks_setup_ext_options.png"></li>
  </ol>

> **:information_source: NOTE**
>
> If you set **Debug Mode** to `false` this will force your app to be launched by the Steam launcher. This should only be used when you are ready to send your app to production.


<br><br>

---

<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# Migration Changes

  During the migration of the Steamworks function library from the base GameMaker runner into this extension, there were some new functions that were added, and others that were slightly changed. This document covers the changes that happened during that migration.

## Changed Functions

  These are the functions that changed:

* [steam_create_leaderboard](#steam_create_leaderboard)

> This function is now asynchronous, meaning it will return an Async request ID that should be used inside a [Steam Async Event](https://manual-en.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Steam.htm) to check when the task is finished.

## New Functions

  These are the new functions that were added to the Steam extension:

* [steam_update](#steam_update) :warning: REQUIRED
* [steam_is_subscribed](#steam_is_subscribed)
* [steam_set_warning_message_hook](#steam_set_warning_message_hook)
* [steam_upload_score_ext](#steam_upload_score_ext)
* [steam_upload_score_buffer_ext](#steam_upload_score_buffer_ext)
* [steam_ugc_delete_item](#steam_ugc_delete_item)


<br><br>

---