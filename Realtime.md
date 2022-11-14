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

* [Create Project](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Setup\Create_Project.htm) (skip this if you already have a project)
* [Firebase Console](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\RealTime\Setup\Firebase_Console.htm) (enabling Firebase Realtime Database)
* [Platform Setup](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\RealTime\Setup\Platform_Setup.htm) (configuring SDKs or REST API)

## Functions

  The Firebase Realtime Database extension was implemented using a fluent-API (method chaining) approach and the entry point for interacting with the database is using the function [FirebaseRealTime](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\RealTime\Functions\FirebaseRealTime.htm), which will return a ***&lt;<em><strong>dbEntryRef*** &gt;</strong> </em> of the database ** .
  The following functions are given for working with Firebase Firestore extension:

* [FirebaseRealTime](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\RealTime\Functions\FirebaseRealTime.htm) (entry point)
* *&lt;<em>dbEntryRef* &gt;</em>.[Child](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\RealTime\Functions\new_topic6.htm)
* *&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em>.[Delete](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\RealTime\Functions\new_topic2.htm)
* *&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em>.[Exists](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\RealTime\Functions\new_topic1.htm)
* *&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em>.[Listener](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\RealTime\Functions\new_topic.htm)
* *&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em>.[ListenerRemove](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\RealTime\Functions\new_topic3.htm)
* *&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em>.[ListenerRemoveAll](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\RealTime\Functions\new_topic4.htm)
* *&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em>.[Parent](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\RealTime\Functions\new_topic7.htm)
* *&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em>.[Path](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\RealTime\Functions\new_topic5.htm)
* *&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em>.[Push](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\RealTime\Functions\new_topic8.htm)
* *<em>&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em>.</em>[Set](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\RealTime\Functions\Set.htm)
* *<em>&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em></em>.[Read](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\RealTime\Functions\Read.htm)
      <ul>
        <li> *The functions given below should only be used for filtering data when reading from the database using the `Read()` function given above.* </li>
        <li> **  *<em>&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em></em>.[EndAt](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\RealTime\Functions\Read\new_topic13.htm)</li>
        <li> **  *<em>&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em></em>.[EqualTo](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\RealTime\Functions\Read\new_topic11.htm)</li>
        <li> **  *<em>&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em></em>.[LimitToFirst](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\RealTime\Functions\Read\LimitToFirst.htm)</li>
        <li> **  *<em>&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em></em>.[LimitToLast](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\RealTime\Functions\Read\new_topic14.htm)</li>
        <li> **  *<em>&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em></em>.[OrderByChild](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\RealTime\Functions\Read\new_topic10.htm)</li>
        <li> *<em>&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em></em>.[OrderByKey](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\RealTime\Functions\Read\new_topic9.htm)</li>
        <li> *<em>&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em></em>.[OrderByValue](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\RealTime\Functions\Read\New_Topic9OrderByValue.htm)</li>
        <li> *<em>&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em></em>.[StartAt](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\RealTime\Functions\Read\new_topic12.htm)</li>
      </ul>

* *The functions given below should only be used for filtering data when reading from the database using the `Read()` function given above.* 
* **  *<em>&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em></em>.[EndAt](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\RealTime\Functions\Read\new_topic13.htm)
* **  *<em>&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em></em>.[EqualTo](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\RealTime\Functions\Read\new_topic11.htm)
* **  *<em>&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em></em>.[LimitToFirst](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\RealTime\Functions\Read\LimitToFirst.htm)
* **  *<em>&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em></em>.[LimitToLast](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\RealTime\Functions\Read\new_topic14.htm)
* **  *<em>&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em></em>.[OrderByChild](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\RealTime\Functions\Read\new_topic10.htm)
* *<em>&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em></em>.[OrderByKey](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\RealTime\Functions\Read\new_topic9.htm)
* *<em>&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em></em>.[OrderByValue](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\RealTime\Functions\Read\New_Topic9OrderByValue.htm)
* *<em>&lt;<em><em><em><em><em>dbEntryRef* </em></em></em></em>&gt;</em></em>.[StartAt](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\RealTime\Functions\Read\new_topic12.htm)


<br><br>

---