<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="Authentication_Overview">Authentication Overview

  Firebase Authentication provides backend services, easy-to-use SDKs, and ready-made UI libraries to authenticate users to your app. It supports authentication using passwords, phone numbers, popular federated identity providers like Google, Facebook and Twitter, and more.
  Check the [official page](https://firebase.google.com/docs/auth) for more information.

## Setup

  Before starting to use any Firebase extensions, you are required to follow some initial configuration steps.

> **:information_source: NOTE**
>
> The **SDK** version is only available for Android, iOS and Web targets; if you&#39;re targeting other devices please follow the steps for **REST API** 

* [Create Project](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Setup\Create_Project.htm) (skip this if you already have a project)
* [Firebase Console](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\Setup\Firebase_Console.htm) (enabling Firebase Authentication)
* [Platform Setup](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\Setup\Platform_Setup.htm) (configure SDKs or REST API)

## Compatibility

  Below is the GameMaker Studio compatibility table for each provider depending on the target platform (keep in mind that the **REST API** can be used on every platform).

|Provider|Android|iOS|Web|REST API|
|----|----|----|----|----|
|Custom|yes|yes|yes|yes|
|Anonymous|yes|yes|yes|yes|
|Email/Password|yes|yes|yes|yes|
|Phone|yes|yes|yes|yes|
|Google|yes|yes|yes|yes|
|Apple|yes|yes|yes|yes|
|Facebook|yes|yes|yes|yes|
|Google Play|yes|no|no|yes|
|GameCenter|no|yes|no|no|

## Auth Configuration

  These are the available authentication setup guides that you can follow to implement the desired authentication method in your project.

* [Apple](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\LogIns\Apple.htm)
* [Custom](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\LogIns\Custom.htm)
* [Email](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\LogIns\Email.htm)
* [Facebook](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\LogIns\Facebook.htm)
* [GameCenter](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\LogIns\GameCenter.htm)
* [Google](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\LogIns\Google.htm)
* [GooglePlay](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\LogIns\GooglePlay.htm)
* [Phone](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\LogIns\Phone.htm)

## Functions

  The following functions are given for working with Firebase Authentication extension:

* [FirebaseAuthentication_ChangeDisplayName](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\Functions\FirebaseAuthentication_ChangeDisplayName.htm)
* [FirebaseAuthentication_ChangeEmail](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\Functions\FirebaseAuthentication_ChangeEmail.htm)
* [FirebaseAuthentication_ChangePassword](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\Functions\FirebaseAuthentication_ChangePassword.htm)
* [FirebaseAuthentication_ChangePhotoURL](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\Functions\FirebaseAuthentication_ChangePhotoURL.htm)
* [FirebaseAuthentication_DeleteAccount](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\Functions\FirebaseAuthentication_DeleteAccount.htm)
* [FirebaseAuthentication_GetDisplayName](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\Functions\FirebaseAuthentication_GetDisplayName.htm)
* [FirebaseAuthentication_GetEmail](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\Functions\FirebaseAuthentication_GetEmail.htm)
* [FirebaseAuthentication_GetEmailVerified](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\Functions\FirebaseAuthentication_GetEmailVerified.htm)
* [FirebaseAuthentication_GetIdToken](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\Functions\FirebaseAuthentication_GetIdToken.htm)
* [FirebaseAuthentication_GetLocalId](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\Functions\FirebaseAuthentication_GetLocalId.htm)
* [FirebaseAuthentication_GetPhotoUrl](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\Functions\FirebaseAuthentication_GetPhotoUrl.htm)
* [FirebaseAuthentication_GetProviderUserInfo](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\Functions\FirebaseAuthentication_GetProviderUserInfo.htm)
* [FirebaseAuthentication_GetUID](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\Functions\FirebaseAuthentication_GetUID.htm)
* [FirebaseAuthentication_GetUserData_raw](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\Functions\FirebaseAuthentication_GetUserData_raw.htm)
* [FirebaseAuthentication_LinkWithEmailPassword](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\Functions\FirebaseAuthentication_LinkWithEmailPassword.htm)
* [FirebaseAuthentication_LinkWithOAuthCredential](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\Functions\FirebaseAuthentication_LinkWithOAuthCredential.htm)
* [FirebaseAuthentication_LinkWithPhoneNumber](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\Functions\FirebaseAuthentication_LinkWithPhoneNumber.htm)
* [FirebaseAuthentication_ReauthenticateWithEmail](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\Functions\FirebaseAuthentication_ReauthenticateWithEmail.htm)
* [FirebaseAuthentication_ReauthenticateWithOAuth](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\Functions\FirebaseAuthentication_ReauthenticateWithOAuth.htm)
* [FirebaseAuthentication_ReauthenticateWithPhoneNumber](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\Functions\FirebaseAuthentication_ReauthenticateWithPhoneNumber.htm)
* [FirebaseAuthentication_RecaptchaParams](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\Functions\FirebaseAuthentication_RecaptchaParams.htm)
* [FirebaseAuthentication_RefreshUserData](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\Functions\FirebaseAuthentication_RefreshUserData.htm)
* [FirebaseAuthentication_SendEmailVerification](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\Functions\FirebaseAuthentication_SendEmailVerification.htm)
* [FirebaseAuthentication_SendPasswordResetEmail](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\Functions\FirebaseAuthentication_SendPasswordResetEmail.htm)
* [FirebaseAuthentication_SendVerificationCode](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\Functions\FirebaseAuthentication_SendVerificationCode.htm)
* [FirebaseAuthentication_SignIn_Anonymously](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\Functions\FirebaseAuthentication_SignIn_Anonymously.htm)
* [FirebaseAuthentication_SignIn_Email](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\Functions\FirebaseAuthentication_SignIn_Email.htm)
* [FirebaseAuthentication_SignIn_OAuth](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\Functions\FirebaseAuthentication_SignIn_OAuth.htm)
* [FirebaseAuthentication_SignInWithCustomToken](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\Functions\FirebaseAuthentication_SignInWithCustomToken.htm)
* [FirebaseAuthentication_SignInWithPhoneNumber](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\Functions\FirebaseAuthentication_SignInWithPhoneNumber.htm)
* [FirebaseAuthentication_SignOut](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\Functions\FirebaseAuthentication_SignOut.htm)
* [FirebaseAuthentication_SignUp_Email](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\Functions\FirebaseAuthentication_SignUp_Email.htm)
* [FirebaseAuthentication_UnlinkProvider](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\Functions\FirebaseAuthentication_UnlinkProvider.htm)
* [SDKFirebaseAuthentication_LinkWithGameCenter](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\Functions\SDKFirebaseAuthentication_LinkWithGameCenter.htm) *<span style="font-size:16px">** 
* [SDKFirebaseAuthentication_LinkWithProvider](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\Functions\SDKFirebaseAuthentication_LinkWithProvider.htm) *<span style="font-size:16px">** 
* [SDKFirebaseAuthentication_ReauthenticateWithGameCenter](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\Functions\SDKFirebaseAuthentication_ReauthenticateWithGameCenter.htm) *<span style="font-size:16px">** 
* [SDKFirebaseAuthentication_ReauthenticateWithProvider](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\Functions\SDKFirebaseAuthentication_ReauthenticateWithProvider.htm) *<span style="font-size:16px">** 
* [SDKFirebaseAuthentication_SignIn_GameCenter](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\Functions\SDKFirebaseAuthentication_SignIn_GameCenter.htm) *<span style="font-size:16px">** 
* [SDKFirebaseAuthentication_SignInWithProvider](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Authentication\Functions\SDKFirebaseAuthentication_SignInWithProvider.htm) *<span style="font-size:16px">** 

> * these functions are only available on SDK targets (Android, iOS, Web). Check the **compatibility** table above.


<br><br>

---