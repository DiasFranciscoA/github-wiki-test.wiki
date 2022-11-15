<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="Authentication_Overview">Authentication Overview

  ![](https://github.com/DiasFranciscoA/github-wiki-test/blob/main/docs/assets/authenticationBanner.png)

  Firebase Authentication provides backend services, easy-to-use SDKs, and ready-made UI libraries to authenticate users to your app. It supports authentication using passwords, phone numbers, popular federated identity providers like Google, Facebook and Twitter, and more.
  Check the [official page](https://firebase.google.com/docs/auth) for more information.

## Setup

  Before starting to use any Firebase extensions, you are required to follow some initial configuration steps.

> **:information_source: NOTE**
>
> The **SDK** version is only available for Android, iOS and Web targets; if you&#39;re targeting other devices please follow the steps for **REST API** 

* [Create Project](Guides_Analytics#Create_Project) (skip this if you already have a project)
* [Firebase Console](Guides_Authentication#Firebase_Console) (enabling Firebase Authentication)
* [Platform Setup](Guides_Authentication#Platform Setup) (configure SDKs or REST API)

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

* [Apple](LogIns_Authentication#Apple Authentication)
* [Custom](LogIns_Authentication#Custom Authentication)
* [Email](LogIns_Authentication#Email_Authentication)
* [Facebook](LogIns_Authentication#Facebook Authentication)
* [GameCenter](LogIns_Authentication#GameCenter Authentication)
* [Google](LogIns_Authentication#Google Authentication)
* [GooglePlay](LogIns_Authentication#Google_Play_Services_Authentication)
* [Phone](LogIns_Authentication#Phone Authentication)

## Functions

  The following functions are given for working with Firebase Authentication extension:

* [FirebaseAuthentication_ChangeDisplayName](Functions_Authentication#FirebaseAuthentication_ChangeDisplayName)
* [FirebaseAuthentication_ChangeEmail](Functions_Authentication#FirebaseAuthentication_ChangeEmail)
* [FirebaseAuthentication_ChangePassword](Functions_Authentication#FirebaseAuthentication_ChangePassword)
* [FirebaseAuthentication_ChangePhotoURL](Functions_Authentication#FirebaseAuthentication_ChangePhotoURL)
* [FirebaseAuthentication_DeleteAccount](Functions_Authentication#FirebaseAuthentication_DeleteAccount)
* [FirebaseAuthentication_GetDisplayName](Functions_Authentication#FirebaseAuthentication_GetDisplayName)
* [FirebaseAuthentication_GetEmail](Functions_Authentication#FirebaseAuthentication_GetEmail)
* [FirebaseAuthentication_GetEmailVerified](Functions_Authentication#FirebaseAuthentication_GetEmailVerified)
* [FirebaseAuthentication_GetIdToken](Functions_Authentication#FirebaseAuthentication_GetIdToken)
* [FirebaseAuthentication_GetLocalId](Functions_Authentication#FirebaseAuthentication_GetLocalId)
* [FirebaseAuthentication_GetPhotoUrl](Functions_Authentication#FirebaseAuthentication_GetPhotoUrl)
* [FirebaseAuthentication_GetProviderUserInfo](Functions_Authentication#FirebaseAuthentication_GetProviderUserInfo)
* [FirebaseAuthentication_GetUID](Functions_Authentication#FirebaseAuthentication_GetUID)
* [FirebaseAuthentication_GetUserData_raw](Functions_Authentication#FirebaseAuthentication_GetUserData_raw)
* [FirebaseAuthentication_LinkWithEmailPassword](Functions_Authentication#FirebaseAuthentication_LinkWithEmailPassword)
* [FirebaseAuthentication_LinkWithOAuthCredential](Functions_Authentication#FirebaseAuthentication_LinkWithOAuthCredential)
* [FirebaseAuthentication_LinkWithPhoneNumber](Functions_Authentication#FirebaseAuthentication_LinkWithPhoneNumber)
* [FirebaseAuthentication_ReauthenticateWithEmail](Functions_Authentication#FirebaseAuthentication_ReauthenticateWithEmail)
* [FirebaseAuthentication_ReauthenticateWithOAuth](Functions_Authentication#FirebaseAuthentication_ReauthenticateWithOAuth)
* [FirebaseAuthentication_ReauthenticateWithPhoneNumber](Functions_Authentication#FirebaseAuthentication_ReauthenticateWithPhoneNumber)
* [FirebaseAuthentication_RecaptchaParams](Functions_Authentication#FirebaseAuthentication_RecaptchaParams)
* [FirebaseAuthentication_RefreshUserData](Functions_Authentication#FirebaseAuthentication_RefreshUserData)
* [FirebaseAuthentication_SendEmailVerification](Functions_Authentication#FirebaseAuthentication_SendEmailVerification)
* [FirebaseAuthentication_SendPasswordResetEmail](Functions_Authentication#FirebaseAuthentication_SendPasswordResetEmail)
* [FirebaseAuthentication_SendVerificationCode](Functions_Authentication#FirebaseAuthentication_SendVerificationCode)
* [FirebaseAuthentication_SignIn_Anonymously](Functions_Authentication#FirebaseAuthentication_SignIn_Anonymously)
* [FirebaseAuthentication_SignIn_Email](Functions_Authentication#FirebaseAuthentication_SignIn_Email)
* [FirebaseAuthentication_SignIn_OAuth](Functions_Authentication#FirebaseAuthentication_SignIn_OAuth)
* [FirebaseAuthentication_SignInWithCustomToken](Functions_Authentication#FirebaseAuthentication_SignInWithCustomToken)
* [FirebaseAuthentication_SignInWithPhoneNumber](Functions_Authentication#FirebaseAuthentication_SignInWithPhoneNumber)
* [FirebaseAuthentication_SignOut](Functions_Authentication#FirebaseAuthentication_SignOut)
* [FirebaseAuthentication_SignUp_Email](Functions_Authentication#FirebaseAuthentication_SignUp_Email)
* [FirebaseAuthentication_UnlinkProvider](Functions_Authentication#FirebaseAuthentication_UnlinkProvider)
* [SDKFirebaseAuthentication_LinkWithGameCenter](Functions_Authentication#SDKFirebaseAuthentication_LinkWithGameCenter) *<span style="font-size:16px">** 
* [SDKFirebaseAuthentication_LinkWithProvider](Functions_Authentication#SDKFirebaseAuthentication_LinkWithProvider) *<span style="font-size:16px">** 
* [SDKFirebaseAuthentication_ReauthenticateWithGameCenter](Functions_Authentication#SDKFirebaseAuthentication_ReauthenticateWithGameCenter) *<span style="font-size:16px">** 
* [SDKFirebaseAuthentication_ReauthenticateWithProvider](Functions_Authentication#SDKFirebaseAuthentication_ReauthenticateWithProvider) *<span style="font-size:16px">** 
* [SDKFirebaseAuthentication_SignIn_GameCenter](Functions_Authentication#SDKFirebaseAuthentication_SignIn_GameCenter) *<span style="font-size:16px">** 
* [SDKFirebaseAuthentication_SignInWithProvider](Functions_Authentication#SDKFirebaseAuthentication_SignInWithProvider) *<span style="font-size:16px">** 

> * these functions are only available on SDK targets (Android, iOS, Web). Check the **compatibility** table above.


<br><br>

---