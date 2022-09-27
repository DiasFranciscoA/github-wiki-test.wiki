<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# Migration Guide

  During the migration of the Local Notifications functions from the GameMaker runner into this extension, there were some deprecated functions, and others that were slightly changed and others got added. This document covers the changes that happened during that migration.

## Changed Functions

  These are the functions that changed:

* [LocalPushNotification_Create](../wiki/Functions#LocalPushNotification_Create)

> This function replaces **`push_local_notification`** and now accepts a user generated **uid** that will refer to the created notification.

* [LocalPushNotification_Cancel](../wiki/Functions#LocalPushNotification_Cancel)

> This function replaces **`push_cancel_local_notification`** and requires the uid used during the creation of the notifications.

## New Functions

  These are the new functions that were added to the Local Notifications extension:

* [LocalPushNotification_iOS_Permission_Request](../wiki/Functions#LocalPushNotification_iOS_Permission_Request) :warning: iOS ONLY
* [LocalPushNotification_iOS_Permission_Status](../wiki/Functions#LocalPushNotification_iOS_Permission_Status) :warning: iOS ONLY

## Deprecated Functions

  These are the deprecated functions that are no longer available:

* **push_get_first_local_notification**
* **push_get_next_local_notification**
* **push_set_application_badge_number**
* **push_set_application_badge_number**


<br><br>

---