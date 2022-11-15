<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="Overview">Overview

  ![](https://github.com/DiasFranciscoA/github-wiki-test/blob/main/docs/assets/realtimeBanner.png)

  The Firebase Realtime Database is a cloud-hosted database. Data in the Realtime Database is stored as JSON and synchronized in real time to every connected client. When you build cross-platform apps with the iOS, Android, and JavaScript SDKs, all of your clients share one Realtime Database instance and automatically receive updates with the newest data.
  Check the [official page](https://firebase.google.com/docs/database) for more information.

## Setup

  Before starting to use any Firebase extensions, you are required to follow some initial configuration steps.

> **:information_source: NOTE**
>
> The **SDK** version is only available for the Android, iOS and Web targets; if you&#39;re targeting other devices, please follow the steps for **REST API** .

* [Create Project](Guides_Analytics#Create_Project) (skip this if you already have a project)
* [Firebase Console](Guides_Realtime#Firebase_Console) (enabling Firebase Realtime Database)
* [Platform Setup](Guides_Realtime#Platform_Setup) (configuring SDKs or REST API)

## Functions

  The Firebase Realtime Database extension was implemented using a fluent-API (method chaining) approach and the entry point for interacting with the database is using the function [FirebaseRealTime](Functions_Realtime#FirebaseRealTime), which will return a **&lt;dbEntryRef&gt;**  of the database.
  The following functions are given for working with Firebase Firestore extension:

* [FirebaseRealTime](Functions_Realtime#FirebaseRealTime) (entry point)
* *&lt;dbEntryRef* &gt;.[Child](Functions_Realtime#&lt;dbEntryRef&gt;_Child)
* *&lt;dbEntryRef* &gt;.[Delete](Functions_Realtime#&lt;dbEntryRef&gt;_Delete)
* *&lt;dbEntryRef* &gt;.[Exists](Functions_Realtime#&lt;dbEntryRef&gt;_Exists)
* *&lt;dbEntryRef* &gt;.[Listener](Functions_Realtime#&lt;dbEntryRef&gt;_Listener)
* *&lt;dbEntryRef* &gt;.[ListenerRemove](Functions_Realtime#&lt;dbEntryRef&gt;_ListenerRemove)
* *&lt;dbEntryRef* &gt;.[ListenerRemoveAll](Functions_Realtime#&lt;dbEntryRef&gt;_ListenerRemoveAll)
* *&lt;dbEntryRef* &gt;.[Parent](Functions_Realtime#&lt;dbEntryRef&gt;_Parent)
* *&lt;dbEntryRef* &gt;.[Path](Functions_Realtime#&lt;dbEntryRef&gt;_Path)
* *&lt;dbEntryRef* &gt;.[Push](Functions_Realtime#&lt;dbEntryRef&gt;_Push)
* *&lt;dbEntryRef* &gt;.[Set](Functions_Realtime#&lt;dbEntryRef&gt;_Set)
* *&lt;dbEntryRef* &gt;.[Read](Functions_Realtime#&lt;dbEntryRef&gt;_Read)
      <ul>
        <li> *The functions given below should only be used for filtering data when reading from the database using the `Read()` function given above.* </li>
        <li> *&lt;dbEntryRef* &gt;.[EndAt](Functions_Realtime#&lt;dbEntryRef&gt;_EndAt)</li>
        <li> *&lt;dbEntryRef* &gt;.[EqualTo](Functions_Realtime#&lt;dbEntryRef&gt;_EqualTo)</li>
        <li> *&lt;dbEntryRef* &gt;.[LimitToFirst](Functions_Realtime#&lt;dbEntryRef&gt;_LimitToFirst)</li>
        <li> *&lt;dbEntryRef* &gt;.[LimitToLast](Functions_Realtime#&lt;dbEntryRef&gt;_LimitToLast)</li>
        <li> *&lt;dbEntryRef* &gt;.[OrderByChild](Functions_Realtime#&lt;dbEntryRef&gt;_OrderByChild)</li>
        <li> *&lt;dbEntryRef* &gt;.[OrderByKey](Functions_Realtime#&lt;dbEntryRef&gt;_OrderByKey)</li>
        <li> *&lt;dbEntryRef* &gt;.[OrderByValue](Functions_Realtime#&lt;dbEntryRef&gt;_OrderByValue)</li>
        <li> *&lt;dbEntryRef* &gt;.[StartAt](Functions_Realtime#&lt;dbEntryRef&gt;_StartAt)</li>
      </ul>

* *The functions given below should only be used for filtering data when reading from the database using the `Read()` function given above.* 
* *&lt;dbEntryRef* &gt;.[EndAt](Functions_Realtime#&lt;dbEntryRef&gt;_EndAt)
* *&lt;dbEntryRef* &gt;.[EqualTo](Functions_Realtime#&lt;dbEntryRef&gt;_EqualTo)
* *&lt;dbEntryRef* &gt;.[LimitToFirst](Functions_Realtime#&lt;dbEntryRef&gt;_LimitToFirst)
* *&lt;dbEntryRef* &gt;.[LimitToLast](Functions_Realtime#&lt;dbEntryRef&gt;_LimitToLast)
* *&lt;dbEntryRef* &gt;.[OrderByChild](Functions_Realtime#&lt;dbEntryRef&gt;_OrderByChild)
* *&lt;dbEntryRef* &gt;.[OrderByKey](Functions_Realtime#&lt;dbEntryRef&gt;_OrderByKey)
* *&lt;dbEntryRef* &gt;.[OrderByValue](Functions_Realtime#&lt;dbEntryRef&gt;_OrderByValue)
* *&lt;dbEntryRef* &gt;.[StartAt](Functions_Realtime#&lt;dbEntryRef&gt;_StartAt)

<br><br>

---