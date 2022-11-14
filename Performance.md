<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="Performance_Monitoring_Overview">Performance Monitoring Overview

  Firebase Performance Monitoring is a service that helps you to gain insight into the performance characteristics of your Apple, Android, and web apps.
  You use the Performance Monitoring SDK to collect performance data from your app, then review and analyze that data in the Firebase console. Performance Monitoring helps you to understand in real time where the performance of your app can be improved so that you can use that information to fix performance issues.

## General Functions

  These functions are provided for general interaction with the extension:

* [FirebasePerformance_isPerformanceCollectionEnabled](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\PerformanceMonitoring\Functions\General\FirebasePerformance_isPerformanceCollectionEnabled.htm)
* [FirebasePerformance_setPerformanceCollectionEnabled](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\PerformanceMonitoring\Functions\General\FirebasePerformance_setPerformanceCollectionEnabled.htm)

## HTTP Metric Functions

  Metric is used to collect data for network requests/responses. A new object must be used for every request/response.

* [FirebasePerformance_HttpMetric_Attribute_Get](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\PerformanceMonitoring\Functions\HttpMetric\FirebasePerformance_HttpMetric_Attribute_Get.htm)
* [FirebasePerformance_HttpMetric_Attribute_GetAll](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\PerformanceMonitoring\Functions\HttpMetric\FirebasePerformance_HttpMetric_Attribute_GetAll.htm)
* [FirebasePerformance_HttpMetric_Attribute_Put](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\PerformanceMonitoring\Functions\HttpMetric\FirebasePerformance_HttpMetric_Attribute_Put(name,attribute,vale).htm)
* [FirebasePerformance_HttpMetric_Attribute_Remove](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\PerformanceMonitoring\Functions\HttpMetric\FirebasePerformance_HttpMetric_Attribute_Remove.htm)
* [FirebasePerformance_HttpMetric_Create](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\PerformanceMonitoring\Functions\HttpMetric\FirebasePerformance_HttpMetric_Create(name,url,method).htm)
* [FirebasePerformance_HttpMetric_SetHttpResponseCode](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\PerformanceMonitoring\Functions\HttpMetric\FirebasePerformance_HttpMetric_SetHttpResponseCode.htm)
* [FirebasePerformance_HttpMetric_SetRequestPayloadSize](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\PerformanceMonitoring\Functions\HttpMetric\FirebasePerformance_HttpMetric_SetRequestPayloadSize(name,bytes).htm)
* [FirebasePerformance_HttpMetric_SetResponseContentType](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\PerformanceMonitoring\Functions\HttpMetric\FirebasePerformance_HttpMetric_SetResponseContentType(name,contentType).htm)
* [FirebasePerformance_HttpMetric_SetResponsePayloadSize](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\PerformanceMonitoring\Functions\HttpMetric\FirebasePerformance_HttpMetric_SetResponsePayloadSize(name,bytes).htm)
* [FirebasePerformance_HttpMetric_Start](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\PerformanceMonitoring\Functions\HttpMetric\FirebasePerformance_HttpMetric_Start(.htm)
* [FirebasePerformance_HttpMetric_Stop](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\PerformanceMonitoring\Functions\HttpMetric\New_Topic.htm)

## Trace Functions

  Trace allows you to set beginning and end of a certain action in your app. This this will allow you to measure performance of tasks.

* [FirebasePerformance_Trace_Attribute_GetAll](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\PerformanceMonitoring\Functions\Trace\FirebasePerformance_Trace_Attribute_GetAll.htm)
* [FirebasePerformance_Trace_Attribute_Put](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\PerformanceMonitoring\Functions\Trace\FirebasePerformance_Trace_Attribute_Put.htm)
* [FirebasePerformance_Trace_Attribute_Remove](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\PerformanceMonitoring\Functions\Trace\FirebasePerformance_Trace_Attribute_Remove.htm)
* [FirebasePerformance_Trace_Create](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\PerformanceMonitoring\Functions\Trace\FirebasePerformance_Trace_Create.htm)
* [FirebasePerformance_Trace_Metric_GetLong](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\PerformanceMonitoring\Functions\Trace\FirebasePerformance_Trace_Metric_GetLong.htm)
* [FirebasePerformance_Trace_Metric_Increment](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\PerformanceMonitoring\Functions\Trace\FirebasePerformance_Trace_Metric_Increment(name,metric,value).htm)
* [FirebasePerformance_Trace_Metric_Put](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\PerformanceMonitoring\Functions\Trace\FirebasePerformance_Trace_Metric_Put(name,metric,value).htm)
* [FirebasePerformance_Trace_Start](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\PerformanceMonitoring\Functions\Trace\FirebasePerformance_Trace_Start.htm)
* [FirebasePerformance_Trace_Stop](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\PerformanceMonitoring\Functions\Trace\FirebasePerformance_Trace_Stop.htm)

  <section id="xml-attributes">
    <section id="constants"> </section>
  </section>


<br><br>

---