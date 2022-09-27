<a id="top"></a>
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)

# Migration Guide

  During the migration of the Local Notifications functions from the GameMaker runner into this extension, there were some deprecated functions, and others that were slightly changed and others got added. This document covers the changes that happened during that migration.

## Changed Functions

  These are the functions that changed:
  <ul class="colour">
    <li>[LocalPushNotification_Create](../wiki/Functions#LocalPushNotification_Create)</li>
  </ul>
  <p class="note">This function replaces <strong>`push_local_notification` </strong>and now accepts a user generated <strong>uid</strong> that will refer to the created notification.
  <ul class="colour">
    <li>[LocalPushNotification_Cancel](../wiki/Functions#LocalPushNotification_Cancel)</li>
  </ul>
  <p class="note">This function replaces <strong>`push_cancel_local_notification` </strong>and requires the uid used during the creation of the notifications.

## New Functions

  These are the new functions that were added to the Local Notifications extension:
  <ul class="colour">
    <li>[LocalPushNotification_iOS_Permission_Request](../wiki/Functions#LocalPushNotification_iOS_Permission_Request) <span class="important">iOS ONLY</li>
    <li>[LocalPushNotification_iOS_Permission_Status](../wiki/Functions#LocalPushNotification_iOS_Permission_Status) <span class="important">iOS ONLY</li>
  </ul>

## Deprecated Functions

  These are the deprecated functions that are no longer available:
  <ul class="colour">
    <li><strong>push_get_first_local_notification</strong></li>
    <li><strong>push_get_next_local_notification</strong></li>
    <li><strong>push_set_application_badge_number</strong></li>
    <li><strong>push_set_application_badge_number</strong></li>
  </ul>

<br><br>

---