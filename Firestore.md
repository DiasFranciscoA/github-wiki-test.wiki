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

* [Create Project](Guides_Analytics#Create_Project) (skip this if you already have a project)
* [Firebase Console](Guides_Firestore#Firebase_Console) (enabling Firebase Firestore)
* [Platform Setup](Guides_Firestore#Platform_Setup) (configuring SDKs or REST API)

## Functions

  The Firestore extension was implemented using a fluent-API (method chaining) approach and the entry point for interacting with the database is using the function [FirebaseFirestore](Functions_Firestore#FirebaseFirestore), which will return a ***&lt;dbReference&gt;*** , that can be either a ** *&lt;dbC* ** ***ollection&gt;*** or a ** *&lt;dbD* ** ***ocument&gt;*** .
  The following functions are given for working with the Firebase Firestore extension:

* [FirebaseFirestore](Functions_Firestore#FirebaseFirestore) (entry point)
* *&lt;<em>dbReference* &gt;</em>.[Child](Functions_Firestore#&lt;dbReference&gt;_Child)
* *&lt;<em>dbReference* &gt;</em>.[Delete](Functions_Firestore#&lt;dbReference&gt;_Delete)
* *&lt;<em>dbReference* &gt;</em>.[Listener](Functions_Firestore#&lt;dbReference&gt;_Listener)
* *&lt;<em>dbReference* &gt;</em>.[ListenerRemove](Functions_Firestore#&lt;dbReference&gt;_ListenerRemove)
* *&lt;<em>dbReference* &gt;</em>.[ListenerRemoveAll](Functions_Firestore#&lt;dbReference&gt;_ListenerRemoveAll)
* *&lt;<em>dbReference* &gt;</em>.[Parent](Functions_Firestore#&lt;dbReference&gt;_Parent)
* *&lt;<em>dbReference* &gt;</em>.[Read](Functions_Firestore#&lt;dbReference&gt;_Read)
* *&lt;<em>dbReference* &gt;</em>.[Set](Functions_Firestore#&lt;dbReference&gt;_Set)
* *&lt;<em>dbReference* &gt;</em>.[Update](Functions_Firestore#&lt;dbReference&gt;_Update)
* *&lt;dbCollection&gt;* .[Query](Query_Functions_Firestore#&lt;dbReference&gt;_Query)
      <ul>
        <li> *The functions given below should only be used for filtering data when querying the database using the `Query()` function given above.* </li>
        <li> **  *&lt;<em><em>dbCollection* </em>&gt;</em>.[EndAt](Query_Functions_Firestore#&lt;dbReference&gt;_EndAt)</li>
        <li> **  *&lt;<em><em>dbCollection* </em>&gt;</em>.[Limit](Query_Functions_Firestore#&lt;dbReference&gt;_Limit)</li>
        <li> **  *&lt;<em><em>dbCollection* </em>&gt;</em>.[OrderBy](Query_Functions_Firestore#&lt;dbReference&gt;_OrderBy)</li>
        <li> **  *&lt;<em><em>dbCollection* </em>&gt;</em>.[StartAt](Query_Functions_Firestore#&lt;dbReference&gt;_StartAt)</li>
        <li> **  *&lt;<em><em>dbCollection* </em>&gt;</em>.[Where](Query_Functions_Firestore#&lt;dbReference&gt;_Where)</li>
        <li> *&lt;<em><em>dbCollection* </em>&gt;</em>.[WhereEqual](Query_Functions_Firestore#&lt;dbReference&gt;_WhereEqual)</li>
        <li> *&lt;<em><em>dbCollection* </em>&gt;</em>.[WhereGreaterThan](Query_Functions_Firestore#&lt;dbReference&gt;_WhereGreaterThan)</li>
        <li> *&lt;<em><em>dbCollection* </em>&gt;</em>.[WhereGreaterThanOrEqual](Query_Functions_Firestore#&lt;dbReference&gt;_WhereGreaterThanOrEqual)</li>
        <li> *&lt;<em><em>dbCollection* </em>&gt;</em>.[WhereLessThan](Query_Functions_Firestore#&lt;dbReference&gt;_WhereLessThan)</li>
        <li> *&lt;<em><em>dbCollection* </em>&gt;</em>.[WhereLessThanOrEqual](Query_Functions_Firestore#&lt;dbReference&gt;_WhereLessThanOrEqual)</li>
        <li> *&lt;<em><em>dbCollection* </em>&gt;</em>.[WhereNotEqual](Query_Functions_Firestore#&lt;dbReference&gt;_WhereNotEqual)</li>
      </ul>

* *The functions given below should only be used for filtering data when querying the database using the `Query()` function given above.* 
* **  *&lt;<em><em>dbCollection* </em>&gt;</em>.[EndAt](Query_Functions_Firestore#&lt;dbReference&gt;_EndAt)
* **  *&lt;<em><em>dbCollection* </em>&gt;</em>.[Limit](Query_Functions_Firestore#&lt;dbReference&gt;_Limit)
* **  *&lt;<em><em>dbCollection* </em>&gt;</em>.[OrderBy](Query_Functions_Firestore#&lt;dbReference&gt;_OrderBy)
* **  *&lt;<em><em>dbCollection* </em>&gt;</em>.[StartAt](Query_Functions_Firestore#&lt;dbReference&gt;_StartAt)
* **  *&lt;<em><em>dbCollection* </em>&gt;</em>.[Where](Query_Functions_Firestore#&lt;dbReference&gt;_Where)
* *&lt;<em><em>dbCollection* </em>&gt;</em>.[WhereEqual](Query_Functions_Firestore#&lt;dbReference&gt;_WhereEqual)
* *&lt;<em><em>dbCollection* </em>&gt;</em>.[WhereGreaterThan](Query_Functions_Firestore#&lt;dbReference&gt;_WhereGreaterThan)
* *&lt;<em><em>dbCollection* </em>&gt;</em>.[WhereGreaterThanOrEqual](Query_Functions_Firestore#&lt;dbReference&gt;_WhereGreaterThanOrEqual)
* *&lt;<em><em>dbCollection* </em>&gt;</em>.[WhereLessThan](Query_Functions_Firestore#&lt;dbReference&gt;_WhereLessThan)
* *&lt;<em><em>dbCollection* </em>&gt;</em>.[WhereLessThanOrEqual](Query_Functions_Firestore#&lt;dbReference&gt;_WhereLessThanOrEqual)
* *&lt;<em><em>dbCollection* </em>&gt;</em>.[WhereNotEqual](Query_Functions_Firestore#&lt;dbReference&gt;_WhereNotEqual)


<br><br>

---