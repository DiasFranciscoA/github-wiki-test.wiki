<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="Firestore_Overview">Firestore Overview

  Cloud Firestore is a flexible, scalable database for mobile, web, and server development from Firebase and Google Cloud. Like Firebase Realtime Database, it keeps your data in sync across client apps through real-time listeners and offers offline support for mobile and web so you can build responsive apps that work regardless of network latency or Internet connectivity. Cloud Firestore also offers seamless integration with other Firebase and Google Cloud products, including Cloud Functions.
  Check the [official page](https://firebase.google.com/docs/firestore) for more information.

## Setup

  Before starting to use any Firebase extensions, you are required to follow some initial configuration steps.

> **:information_source: NOTE**
>
> The **SDK** version is only available for the Android, iOS and Web targets; if you&#39;re targeting other devices please follow the steps for **REST API** .

* [Create Project](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Setup\Create_Project.htm) (skip this if you already have a project)
* [Firebase Console](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Firestore\Setup\Firebase_Console.htm) (enabling Firebase Firestore)
* [Platform Setup](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Firestore\Setup\Platform_Setup.htm) (configuring SDKs or REST API)

## Functions

  The Firestore extension was implemented using a fluent-API (method chaining) approach and the entry point for interacting with the database is using the function [FirebaseFirestore](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Firestore\Functions\FirebaseFirestore.htm), which will return a ***&lt;dbReference&gt;*** , that can be either a ** *&lt;dbC* ** ***ollection&gt;*** or a ** *&lt;dbD* ** ***ocument&gt;*** .
  The following functions are given for working with the Firebase Firestore extension:

* [FirebaseFirestore](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Firestore\Functions\FirebaseFirestore.htm) (entry point)
* *&lt;<em>dbReference* &gt;</em>.[Child](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Firestore\Functions\Child.htm)
* *&lt;<em>dbReference* &gt;</em>.[Delete](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Firestore\Functions\Delete.htm)
* *&lt;<em>dbReference* &gt;</em>.[Listener](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Firestore\Functions\Listener.htm)
* *&lt;<em>dbReference* &gt;</em>.[ListenerRemove](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Firestore\Functions\ListenerRemove.htm)
* *&lt;<em>dbReference* &gt;</em>.[ListenerRemoveAll](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Firestore\Functions\ListenerRemoveAll.htm)
* *&lt;<em>dbReference* &gt;</em>.[Parent](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Firestore\Functions\Parent.htm)
* *&lt;<em>dbReference* &gt;</em>.[Read](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Firestore\Functions\Read.htm)
* *&lt;<em>dbReference* &gt;</em>.[Set](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Firestore\Functions\Set.htm)
* *&lt;<em>dbReference* &gt;</em>.[Update](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Firestore\Functions\Update.htm)
* *&lt;dbCollection&gt;* .[Query](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Firestore\Functions\Query\Query.htm)
      <ul>
        <li> *The functions given below should only be used for filtering data when querying the database using the `Query()` function given above.* </li>
        <li> **  *&lt;<em><em>dbCollection* </em>&gt;</em>.[EndAt](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Firestore\Functions\Query\EndAt.htm)</li>
        <li> **  *&lt;<em><em>dbCollection* </em>&gt;</em>.[Limit](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Firestore\Functions\Query\Limit.htm)</li>
        <li> **  *&lt;<em><em>dbCollection* </em>&gt;</em>.[OrderBy](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Firestore\Functions\Query\OrderBy.htm)</li>
        <li> **  *&lt;<em><em>dbCollection* </em>&gt;</em>.[StartAt](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Firestore\Functions\Query\StartAt.htm)</li>
        <li> **  *&lt;<em><em>dbCollection* </em>&gt;</em>.[Where](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Firestore\Functions\Query\Where.htm)</li>
        <li> *&lt;<em><em>dbCollection* </em>&gt;</em>.[WhereEqual](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Firestore\Functions\Query\WhereEqual.htm)</li>
        <li> *&lt;<em><em>dbCollection* </em>&gt;</em>.[WhereGreaterThan](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Firestore\Functions\Query\WhereGreaterThan.htm)</li>
        <li> *&lt;<em><em>dbCollection* </em>&gt;</em>.[WhereGreaterThanOrEqual](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Firestore\Functions\Query\WhereGreaterThanOrEqual.htm)</li>
        <li> *&lt;<em><em>dbCollection* </em>&gt;</em>.[WhereLessThan](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Firestore\Functions\Query\WhereLessThan.htm)</li>
        <li> *&lt;<em><em>dbCollection* </em>&gt;</em>.[WhereLessThanOrEqual](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Firestore\Functions\Query\WhereLessThanOrEqual.htm)</li>
        <li> *&lt;<em><em>dbCollection* </em>&gt;</em>.[WhereNotEqual](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Firestore\Functions\Query\WhereNotEqual.htm)</li>
      </ul>

* *The functions given below should only be used for filtering data when querying the database using the `Query()` function given above.* 
* **  *&lt;<em><em>dbCollection* </em>&gt;</em>.[EndAt](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Firestore\Functions\Query\EndAt.htm)
* **  *&lt;<em><em>dbCollection* </em>&gt;</em>.[Limit](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Firestore\Functions\Query\Limit.htm)
* **  *&lt;<em><em>dbCollection* </em>&gt;</em>.[OrderBy](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Firestore\Functions\Query\OrderBy.htm)
* **  *&lt;<em><em>dbCollection* </em>&gt;</em>.[StartAt](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Firestore\Functions\Query\StartAt.htm)
* **  *&lt;<em><em>dbCollection* </em>&gt;</em>.[Where](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Firestore\Functions\Query\Where.htm)
* *&lt;<em><em>dbCollection* </em>&gt;</em>.[WhereEqual](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Firestore\Functions\Query\WhereEqual.htm)
* *&lt;<em><em>dbCollection* </em>&gt;</em>.[WhereGreaterThan](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Firestore\Functions\Query\WhereGreaterThan.htm)
* *&lt;<em><em>dbCollection* </em>&gt;</em>.[WhereGreaterThanOrEqual](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Firestore\Functions\Query\WhereGreaterThanOrEqual.htm)
* *&lt;<em><em>dbCollection* </em>&gt;</em>.[WhereLessThan](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Firestore\Functions\Query\WhereLessThan.htm)
* *&lt;<em><em>dbCollection* </em>&gt;</em>.[WhereLessThanOrEqual](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Firestore\Functions\Query\WhereLessThanOrEqual.htm)
* *&lt;<em><em>dbCollection* </em>&gt;</em>.[WhereNotEqual](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\Firestore\Functions\Query\WhereNotEqual.htm)


<br><br>

---