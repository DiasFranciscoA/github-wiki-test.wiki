<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="Performance_Monitoring_Overview">Performance Monitoring Overview

  Firebase Performance Monitoring is a service that helps you to gain insight into the performance characteristics of your Apple, Android, and web apps.
  You use the Performance Monitoring SDK to collect performance data from your app, then review and analyze that data in the Firebase console. Performance Monitoring helps you to understand in real time where the performance of your app can be improved so that you can use that information to fix performance issues.

## General Functions

  These functions are provided for general interaction with the extension:

* [FirebasePerformance_isPerformanceCollectionEnabled](General_Functions_Performance#FirebasePerformance_isPerformanceCollectionEnabled)
* [FirebasePerformance_setPerformanceCollectionEnabled](General_Functions_Performance#FirebasePerformance_setPerformanceCollectionEnabled)

## HTTP Metric Functions

  Metric is used to collect data for network requests/responses. A new object must be used for every request/response.

* [FirebasePerformance_HttpMetric_Attribute_Get](HttpMetric_Functions_Performance#FirebasePerformance_HttpMetric_Attribute_Get)
* [FirebasePerformance_HttpMetric_Attribute_GetAll](HttpMetric_Functions_Performance#FirebasePerformance_HttpMetric_Attribute_GetAll)
* [FirebasePerformance_HttpMetric_Attribute_Put](HttpMetric_Functions_Performance#FirebasePerformance_HttpMetric_Attribute_Put)
* [FirebasePerformance_HttpMetric_Attribute_Remove](HttpMetric_Functions_Performance#FirebasePerformance_HttpMetric_Attribute_Remove)
* [FirebasePerformance_HttpMetric_Create](HttpMetric_Functions_Performance#FirebasePerformance_HttpMetric_Create)
* [FirebasePerformance_HttpMetric_SetHttpResponseCode](HttpMetric_Functions_Performance#FirebasePerformance_HttpMetric_SetHttpResponseCode)
* [FirebasePerformance_HttpMetric_SetRequestPayloadSize](HttpMetric_Functions_Performance#FirebasePerformance_HttpMetric_SetRequestPayloadSize)
* [FirebasePerformance_HttpMetric_SetResponseContentType](HttpMetric_Functions_Performance#FirebasePerformance_HttpMetric_SetResponseContentType)
* [FirebasePerformance_HttpMetric_SetResponsePayloadSize](HttpMetric_Functions_Performance#FirebasePerformance_HttpMetric_SetResponsePayloadSize)
* [FirebasePerformance_HttpMetric_Start](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\FirebaseDocs\PerformanceMonitoring\Functions\HttpMetric\FirebasePerformance_HttpMetric_Start(.htm)
* [FirebasePerformance_HttpMetric_Stop](HttpMetric_Functions_Performance#FirebasePerformance_HttpMetric_Stop)

## Trace Functions

  Trace allows you to set beginning and end of a certain action in your app. This this will allow you to measure performance of tasks.

* [FirebasePerformance_Trace_Attribute_GetAll](Trace_Functions_Performance#FirebasePerformance_Trace_Attribute_GetAll)
* [FirebasePerformance_Trace_Attribute_Put](Trace_Functions_Performance#FirebasePerformance_Trace_Attribute_Put)
* [FirebasePerformance_Trace_Attribute_Remove](Trace_Functions_Performance#FirebasePerformance_Trace_Attribute_Remove)
* [FirebasePerformance_Trace_Create](Trace_Functions_Performance#FirebasePerformance_Trace_Create)
* [FirebasePerformance_Trace_Metric_GetLong](Trace_Functions_Performance#FirebasePerformance_Trace_Metric_GetLong)
* [FirebasePerformance_Trace_Metric_Increment](Trace_Functions_Performance#FirebasePerformance_Trace_Metric_Increment)
* [FirebasePerformance_Trace_Metric_Put](Trace_Functions_Performance#FirebasePerformance_Trace_Metric_Put)
* [FirebasePerformance_Trace_Start](Trace_Functions_Performance#FirebasePerformance_Trace_Start)
* [FirebasePerformance_Trace_Stop](Trace_Functions_Performance#FirebasePerformance_Trace_Stop)

  <section id="xml-attributes">
    <section id="constants"> </section>
  </section>


<br><br>

---