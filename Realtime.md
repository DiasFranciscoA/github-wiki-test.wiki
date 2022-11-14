<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="Overview">Overview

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

  The Firebase Realtime Database extension was implemented using a fluent-API (method chaining) approach and the entry point for interacting with the database is using the function [FirebaseRealTime](Functions_Realtime#FirebaseRealTime), which will return a ***&lt;<em><strong>dbEntryRef*** &gt;</strong> </em> of the database ** .
  The following functions are given for working with Firebase Firestore extension:

* [FirebaseRealTime](Functions_Realtime#FirebaseRealTime) (entry point)
* *&lt;<em>dbEntryRef* &gt;</em>.[Child](Functions_Realtime#&lt;dbEntryRef&gt;_Child)
* *&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em>.[Delete](Functions_Realtime#&lt;dbEntryRef&gt;_Delete)
* *&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em>.[Exists](Functions_Realtime#&lt;dbEntryRef&gt;_Exists)
* *&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em>.[Listener](Functions_Realtime#&lt;dbEntryRef&gt;_Listener)
* *&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em>.[ListenerRemove](Functions_Realtime#&lt;dbEntryRef&gt;_ListenerRemove)
* *&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em>.[ListenerRemoveAll](Functions_Realtime#&lt;dbEntryRef&gt;_ListenerRemoveAll)
* *&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em>.[Parent](Functions_Realtime#&lt;dbEntryRef&gt;_Parent)
* *&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em>.[Path](Functions_Realtime#&lt;dbEntryRef&gt;_Path)
* *&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em>.[Push](Functions_Realtime#&lt;dbEntryRef&gt;_Push)
* *<em>&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em>.</em>[Set](Functions_Realtime#&lt;dbEntryRef&gt;_Set)
* *<em>&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em></em>.[Read](Functions_Realtime#&lt;dbEntryRef&gt;_Read)
      <ul>
        <li> *The functions given below should only be used for filtering data when reading from the database using the `Read()` function given above.* </li>
        <li> **  *<em>&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em></em>.[EndAt](Read_Functions_Realtime#&lt;dbEntryRef&gt;_EndAt)</li>
        <li> **  *<em>&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em></em>.[EqualTo](Read_Functions_Realtime#&lt;dbEntryRef&gt;_EqualTo)</li>
        <li> **  *<em>&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em></em>.[LimitToFirst](Read_Functions_Realtime#&lt;dbEntryRef&gt;_LimitToFirst)</li>
        <li> **  *<em>&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em></em>.[LimitToLast](Read_Functions_Realtime#&lt;dbEntryRef&gt;_LimitToLast)</li>
        <li> **  *<em>&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em></em>.[OrderByChild](Read_Functions_Realtime#&lt;dbEntryRef&gt;_OrderByChild)</li>
        <li> *<em>&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em></em>.[OrderByKey](Read_Functions_Realtime#&lt;dbEntryRef&gt;_OrderByKey)</li>
        <li> *<em>&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em></em>.[OrderByValue](Read_Functions_Realtime#&lt;dbEntryRef&gt;_OrderByValue)</li>
        <li> *<em>&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em></em>.[StartAt](Read_Functions_Realtime#&lt;dbEntryRef&gt;_StartAt)</li>
      </ul>

* *The functions given below should only be used for filtering data when reading from the database using the `Read()` function given above.* 
* **  *<em>&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em></em>.[EndAt](Read_Functions_Realtime#&lt;dbEntryRef&gt;_EndAt)
* **  *<em>&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em></em>.[EqualTo](Read_Functions_Realtime#&lt;dbEntryRef&gt;_EqualTo)
* **  *<em>&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em></em>.[LimitToFirst](Read_Functions_Realtime#&lt;dbEntryRef&gt;_LimitToFirst)
* **  *<em>&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em></em>.[LimitToLast](Read_Functions_Realtime#&lt;dbEntryRef&gt;_LimitToLast)
* **  *<em>&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em></em>.[OrderByChild](Read_Functions_Realtime#&lt;dbEntryRef&gt;_OrderByChild)
* *<em>&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em></em>.[OrderByKey](Read_Functions_Realtime#&lt;dbEntryRef&gt;_OrderByKey)
* *<em>&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em></em>.[OrderByValue](Read_Functions_Realtime#&lt;dbEntryRef&gt;_OrderByValue)
* *<em>&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em></em>.[StartAt](Read_Functions_Realtime#&lt;dbEntryRef&gt;_StartAt)


<br><br>

---