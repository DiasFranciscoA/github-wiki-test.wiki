<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="Overview">Overview

  ![](https://github.com/DiasFranciscoA/github-wiki-test/blob/main/docs/assets/remoteconfigBanner.png)
Firebase Remote Config is a cloud service that lets you change the behavior and appearance of your app without requiring users to download an app update. When using Remote Config, you create in-app default values that control the behavior and appearance of your app. Then, you can later use the Firebase console or the Remote Config backend APIs to override in-app default values for all app users or for segments of your user base. Your app controls when updates are applied, and it can frequently check for updates and apply them with a negligible impact on performance.
  Check the [official page](https://firebase.google.com/docs/remote-config) for more information.

## Setup

  Before you can start using any Firebase module extensions you are required to follow some initial configuration. However if you&#39;ve already done these for any of the other modules you can skip this configuration section and go straight to using the API functions.

* [Create Project](Guides_Analytics#Create_Project)
* [Platform Setup](Guides_Cloud-Messaging#Platform_Setup) ( **Remote Config** enabling steps are required)

## Functions

  The following functions are given for working with Firebase Remote Config extension:

* [FirebaseRemoteConfig_FetchAndActivate](Functions_Remote-Config#FirebaseRemoteConfig_FetchAndActivate)
* [FirebaseRemoteConfig_GetDouble](Functions_Remote-Config#FirebaseRemoteConfig_GetDouble)
* [FirebaseRemoteConfig_GetKeys](Functions_Remote-Config#FirebaseRemoteConfig_GetKeys)
* [FirebaseRemoteConfig_GetString](Functions_Remote-Config#FirebaseRemoteConfig_GetString)
* [FirebaseRemoteConfig_Initialize](Functions_Remote-Config#FirebaseRemoteConfig_Initialize)
* [FirebaseRemoteConfig_Reset](Functions_Remote-Config#FirebaseRemoteConfig_Reset)
* [FirebaseRemoteConfig_SetDefaultsAsync](Functions_Remote-Config#FirebaseRemoteConfig_SetDefaultsAsync)


<br><br>

---