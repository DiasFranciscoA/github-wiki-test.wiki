<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="Firestore_Overview">Firestore Overview

  ![](https://github.com/DiasFranciscoA/github-wiki-test/blob/main/docs/assets/firestoreBanner.png)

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

  The Firestore extension was implemented using a fluent-API (method chaining) approach and the entry point for interacting with the database is using the function [FirebaseFirestore](Functions_Firestore#FirebaseFirestore), which will return a **&lt;dbReference&gt;, that can be either a *&lt;dbC**  **ollection&gt;* or a *&lt;dbD** ocument&gt;* .
  The following functions are given for working with the Firebase Firestore extension:

* [FirebaseFirestore](Functions_Firestore#FirebaseFirestore) (entry point)
* *&lt;dbReference* &gt;.[Child](Functions_Firestore#&lt;dbReference&gt;_Child)
* *&lt;dbReference* &gt;.[Delete](Functions_Firestore#&lt;dbReference&gt;_Delete)
* *&lt;dbReference* &gt;.[Listener](Functions_Firestore#&lt;dbReference&gt;_Listener)
* *&lt;dbReference* &gt;.[ListenerRemove](Functions_Firestore#&lt;dbReference&gt;_ListenerRemove)
* *&lt;dbReference* &gt;.[ListenerRemoveAll](Functions_Firestore#&lt;dbReference&gt;_ListenerRemoveAll)
* *&lt;dbReference* &gt;.[Parent](Functions_Firestore#&lt;dbReference&gt;_Parent)
* *&lt;dbReference* &gt;.[Read](Functions_Firestore#&lt;dbReference&gt;_Read)
* *&lt;dbReference* &gt;.[Set](Functions_Firestore#&lt;dbReference&gt;_Set)
* *&lt;dbReference* &gt;.[Update](Functions_Firestore#&lt;dbReference&gt;_Update)
* *&lt;dbCollection&gt;* .[Query](Functions_Firestore#&lt;dbReference&gt;_Query)
      <ul>
        <li> *The functions given below should only be used for filtering data when querying the database using the `Query()` function given above.* </li>
        <li> *&lt;dbCollection* &gt;.[EndAt](Functions_Firestore#&lt;dbReference&gt;_EndAt)</li>
        <li> *&lt;dbCollection* &gt;.[Limit](Functions_Firestore#&lt;dbReference&gt;_Limit)</li>
        <li> *&lt;dbCollection* &gt;.[OrderBy](Functions_Firestore#&lt;dbReference&gt;_OrderBy)</li>
        <li> *&lt;dbCollection* &gt;.[StartAt](Functions_Firestore#&lt;dbReference&gt;_StartAt)</li>
        <li> *&lt;dbCollection* &gt;.[Where](Functions_Firestore#&lt;dbReference&gt;_Where)</li>
        <li> *&lt;dbCollection* &gt;.[WhereEqual](Functions_Firestore#&lt;dbReference&gt;_WhereEqual)</li>
        <li> *&lt;dbCollection* &gt;.[WhereGreaterThan](Functions_Firestore#&lt;dbReference&gt;_WhereGreaterThan)</li>
        <li> *&lt;dbCollection* &gt;.[WhereGreaterThanOrEqual](Functions_Firestore#&lt;dbReference&gt;_WhereGreaterThanOrEqual)</li>
        <li> *&lt;dbCollection* &gt;.[WhereLessThan](Functions_Firestore#&lt;dbReference&gt;_WhereLessThan)</li>
        <li> *&lt;dbCollection* &gt;.[WhereLessThanOrEqual](Functions_Firestore#&lt;dbReference&gt;_WhereLessThanOrEqual)</li>
        <li> *&lt;dbCollection* &gt;.[WhereNotEqual](Functions_Firestore#&lt;dbReference&gt;_WhereNotEqual)</li>
      </ul>

* *The functions given below should only be used for filtering data when querying the database using the `Query()` function given above.* 
* *&lt;dbCollection* &gt;.[EndAt](Functions_Firestore#&lt;dbReference&gt;_EndAt)
* *&lt;dbCollection* &gt;.[Limit](Functions_Firestore#&lt;dbReference&gt;_Limit)
* *&lt;dbCollection* &gt;.[OrderBy](Functions_Firestore#&lt;dbReference&gt;_OrderBy)
* *&lt;dbCollection* &gt;.[StartAt](Functions_Firestore#&lt;dbReference&gt;_StartAt)
* *&lt;dbCollection* &gt;.[Where](Functions_Firestore#&lt;dbReference&gt;_Where)
* *&lt;dbCollection* &gt;.[WhereEqual](Functions_Firestore#&lt;dbReference&gt;_WhereEqual)
* *&lt;dbCollection* &gt;.[WhereGreaterThan](Functions_Firestore#&lt;dbReference&gt;_WhereGreaterThan)
* *&lt;dbCollection* &gt;.[WhereGreaterThanOrEqual](Functions_Firestore#&lt;dbReference&gt;_WhereGreaterThanOrEqual)
* *&lt;dbCollection* &gt;.[WhereLessThan](Functions_Firestore#&lt;dbReference&gt;_WhereLessThan)
* *&lt;dbCollection* &gt;.[WhereLessThanOrEqual](Functions_Firestore#&lt;dbReference&gt;_WhereLessThanOrEqual)
* *&lt;dbCollection* &gt;.[WhereNotEqual](Functions_Firestore#&lt;dbReference&gt;_WhereNotEqual)


<br><br>

---